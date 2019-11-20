## Overview
Forecasting describes the learning task in which we want to make temporal forward predictions of a given univariate time series. 

In sktime, our goal is to design a uniform interface for forecasters. All forecasters should have at least methods for the following functionality: 
1. Specification (constructor)
2. Training/estimation
3. Inspection
4. Updating
5. Application (prediction/forecasting, in and out of sample)
6. Persistence (save, load) 

Forecasting involves a number of choices on how to fit forecasters and how to use them to make and update forecasts. We have considered two main proposals for the design of the forecasting API. 

1. Based on class methods and more complex method signatures,
2. Based on task object to encapsulate the different choices in a single object, together with simple class methods. 

Of course, we could also try to combine both approaches.

## Training
In training, we fit a forecaster to the available past data (i.e. the training set). 

In addition to taking in data, the interface needs to optionally take in the forecasting horizon specifying the time periods we want to predict. This is because some forecasters need the forecasting horizon already during training, while others only need it during prediction. To create a uniform interface, all forecasters should accept the forecasting horizon in training, even if the specific forecasting algorithm does not use it during training. So the training interface needs to accept: 
* Training data
* Forecasting horizon (optional)

__Questions:__
* Should the training data always be stored in the forecaster? 

## Forecasting horizon

The forecasting horizon specifies the time periods (or steps) which we want to predict. In deployment, it is in the future; in model evaluation, it is a part of the test set; and when assessing the goodness-of-fit, it is part of the training set. 

In sktime, the forecasting horizon is specified as an array with the time periods ahead to forecast. For example:

```python
fh = np.array([1])
fh = np.array([3, 4, 5])
fh = np.arange(1, 10)
```

Simply specifying the forecasting horizon as the number of steps ahead is not enough, as some forecasters may train a separate model for each step, so it's necessary to know exaclty which steps we want to forecast in order to avoid fitting superflous models.

__Implementation notes:__
* Any forecasting horizon passed in training should be remember by the forecaster and used in prediction, unless a new forecasting horizon is given in prediction. 
* For those forecasters that depend on the forecasting horizon in training, checks need to written to make sure that any new forecasting horizon in prediciton is a subset of the one passed in training. 
* Appropriate errors should be raised if no forecasting horizon is passed but required and warnings if the forecasting horizon given in trainig is overwritten in prediction.  

__Questions:__
* Should we encode in-sample predictions in the forecasting horizon, for example as negative forecasting horizons, or with additional keyword arguments indicating whether the forecasting horizon is relative to the start or the end of the training time series?
* For convenience, the forecasting horizon may be specified as an integer. Should the given integer in this case indicate the exact step ahead or the number of steps ahead?

## Updating: online learning 
In most real-world applications, we want to update our forecasters when new data becomes available. 

Some forecasters use past data only during training. Once they are fitted, no past data is needed for prediction (e.g. ARIMA). These forecasters can be updated by udpating their fitted parameters (e.g. using Kalman smoothing for hidden state representation of ARIMA models or running additional iterations of the optimiser). Other forecasters use past data during training and prediction (e.g. reduction approaches to time series regression). These forecasters can be updated by updating both or either one of the past data that is available to them during prediction and their fitted parameters (e.g. in the reduced time series regression setting, updating the last window used by a perceptron algorithm to make forecasts and running a batch update to update its fitted weights). 

So, the updating interface needs to accept: 
* New data 
* Option to specify whether to do one or both of the following possible udpate steps: (i) update past data available to make forecasts or (ii) update the fitted parameters of the forecasters.

One could of course also update forecasts by completely refitting the forecasters to the new data, but this is already covered by the training interface.  

__Implementation notes:__
* Checks to verify that passed data is newer that data seen during training.

## Prediction
Once we have a fitted forecaster, we can make forecasts for a given forecasting horizon, possibly using available past data. If past data is required to make forecasts, the necessary data can be stored in the forecaster during training.

As noted above in the section on forecasting horizons, we may also be interested in in-sample predictions on the training set.

So, the prediction interface needs to accept: 
* Forecasting horizon
* Option to distinguish between in-sample and out-of-sample predictions


__Implementation notes:__
* For those forecasters that require some past data to make forecasts, the required past data has to be stored in training, both the first window for insample predictions and the last window for out-of-sample predictions. 


## Prediction intervals
...

## Exogeneous variables: nowcasting vs forecasting
Many forecasters can also use information in additional exogeneous, potentially multivariate time series data.

In many popular libraries (e.g. R's forecast or statsmodels in Python), the forecaster becomes a nowcaster when exogenous variables are passed, so that we also have to pass values for the exogenous variables for time periods of the forecasting horizon when making predictions (e.g. in ARIMA). By contrast, in forecasting, strictly speaking, the exogenous variables are only available up to the point in time at which we make forecasts and need not be provided in prediction. 

__Implementation notes:__
* Affects training, updating and prediction interfaces. 

__Questions:__
* How should we distinguish between nowcasters and forecasters?
* If we followed scitypes, we would keep them separate, but given that we're interfacing existing package, it may require a lot of code duplications to actually keep them separate.

## Model evaluation
* Should we keep train test split outside of methods (e.g. in rolling window model evaluation)?

## Interfacing other libraries
__Implementation notes:__
* When interfacing or wrapping other methods, their hyper-parameters and fitted parameters should be exposed in a uniform interface, similar to the forecasters implemented directly in sktime. 

## API proposals
We have considered two main proposals for the design of the forecasting API. 

1. Based on methods and keyword arguments,
2. Based on task object to encapsulate the different choices in a single object.

Of course, we could also try to combine both approaches.

### Proposal based on methods/keyword arguments


```python
class Forecaster:
    
    def __init__(self, **hyperparams):
        pass
    
    def fit(y, fh=None, X=None):
        pass
    
    def update(y, X=None, update_params=False, update_data=False):
        pass
    
    def predict(fh=None, insample=False):
        pass
    
    def predict_interval(alpha=0.05, fh=None, X=None, insample=False):
        pass
    

class Nowcaster:
    
    def __init__(self, **hyperparams):
        pass
    
    def fit(y, fh=None, X=None):
        pass
    
    def update(y, X=None, update_params=False, update_data=False):
        pass
    
    def predict(fh=None, X=None, insample=False):
        pass
    
    def predict_interval(alpha=0.05, fh=None, X=None, insample=False):
        pass        
```

### Proposal based on task object


```python
class ForecastingTask:
    
    def __init__(self, **kwargs):
        pass
    
    
class Forecaster:
    
    def __init__(self, **hyperparams):
        pass
    
    def fit(self, data, task):
        pass
    
    def update(self, data):
        pass
    
    def predict(self):
        pass
```

### Class hierarchy

* What is a sensible class hierarchy for forecasters?


```python
from sklearn.base import BaseEstimator

class BaseForecaster(BaseEstimator):
    pass

class ForecasterX(BaseForecaster):
    # with exogeneous variables
    pass

class Forecaster(BaseForecaster):
    # without exogeneous variables
    pass


```
