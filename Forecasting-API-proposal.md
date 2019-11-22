## Overview
Forecasting describes the learning task in which we want to make temporal forward predictions of a given univariate time series. 

In sktime, our goal is to design a uniform interface for forecasters. All forecasters should have at least methods for the following functionality: 
1. Specification (constructor, hyper-parameters)
2. Training/estimation
3. Inspection (fitted parameters, also setter interface for fitted parameters)
4. Updating
5. Application (prediction/forecasting, in and out of sample)
6. Persistence (save, load) 

Forecasting involves a number of choices on how to fit forecasters and how to use them to make and update forecasts. Before looking at the proposals, we discuss some key concepts and questions below. 

## Model specification
Models should be specified without data. To specify a model, different hyper-parameters can be passed, ideally with sensible defaults for all of them.

__Questions:__
* Should the forecasting horizon be specified in the constructor? For some forecasters, the forecasting horizon changes the structure of the forecasters (e.g. reduction to regression where one model is learnt for each period of the forecasting horizon). Based on what principle to we decide which arguments go in the constructor and in other methods?  - tuneable, model instance specification from family of models 

## Training
In training, we fit a forecaster to the available past data (i.e. the training set). 

In addition to taking in data, the interface needs to optionally take in the forecasting horizon specifying the time periods we want to predict. This is because some forecasters need the forecasting horizon already during training, while others only need it during prediction. To create a uniform interface, all forecasters should accept the forecasting horizon in training, even if the specific forecasting algorithm does not use it during training. So the training method needs to know: 
* Training data
* Forecasting horizon (optional)

__Questions:__
* Is there any situation where it is of substantial advantage to specify the forecasting horizon in prediction and not already in training?
* Should the training data always be stored in the forecaster? 
* Alternatively, the forecasting horizon could be provided in the constructor, would that be a good idea?

## Forecasting horizon

The forecasting horizon specifies the time periods (or steps) which we want to predict. In deployment, it is in the future; in model evaluation, it is a part of the test set; and when assessing the goodness-of-fit, it is part of the training set. 

* When do we specify the forecasting horizon (at construction, training or prediction)?
* How do we specify the forecasting horizon (e.g. as a data structure, kwargs, etc)?
* Should the interface to specify the forecasting horizon be uniform? Yes! 

In sktime, the forecasting horizon is specified as an array with the time periods ahead to forecast, relative to the end of the training set. For example:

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
* Should we encode in-sample predictions in the forecasting horizon, for example as negative forecasting horizons, or with additional keyword arguments indicating whether the forecasting horizon is *relative* to the start or the end of the training time series? For example:

```python
fh = "insample"
fh = np.array([-len(y_train), 0])
fh = np.array([-2, -1, 0])
```

* For convenience, the forecasting horizon may be specified as an integer. Should the given integer in this case indicate the exact step ahead or the number of steps ahead?
* Is any of this affected when we eventually add support for date and time indices (on an absolute time scale)? 

## Updating: online learning 
In most real-world applications, we want to update our forecasts when new data becomes available. 

Some forecasters use past data only during training. Once they are fitted, no past data is needed for prediction (e.g. ARIMA). These forecasters can be updated by udpating their fitted parameters (e.g. using Kalman smoothing for hidden state representation of ARIMA models or running additional iterations of the optimiser). Other forecasters use past data during training and prediction (e.g. reduction approaches to time series regression). These forecasters can be updated by updating both or either one of (i) the past data that is available to them during prediction and (ii) their fitted parameters (e.g. in the reduced time series regression setting, updating the last window used by a perceptron algorithm to make forecasts and running a batch update to update its fitted weights). 

So, the updating method needs to know: 
* New data 
* Option to specify whether to do one or both of the following possible udpate steps: (i) update past data available to make forecasts and (ii) update the fitted parameters.

One could of course also update forecasts by completely refitting the forecasters to the new data, but this is already covered by the training interface.  

update method for online model evaluation or model building/exploration (e.g. `update_predict()`) needs to additionally know 
* cv iterator

__Implementation notes:__
* Checks to verify that passed data is newer that data seen during training? But one may also update forecasters by passing additional past data. 

## Prediction
Once we have a fitted forecaster, we can make forecasts for a given forecasting horizon, possibly using available past data. If past data is required to make forecasts, the necessary data (i.e. the last window of the training set) can be stored in the forecaster during training and accessed during prediction.

In addition to forecasting future values, we are also interested in in-sample predictions on the training set. For example, to assess the goodness-of-fit and to run other model diagnostic tools. 

