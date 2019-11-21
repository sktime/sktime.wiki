The Python ecosystem contains numerous packages that can be used to store and process time series data. The following list is by no means exhaustive. If you miss anything, feel free to open an [issue](https://github.com/alan-turing-institute/sktime/issues/new/choose).

**Table of contents**
* [Packages for machine learning, statistics or analytics with time series](#machine-learning),
* [Time series data containers](#time-series-data-containers),
* [Other time series related frameworks or database systems](#time-series-databases-and-frameworks). 


# Machine learning

## Libraries

| Project Name | Description |
| ------- | ------ |
| [Arrow](https://github.com/crsmithdev/arrow) | A sensible, human-friendly approach to creating, manipulating, formatting and converting dates, times, and timestamps |
| [adtk](https://github.com/arundo/adtk) | Anomaly Detection Tool Kit, a Python package for unsupervised/rule-based time series anomaly detection |
| [cesium](https://github.com/cesium-ml/cesium) | Time series platform with feature extraction aiming for non uniformly sampled signals |
| [catch22](https://github.com/chlubba/op_importance) | Feature selection pipeline for [hctsa](https://github.com/benfulcher/hctsa) and the so-called catch22 feature set |
| [GENDIS](https://github.com/IBCNServices/GENDIS) | Shapelet discovery by genetic algorithms | 
| [glm-sklearn](https://github.com/jcrudy/glm-sklearn) | scikit-learn compatible wrapper around the GLM module in [statsmodels](https://github.com/statsmodels/statsmodels) |
| [Featuretools](https://github.com/Featuretools/featuretools) | Time series feature extraction, with possible conditionality on other variables with a pandas compatible relational-database-like data container |
| [fecon235](https://github.com/rsvp/fecon235) | Computational tools for financial economics |
| [ffn](https://github.com/pmorissette/ffn) | financial function library |
| [flint](https://github.com/twosigma/flint) | A Time Series Library for Apache Spark |
| [gluon-ts](https://github.com/awslabs/gluon-ts) | Probabilistic forecasting and anomaly detection using deep learning by Amazon |
| [hctsa](https://github.com/benfulcher/hctsa) | Matlab based feature extraction which can be controlled from python |
| [HMMLearn](https://github.com/hmmlearn/hmmlearn) | Hidden Markov Models with scikit-learn compatible API |
| [khiva-python](https://github.com/shapelets/khiva-python) | A Time Series library with accelerated analytics on GPUS, it provides feature extraction and motif discovery among other functionalities.|
| [matrixprofile-ts](https://github.com/target/matrixprofile-ts)| A Python library for detecting patterns and anomalies in massive datasets using the Matrix Profile |
| [Nitime](https://github.com/nipy/nitime) |  Time series analysis for neuroscience data |
| [pomegranate](https://pomegranate.readthedocs.io/en/latest/index.html) | Probabilistic models ranging from individual probability distributions to compositional models such as Bayesian networks and hidden Markov models. |
| [Pastas](https://github.com/pastas/pastas) | Time series analysis for hydrological data |
| [prophet](https://github.com/facebook/prophet) |  Time series forecasting for time series data that has multiple seasonality with linear or non-linear growth |
| [pyDSE](https://github.com/blue-yonder/pydse) |  ARMA models for dynamic system Estimation |
|[PyEMMA](https://github.com/markovmodel/PyEMMA)| Analysis of extensive molecular dynamics simulations based on Markov models |
| [PyFlux](https://github.com/RJT1990/pyflux) | Classical time series forecasting models |
| [PyHubs](https://sourceforge.net/projects/pyhubs/) | Hubness-aware machine learning in Python including time series classification via dynamic time warping based KNN classification |
| [pysf](https://github.com/alan-turing-institute/pysf) | A scikit-learn compatible machine learning library for supervised/panel forecasting |
| [pyramid](https://github.com/tgsmith61591/pyramid) | Port of R's auto.arima method to Python |
| [pyts](https://github.com/johannfaouzi/pyts) | Contains time series preprocessing, transformation as well as classification techniques |
| [seglearn](https://github.com/dmbee/seglearn) | Extends the scikit-learn pipeline concept to sequence data |
| [sktime](https://github.com/alan-turing-institute/sktime) | A scikit-learn compatible library for learning with time series/panel data including time series classification/regression and (supervised/panel) forecasting |
| [statsmodels](https://github.com/statsmodels/statsmodels) | Contains a submodule for classical time series models and hypothesis tests |
| [stumpy](https://github.com/TDAmeritrade/stumpy) | Calculates matrix profile for time series subsequence all-pairs-similarity-search |
| [TensorFlow-Time-Series-Examples](https://github.com/hzy46/TensorFlow-Time-Series-Examples) | Time Series Prediction with tf.contrib.timeseries |
| [tensorflow_probability.sts](https://github.com/tensorflow/probability/tree/master/tensorflow_probability/python/sts) | Bayesian Structural Time Series model in Tensorflow Probability |
| [timechop](https://github.com/dssg/timechop) | Toolkit for temporal cross-validation, part of the Data Science for Social Good predictive analytics framework |
| [Traces](https://github.com/datascopeanalytics/traces) | A library for unevenly-spaced time series analysis |
| [ta-lib](https://github.com/mrjbq7/ta-lib) | Calculate technical indicators for financial time series (python wrapper around TA-Lib) |
| [ta](https://github.com/bukosabino/ta) | Calculate technical indicators for financial time series |
| [tsfresh](https://github.com/blue-yonder/tsfresh) | Extracts and filters features from time series, allowing supervised classificators and regressor to be applied to time series data |
| [tslearn](https://github.com/rtavenar/tslearn) | Direct time series classifiers and regressors |
| [tspreprocess](https://github.com/MaxBenChrist/tspreprocess) | Preprocess time series (resampling, denoising etc.), still WIP |

## Specific model implementations

| Project name | Description |
| ------- | ------ |
| [ES-RNN forecasting algorithm](https://github.com/damitkwr/ESRNN-GPU) | Python implementation of the winning forecasting method of the M4 competition combining exponential smoothing with a recurrent neural network using PyTorch |
| [Deep learning methods for time series classification](https://github.com/hfawaz/dl-4-tsc) | A collection of common deep learning architectures for time series classification |
| [M4 competition](https://github.com/M4Competition) | Collection of statistical and machine learning forecasting methods |
| [LSTM-Neural-Network-for-Time-Series-Prediction](https://github.com/jaungiers/LSTM-Neural-Network-for-Time-Series-Prediction) | LSTM for forecasting model |  
| [LSTM_tsc](https://github.com/RobRomijnders/LSTM_tsc) | An LSTM for time series classification |
| [shapelets-python](https://github.com/mohaseeb/shaplets-python) |  Shapelet classifier based on a multi layer neural network |
| [ROCKET](https://github.com/angus924/rocket) | Time series classification using random convolutional kernels |
| [UCR_Time_Series_Classification_Deep_Learning_Baseline](https://github.com/cauchyturing/UCR_Time_Series_Classification_Deep_Learning_Baseline) |  Fully convolutional neural networks for state-of-the-art time series classification |
| [WTTE-RNN](https://github.com/ragulpr/wtte-rnn/) | Time to event forecast by RNN based Weibull density estimation |

# Time series data containers
For the purpose of doing machine learning with time series data, some key requirements for data containers are to handle (i) a single time series and multiple i.i.d. instances of time series (panel data), (ii) univariate and multivariate time series, as well as (iii) time heterogeneous data where time indices vary across instances and/or variables (e.g. unequal length series). While [Pandas](https://github.com/pandas-dev/pandas), the most flexible and powerful data container in Python, supports time series data, it fails to meet (iii), at least in it's intended use with cells containing only primitives (numbers, strings, etc) and not entire series.   

There is currently no consensus on how to best store time series data and no library that is flexible enough to meet all of the requirements as far as we know. 

| Project name | Description |
| ------- | ------ |
| [artic](https://github.com/man-group/arctic) | Arctic is a high performance datastore for numeric data. It supports Pandas, numpy arrays and pickled objects out-of-the-box, with pluggable support for other data types and optional versioning. |
| [Featuretools](https://github.com/Featuretools/featuretools) | Time series feature extraction, with possible conditionality on other variables with a pandas compatible relational-database-like data container |
| [xarray](https://github.com/pydata/xarray) | Labelled, multi-dimensional data structures as long as they have a shared time index |
| [xpandas](https://github.com/alan-turing-institute/xpandas) | Labelled 1D and 2D data container for storing type-heterogeneous tabular data of any type, including time series, and encapsulates feature extraction and transformation modelling in an sklearn-compatible transformer interface, work in progress. |
| [pysf](https://github.com/alan-turing-institute/pysf) | A scikit-learn compatible library for supervised forecasting |
| [pystore](https://github.com/ranaroussi/pystore) | PyStore is a simple (yet powerful) datastore for Pandas dataframes, and while it can store any Pandas object, it was designed with storing timeseries data in mind. It's built on top of Pandas, Numpy, Dask, and Parquet (via Fastparquet) | 
| [Dask bag](https://docs.dask.org/en/latest/bag.html) | A generic Dask container of Python objects with basic parallelised operations for selecting and manipulating data |


# Time series databases and frameworks
| Project Name | Description |
| ------- | ------ |
| [artic](https://github.com/manahl/arctic) | High performance datastore for time series and tick data |
| [automl_service](https://github.com/crawles/automl_service) | Fully automated time series classification pipeline, deployed as a web service |
| [cesium](https://github.com/cesium-ml/cesium) | Time series platform with feature extraction aiming for non uniformly sampled signals |
| [thunder](https://github.com/thunder-project/thunder) | Scalable analysis of image and time series data in Python based on spark |
| [whisper](https://github.com/graphite-project/whisper) | File-based time-series database format |
| [FinTime](https://cs.nyu.edu/shasha/fintime.html) | Financial time series database framework, design, benchmarks |
| [MNE](https://martinos.org/mne/stable/index.html) | Python software for exploring, visualizing, and analyzing neurophysiological time series data (MEG, EEG, etc) |

# Acknowledgements
Thanks to [Max Christ](https://github.com/MaxBenChrist/) who started the list [here](https://github.com/MaxBenChrist/awesome_time_series_in_python/blob/master/README.md). 