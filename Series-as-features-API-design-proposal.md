# Series-as-features API design proposal
Contributors: @fkirlay, @mloning, @TonyBagnall, @jasonlines, @sajaysurya

This presents the API design for the series-as-features setting, which includes:
* time series classification,
* time series regression,
* time series clustering.

## Time series regression/classification
Existing scikit-learn like interface for time series regression/classification: 
```python
class Estimator():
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
## Transformations
We distinguish between four kinds of transformations:

1. series-as-features, i.e. scikit-learn like supervised transformer for series-as-features setting,
2. series-to-primitive, 
3. series-to-series.

### 1. Series-as-features
The supervised time series transformer works on multiple i.i.d. instances with time series as features. This is a
 generic transformation compatible with the supervised time series setting. 

### 2. Series-to-primitive 
The series-to-series transformer works on a single instance and extracts a primitive from a series (e.g. mean or
 standard deviation) 

### 3. Series-to-series 
The series-to-series transformer also works on a single series, but returns a series and not a primitive (e.g
. Fourier transform)

### Reduction relations for transformations
* (2/3) to (1): Time series feature extraction in the supervised time series setting, empty `fit` in resulting transformer
 of kind (1). If fittable, models are fitted for each instance in `transform` via a `fit_on_timepoints` method;    
* (3) to (1): Detrending multiple i.i.d. instances by iterating over instances, empty `fit` in resulting transformer of kind (1). If fittable, models are fitted for each instance in `transform` via a `fit_on_timepoints` method;
 * (supervised tabular regression) to (2): Fit regressor over time points (e.g. fitting linear model over time). 
 
Reduction can be encapsulated in meta-transformers such as `RowwiseTransformer` which take a transformer of
 kind (2) or (3) and apply it on each instance.  

    
 
 