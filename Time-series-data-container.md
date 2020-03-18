Contributors: @fkiraly, @matteogales, @mloning, @big-o, @prockenschaub

For preliminary discussions, see issue [#15](https://github.com/alan-turing-institute/sktime/issues/15).

For development work, see the [sktime/data-container](https://github.com/sktime/data-container) repository.

## Contents
* [Problem statement](#Problem-statement)
    * [Representing time series](#Representing-time-series)
    * [Data container requirements](#Data-container-requirements)
* [Proposals: extending pandas](#Proposals:-extending-pandas)
    * [Nested dataframe](#Nested-dataframe)
    * [Extension array](#Extension-arrays)
* [List of Python data containers](#Alternative-data-containers)

# Problem statement
## Representing time series
Time series data comes in many different forms and there are different ways to represent them. For an overview, see our [paper](https://arxiv.org/pdf/1909.07872.pdf) or this [document](https://github.com/MaxBenChrist/awesome_time_series_in_python/blob/master/standardize_time_series_formats.md) by one of the tsfresh developers. 

Data containers are fundamental to any toolbox, as they determine how data is stored, accessed and manipulated. 

There are various data containers in Python, with pandas and numpy being the most popular ones. However, all of them have important shortcomings for the purpose of modelling and evaluating machine learning workflows with time series.

For machine learning with time series, it is important to understand the different forms such data may take. The data can come in the form of a single (or univariate) time series; but in many applications, multiple time series are observed. It is crucial to distinguish the two fundamentally different ways in which this may happen:
* Multivariate time series data, where two or more variables are observed over time, with variables representing different kinds of measurements within a single experimental unit;
* Panel data, sometimes also called longitudinal data, where multiple independent instances of the same kinds of measurements. While it is implausible to assume the different univariate component time series to be i.i.d. In multivariate data, in panel data, the i.i.d. assumption with respect to the different instances is plausible. However, time series observations within a given instance are still likely to depend on previous observations. In addition, panel data may be multivariate, which corresponds to i.i.d. instances of multivariate time series. In this case, the different instances are i.i.d., but the univariate component series within an instance are not.

This richness of generative scenarios is mirrored not only in a richness of learning tasks applicable to such data, but also in a richness of data representations. To name just two examples, panel data is often represented:

* in the long format, with rows representing time points and columns representing the unique identifier of independent instances and variables;
* in the wide format, with rows representing instances and columns representing time points.

Note that both have important drawbacks for the machine learning workflows: 
* in the long format, rows no longer represent i.i.d. instances, so that any operation over i.i.d. instances, like for example random sampling as in cross-validation, has to be blocked by instances. 
* in the wide format, only univariate data can be represented (unless column names also encode variable names in addition to time points which introduces more complications).

## Data container requirements 
For the purpose of specifying and applying machine learning workflows to time series data, key requirements for data containers are to handle:
* a single time series as well as multiple i.i.d. instances of time series (panel data), 
* univariate and multivariate time series, and
* time heterogeneous data where time indices vary across instances and/or variables (e.g. unequal length series).
* keep track of index of series (time series vs sequences),
* keep track of meta-data (having a data container with meta-data allows to update the meta-data when applying data transformations, e.g. in pipelines),
* be intuitive (e.g. following standard mathematical notation with X being feature matrix with rows representing i.i.d. instances and columns representing variables and y being the target vector to predict),
* handle type-heterogeneous data (e.g. time series data combined with scalar data, or float, integer and string values)

To the best of our knowledge, there is no library that is flexible enough to meet all of the requirements, and there is no consensus on how to best represent time series data for this purpose. 

For a list of available data containers that we have considered, please see our [wiki entry on related software](https://github.com/alan-turing-institute/sktime/wiki/Related-software#time-series-data-containers).

# Proposals: extending pandas
Initially, we decided to use [pandas](https://pandas.pydata.org), because it 
* one of the most developed data containers in Python,
* familiar to most,
* handles time indexes,  
* keeps track of meta-data, and
* handles type-heterogenous data.

However, in its intended usage, pandas can store only primitive (or scalar) values. Consequently, panel data with multiple i.i.d. instances are usually represented in either the wide or the long format, both having important drawbacks as discussed above. Hence, we decided to extend pandas. 

There are a number of additional reasons to extend pandas:
* Typing columns with new types for time series,
* Typing of columns based on scitypes to provide counterpart to task objects and estimator compatibility checks (for more details, see e.g. [MLJ's scitype module](https://github.com/alan-turing-institute/ScientificTypes.jl)),
* Single input checks which create flags in the data container, rather than running the checks every time the data is passed to an estimator (e.g. checking data against column types, presence of missing values, unequal length series, shared time index, univariate or multivariate, presence of additional time-constant variables),
* Separation of additional meta-data, e.g. flags from input checks and scitypes,
* More efficient slicing/selecting in time index/dimension,


## Nested dataframe
While pandas data containers are designed to store only primitive data types in their cells, technically cells can store arbitrary types. This gives us a very flexible representation of time series data. It enables us to represent time heterogenous series, i.e. series which do not share a common time index across instances and/or variables. At the same time, we can still make use of most of pandas' functionality and familiar interface. 

This is inspired by [xpandas](https://github.com/alan-turing-institute/xpandas). 

However, there are a number of disadvantages:
* unintuitive to most users who are familiar with the intended usage of pandas,
* not very performant.

## Extension arrays
pandas comes with its own extension class for dataframe columns, called [ExtensionArrays](https://pandas.pydata.org/pandas-docs/stable/development/extending.html). ExtensionArrays allow to store data in arbitraries ways, subject to only some requirements so that it still is compatible with the dataframe structure. 

The idea is to represent time series as a new column type, which internally stores time series as 2d numpy arrays for equal length series. For unequal length series, we will consider [awkward-array](https://github.com/scikit-hep/awkward-array). 


# Alternative data containers

| Data container | Comments |
|---|---|
| [numpy structured arrays](https://docs.scipy.org/doc/numpy/user/basics.rec.html) |  |
|[awkward-array](https://github.com/scikit-hep/awkward-array)| |
|[modin.pandas](https://github.com/modin-project/modin) | extends pandas, no additional time series features, but more performant |
| [datatable](https://www.h2o.ai/blog/speed-up-your-data-analysis-with-pythons-datatable-package/) | |
| sparse numpy/scipy arrays | |
| TensorFlow [ragged tensors](https://www.tensorflow.org/guide/ragged_tensor) | |
| [xarray](http://xarray.pydata.org/en/stable/) | supports only grid-like, equal-length series |
| 3d numpy array | used in tslearn, with padding for unequal length series |
| [artic](https://github.com/man-group/arctic) | Arctic is a high performance datastore for numeric data. It supports Pandas, numpy arrays and pickled objects out-of-the-box, with pluggable support for other data types and optional versioning. |
| [Featuretools](https://github.com/Featuretools/featuretools) | Time series feature extraction, with possible conditionality on other variables with a pandas compatible relational-database-like data container |
| [xarray](https://github.com/pydata/xarray) | Labelled, multi-dimensional data structures as long as they have a shared time index |
| [xpandas](https://github.com/alan-turing-institute/xpandas) | Labelled 1D and 2D data container for storing type-heterogeneous tabular data of any type, including time series, and encapsulates feature extraction and transformation modelling in an sklearn-compatible transformer interface, work in progress. |
| [pysf](https://github.com/alan-turing-institute/pysf) | A scikit-learn compatible library for supervised forecasting with its own data container |
| [pystore](https://github.com/ranaroussi/pystore) | PyStore is a simple (yet powerful) datastore for Pandas dataframes, and while it can store any Pandas object, it was designed with storing timeseries data in mind. It's built on top of Pandas, Numpy, Dask, and Parquet (via Fastparquet) | 
| [Dask bag](https://docs.dask.org/en/latest/bag.html) | A generic Dask container of Python objects with basic parallelised operations for selecting and manipulating data |
