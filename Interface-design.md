# Interface design

* [Time series regression/classification](#Time-series-regression/classification)
* [Forecasting](#Forecasting)
* [Supervised forecasting](#Supervised-forecasting)
* [Annotation](#Time-series-annotation)
* [Supervised annotation](#Supervised-annotation)
* [Transformers](#Transformers)

## Time series regression/classification
Existing scikit-learn like interface for time series regression/classification: 
```python
class SupervisedTimeSeriesEstimator():
    # Time series regressor/classifier
    def fit(self, X, y):
        pass
    
    def predict(self, X):
        pass

class Transformer():
    # standard sklearn-like transformer that works across instances
    def fit(self, X, y):
        pass
    
    def transform(self, X, y):
        pass
    
    def inverse_transform(self, X, y):
        pass
```

* `y` a vector representing the target variable as in the tabular setting;
* `X` is _not_ the typical tabular data frame but a nested data frame, with rows
 representing i.i.d. instances, columns representing variables (different kinds of measurements), and cells
  representing measurement values, including primitive values (numbers, strings) but also entire time series (series as features) -- this is the only difference to the standard tabular setting supported by scikit-learn. 


## Forecasting
In forecasting, one wants to make temporal forward predictions of an observed time series. When comparing the supervised settings with the forecasting setting, there seem to be different modes of fitting: 

* In supervised learning, models are fitted over multiple instances. 
* In forecasting, models are fitted over time points for a single instance. 

The same applies to prediction. 

```python
class Forecaster():
    def fit(self, y, fh=None, X=None):
        # for classical forecasters, fit will always be a fit over time points, hence we simply call it fit
        pass
    
    def predict(self, fh):
         # for classical forecasters, predict will always be a predict over time points, hence we simply call it fit
        pass
    
    def predict_insample(self, timepoints=None):
        # make in-sample prediction
        pass
```

* `y` is the target series to forecast for a single instance;
* `X` a data frame of possible exogenous time series (multivariate time series) for the same instance, with columns representing different variables and cells containing time series;
* `fh` is the forecasting horizon.

### Forecasting horizon
* Some methods require the forecasting horizon already when fitting (e.g. reduction to time
  series regression where a separate regressor is fit for each time point of the forecast horizon), others only in
  prediction (e.g. functional forecasters such as ARIMA)
* Currently, the forecasting horizon is relative to the end of the series seen in training, which makes it easy to
 specify it when forecasting, but unintuitive when making in-sample predictions. To specify in-sample predictions, one could introduce   
    * a separate method (e.g. `predict_insample(self, fh)`), or
    * an extra kwarg in `predict` (e.g `predict_insample=False`), 
    * a forecasting horizon that is relative to the _start_ (not the end) of the time series seen in training.  

### Exogenous variables: nowcasting vs forecasting
By default, when exogenous variables were seen in training, they would have to be provided for the forecasting
 horizon when predicting, i.e. with exogenous variables, so the default for multivariate data would be _nowcasting_ rather than forecasting where the exogeneous variables are only observed up to the point in time where one makes the forecast.

To allow for both nowcasting and forecasting with exogenous variables, one could
* introduce additional kwargs, 
* introduce a specific method for nowcasting,
* write specific classes, e.g. a reduction wrappers that forecasts exogenous variables first and then does nowcasting based on the forecasted variables). 

### Online learning
When forecasting, data becomes available in a sequential order. Online learning is used when it is necessary for the algorithm to dynamically adapt to new data. Online learning can take two forms:

* re-fitting the algorithm to the new data,
* updating the fitted parameters of the algorithm (e.g. using Kalman smoothing for hidden state representation of ARIMA models).

Models that can be updated the parameters will have an additional `update()` method which accepts the new data and updates the fitted parameters.

Some forecasters make use of past data only during training and once the algorithm is fitted, no past data is needed to make predictions (e.g. ARIMA). Other forecasters learn parameters during training, but still require past data for prediction (e.g. reduction approaches to time series regression). In these cases, when making the first forecast after training, the training set is used. As new data becomes available, one wants to update the forecast by using the latest available data for making a new forecast. To allow forecasters to make new forecasts with more recent data without refitting the trained model, it is necessary to have a predict function which accepts new data. 

## Supervised forecasting
In supervised forecasting, one observes multiple i.i.d. instances for time series and wants to make temporal forward predictions for new i.i.d. instances. 

```python
class SupervisedForecaster():
    def fit(self, X, y, fh=None):
        # fits over time points and instances, fh may be inferred from number of columns of y
        pass
    
    def fit_on_timepoints(self, y, fh=None, X=None):
        # method that fits a separate model for each instances over time points 
        pass
     
    def predict(self, X):
        # if supervised forecaster has not been fitted over time points, 
        if not fitted_on_timepoints:
            self.fit_on_timepoints()
        pass
```
* `X` is the same as in the supervised time series setting;
* `y` is here a vector or matrix, with rows representing i.i.d. instances and columns representing time points of the forecasting horizon as a continuation of the time series in `X`.
 
For example, consider the reduction to forecasting, in which one tunes hyper-parameters of a given forecaster (e.g. ARIMA) over the i.i.d. training instances (`fit`) and then fits a separate model on each test set instances (`fit_on_timepoints`). 

## Time series annotation
```python
class Annotator():
    def fit(self, y):
        pass

    def predict(self):
        # annotate the input series y
        pass
```
* returned series of annotations could be of `pd.Categorical` type

## Supervised annotation
```python
class SupervisedAnnotator():
    def fit(self, X, Y):
        # input panel data X and corresponding panel data annotations Y 
        pass

    def annotate(self, X):
        # new input panel data X
        pass
```

* returned series of annotations could be nested `pd.Series` with cells containing 
series of annotation of `pd.Categorical` type

## Transformers
We distinguish between four kinds of transformers:

1. scikit-learn like supervised transformer for time series features,
2. detrending transformer,
3. series-to-primitive transformer, 
4. series-to-series transformer.

### 1. Supervised
The supervised time series transformer works on multiple i.i.d. instances with time series as features. This is a
 generic transformation compatible with the supervised time series setting. 

```python
class Transformer:
    def fit(self, X, y):
        pass
    
    def transform(self, X, y):
        pass

    def inverse_transform(self, X, y):
        pass
```

### 2. Detrender
The detrending transformer fits a model over time points for a single instances. 
The time series seen during training is assumed to be the same as the one 
passed to `transform`, as it applies transformations according to
the time index of the passed series (e.g. linear detrending).

```python
class DetrendingTransformer:
    def fit(self, y):
        pass
    
    def detrend(self, y):
        pass
    
    def retrend(self, y):
        pass
```

### 3. Series-to-primitive 
The series-to-series transformer works on a single instance and extracts a primitive from a series (e.g. mean or
 standard deviation) 

### 4. Series-to-series 
The series-to-series transformer also works on a single series, but returns a series and not a primitive (e.g
. Fourier transform)

### Reduction relations for transformations
* (3/4) to (1): Time series feature extraction in the supervised time series setting, empty `fit` in resulting transformer
 of kind (1). If fittable, models are fitted for each instance in `transform` via a `fit_on_timepoints` method;    
* (2) to (1): Detrending multiple i.i.d. instances by iterating over instances, empty `fit` in resulting transformer
 of kind (1). If fittable, models are fitted for each instance in `transform` via a `fit_on_timepoints` method;
 * (supervised tabular regression) to (2): Fit regressor over time points (e.g. fitting linear model over time). 
 
Reduction can be encapsulated in meta-transformers such as `RowwiseTransformer` which take a transformer of
 kind (2), (3) or (4) and apply it on each instance.  

### Comments:
* Requires to re-write existing composition and tuning wrappers from scikit-learn for forecasting (e.g. pipelining
, ensembling, temporal grid-search cross-validation)
* In supervised setting (sklearn), captial letter denote matrices (e.g. `X`), lowercase letters column 
vectors (e.g. `y`). In the forecasting setting, exogenous variables are row vector (single instance) but possibly with
multiple columns, hence lowercase `x`? In the panel forecasting setting, target may be a matrix, hence captial `Y`? 

    
 
 