So, the prediction interface needs to know about: 
* Forecasting horizon (optional)
* Option to distinguish between in-sample and out-of-sample predictions


__Implementation notes:__
* For those forecasters that require some past data to make forecasts, the required past data has to be stored in training, both the first window for insample predictions and the last window for out-of-sample predictions. 


## Prediction intervals
In addition to the point forecasts, we are also interested in obtaining some measure of uncertainty around the point forecasts. 

__Questions:__
* Do prediction intervals depend on training? 
* Do prediction intervals depend on point predictions, i.e. is it necessary to call predict before computing prediction intervals? 
* Should we have a separate method for prediction intervals or should we allow predict to vary the return object, either returning point forecasts only or point forecasts with intervals, depending on a kewword argument?

## Exogeneous variables: nowcasting vs forecasting
Many forecasters can also use information in additional exogeneous, potentially multivariate time series data.

In many popular libraries (e.g. R's forecast or statsmodels in Python), the forecaster becomes a nowcaster when exogenous variables are passed, so that we also have to pass values for the exogenous variables for time periods of the forecasting horizon when making predictions (e.g. in ARIMA). By contrast, in forecasting, strictly speaking, the exogenous variables are only available up to the point in time at which we make forecasts and need not be provided in prediction. 

__Implementation notes:__
* The decision whether defaulting to nowcasting when exogenous data is given affects training, updating and prediction interfaces. 

__Questions:__
* How should we distinguish between nowcasters and forecasters?
* If we followed scitypes, we would keep them separate, but given that we're interfacing existing package, it may require a lot of code duplications to actually keep them separate.

## Model evaluation
* Should we keep train test split outside of methods (e.g. in rolling window model evaluation), so that users have to manually loop over time periods with provided iterators/time series splitters (CV objects), or include support for online predictions based on some CV object and the entire y_test time series? Perhaps have more a sophisticated evaluation method, similar to the score method in scikit-learn, which can do online prediction? 

## Interfacing other libraries
__Implementation notes:__
* When interfacing or wrapping other methods, their hyper-parameters and fitted parameters should be exposed in a uniform interface, similar to the forecasters implemented directly in sktime. 

## API proposals
We consider two main proposals for the forecasting API. 

1. Based on class methods and more complex method signatures,
2. Based on task object to encapsulate the different choices in a single object, together with simple class methods, inspired by [mlr](https://mlr.mlr-org.com) and [openML](https://www.openml.org).

Of course, we could also try to combine both approaches giving users the option which one to use.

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
        # if we do not separate nowcaster and forecasters, predict would also optionally accept X 
        pass
    
    def predict_interval(alpha=0.05, fh=None, X=None, insample=False):
        pass
    
```

__Implementation notes:__
* We could add a separate nowcaster class, to be in line with scitypes, as proposed below. The only difference between nowcasters and forecasters would be that nowcasters accept exogeneous variables in prediction whereas forecasters would not. Given that we interface existing libraries which default to nowcasting when exogeneous variables are passed to fit, it may prove difficult to nicely separate the two without much code duplication.


```python
class Nowcaster:
    
    def __init__(self, **hyperparams):
        pass
    
    def fit(y, X, fh=None):
        # for nowcasters, X would no longer be an optional argument
        pass
    
    def update(y, X, update_params=False, update_data=False):
        pass
    
    def predict(X, fh=None, insample=False):
        pass
    
    def predict_interval(alpha=0.05, fh=None, X=None, insample=False):
        pass        
```

### Proposal based on task object

* How to specify in-sample vs out-of-sample forecasts?
* How to return prediction intervals, separate method? How to change predicton interval parameters (e.g. alpha) after training if alpha is passed with task?
* How to change the forecasting horizon after training?


```python
class ForecastingTask:
    
    def __init__(
        self, 
        target,
        fh,
        exogeneous=None,
        alpha=0.05,
    ):
        pass
    
    
class Forecaster:
    
    def __init__(self, **hyperparams):
        pass
    
    def fit(self, data, task):
        pass
    
    def update(self, data):
        pass
    
    def predict(self, insample=False):
        pass
    
    def predict_interval(insample=False):
        pass   
```

### Proposal of class hierarchy

* What is a sensible class hierarchy for forecasters?


```python
from sklearn.base import BaseEstimator

class BaseForecaster(BaseEstimator):
    pass

class BaseForecasterX(BaseForecaster):
    # with exogeneous variables
    pass

class BaseForecasterNoX(BaseForecaster):
    # without exogeneous variables
    pass


```
