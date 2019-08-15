
# Forecasting interface design proposal

## Main goal
* Conciliate supervised time series prediction setting with (panel) forcasting setting. In the supervised 
time series setting, we makes prediction from (one or multiple) time series to some target variable, 
but no temporal forward prediction of the same time series. In forecasting, we make temporal forward predictions 
of the same variable based on some previous part of the time series.

## Supervised setting
Existing scikit-learn like interface for the supervised time series setting: 
```python
class SupervisedTimeSeriesEstimator():
    # Time series regressor/classifier
    
    def __init__(self, params):
        self.params = params
        
    def fit(self, X, y):
        pass
    
    def predict(self, X):
        pass

class Transformer():
    # standard sklearn-like transformer that works across instances
    def __init__(self, params):
        self.params
        
    def fit(self, X, y):
        pass
    
    def transform(self, X, y):
        pass
    
    def inverse_transform(self, X, y):
        pass
```

* Note that `X` is _not_ a tabular dataframe, but instead a nested dataframe, with rows
 representing i.i.d. instances (or samples), columns representing different kinds of measurements, and cells
  representing measurement values including primitive values but also time series. 
* `y` a vector representing the target variable. 

This is still largely in line with scikit-learn, except for the expected data format of `X`.

## Idea 1: Two modes of fitting
When comparing the supervised settings with the forecasting setting, there seem to be different modes of fitting: In
 the supervised setting, models are fitted over instances. In the forecasting setting, models are fitted over time 
 points for a single instance. 

* So, should we distinguish these modes of fitting in terms of methods, e.g introduce a `fit_rowwise
 ()` method which fits the model on the time points of a single row of the dataframe, in addition to the supervised
  `fit()` method from scikit-learn?

### Forecasting
```python
class Forecaster():
    
    def __init__(self, params):
        self.params = params
        
    def fit(self, y, fh, x):
        self.fit_rowwise(y, fh, x)

    def fit_rowwise(self, y, fh, x):
        pass
    
    def predict(self, fh):
        # technically, this is a predict_rowwise, but call predict for compatibility? 
        pass
```
* `y` is the target series to forecast, 
* `fh` the forecasting horizon, 
* `x` a matrix of possible exogenous time series, with a single row, columns representing different kinds of 
measurements, and cells containing time series.

#### Forecasting horizon
* Some methods require the forecasting horizon already when fitting (e.g. reduction to time
  series regression where a separate regressor is fit for each time point of the forecast horizon), others only in
  prediction (e.g ARIMA)
* Currently, the forecasting horizon is relative to the end of the series seen in training, which makes it easy to
 specify it when forecasting, but unintuitive when making in-sample predictions (e.g. negative values?). So, should we 
 have   
    * a separate method (e.g. `predict_insample(self, fh)`), or
    * an extra kwarg in `predict` (e.g `predict_insample=False`), 
    * or work with a forecasting horizon relative to the start of the series seen in training, 
    * any other option?
  
#### Exogenous variables: nowcasting vs forecasting
By default, when exogenous variables were seen in training, they would have to be provided for the forecasting
 horizon when predicting, i.e. with exogenous variables, the default would be nowcasting rather than forecasting
  where the exogeneous variables are only observed up to the point in time where one makes the forecast.

To allow both nowcasting and forecasting with exogenous variables, one could
* introduce additional kwargs, 
* introduce a specific method for nowcasting,
* write specific classes, e.g. a reduction wrappers that forecasts exogenous variables first and then does nowcasting
 based on the forecasted variables). 

### Supervised forecasting
```python
class SupervisedForecaster():
    
    def __init__(self, params):
        self.params = params
        
    def fit(self, X, y):
        # fh may be inferred from number of columns of y
        pass
    
    def fit_rowwise(self, y, fh, x):
        pass
    
    def predict(self, X):
        pass
    
    def predict_rowwise(self, fh):
        # optionally, method that ignores training set, only needs `fit_rowwise()` to have run before, requires fh 
        # to be passed
        pass
```
* `y` is here a vector or matrix, with rows representing i.i.d. instances and columns representing time points of the
 forecasting horizon,
* `X` is the same as in the supervised setting.

### Rowwise transformations
```python
class Transformer():
    # transform that works in the time dimension/rowwise, e.g. a detrender
    
    def __init__(self, params):
        self.params
        
    def fit(self, X, y):
        # would be mostly empty, but kept for compatibility with supervised setting
        pass
    
    def transform(self, X, y):
        # supervised transform would iterate over all rows, calling `fit_rowwise()` and `transform_rowwise()` 
        for xi, yi in X, y:
            self.fit_rowwise(xi, yi)
            self.transform_rowwise(xi, yi)
    
    def fit_rowwise(self, x, y):
        pass
    
    def transform_rowwise(self, x, y):
        pass
    
    def inverse_transform(self, X, y):
        # like transform, would iterate over rows 
        for xi, yi in X, y:
            self.inverse_transform_rowwise(xi, yi)
                
    def inverse_transform_rowwise(self, x, y):
        # requires rowwise fitted parameters
        pass
```
This would be a template for any transformer that works in the time dimension (e.g. a Fourier transform or a
 detrender). Our current implementation of the `RowwiseTransformer` essentially does this already. 

### Naming
* In supervised setting (sklearn), captial letter denote matrices (e.g. `X`), lowercase letters column 
vectors (e.g. `y`). In the forecasting setting, exogenous variables are row vector (single instance) but possibly with
multiple columns, hence lowercase `x`? In the panel forecasting setting, target may be a matrix, hence captial `Y`? 

* Other options for `fit_rowwise()`: `fit_instance()`, `fit_in_time()`, `fit_timepoints()`?

## Idea 2: Dispatch on task
Another idea is to encapsulate the instructions in a task object and `fit` would change behaviour according to
the instructions passed in the task. 

### Forecasting
```python
class ForecastingTask():
    def __init__(self, target, fh, exogenous=None, nowcasting=True):
        pass

class Forecaster():

    def __init__(self, params):
        self.params = params

    def fit(self, task, data):
        # task information are stored in the forecaster for further reference when needed, e.g. in prediction
        pass
    
    def predict(self, data):
        # optionally, new exogenous data is passed 
        pass
```

### Supervised forecasting
```python
class SupervisedForecastingTask():
    def __init__(self, target, fh, exogenous=None, nowcasting=True):
        pass

class SupervisedForecaster():

    def __init__(self, params):
        self.params = params

    def fit(self, task, data):
        # task information are stored in the forecaster for further reference when needed, e.g. in prediction
        pass
    
    def predict(self, data):
        # optionally, new exogenous data is passed 
        pass
```

### Comments:
* Requires to re-write existing composition and tuning wrappers from scikit-learn for the task
 interface (e.g. pipelining, ensembling, grid search)
* Implies that we would end up with two versions of these wrappers, one for low-level, one for the high-level, which
 may be confusing for users, 
 * Requires to write a wrapper for transformers so that the same transformers can be used on both the low and high
  levels, so transformers would still need to have an single, unified interface compatible with both settings as far
   as I can see?
    
 
 