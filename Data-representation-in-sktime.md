## Representing time series data
Time series data comes in many different forms and there are many different ways to represent them. For an overview, see our [paper](https://arxiv.org/pdf/1909.07872.pdf) or this [document](https://github.com/MaxBenChrist/awesome_time_series_in_python/blob/master/standardize_time_series_formats.md) by one of the tsfresh developers. For the ongoing discussion about data representation in sktime, see [issue #15](https://github.com/alan-turing-institute/sktime/issues/15). 

When learning with time series, it is important to understand the different forms such data may take. The data can come in the form of a single (or univariate) time series; but in many applications, multiple time series are observed. It is crucial to distinguish the two fundamentally different ways in which this may happen:
* Multivariate time series data, where two or more variables are observed over time, with variables representing different kinds of measurements within a single experimental unit;
* Panel data, sometimes also called longitudinal data, where multiple independent instances of the same kinds of measurements. While it is implausible to assume the different univariate component time series to be i.i.d. In multivariate data, in panel data, the i.i.d. assumption with respect to the different instances is plausible. However, time series observations within a given instance are still likely to depend on previous observations. In addition, panel data may be multivariate, which corresponds to i.i.d. instances of multivariate time series. In this case, the different instances are i.i.d., but the univariate component series within an instance are not.

This richness of generative scenarios is mirrored not only in a richness of learning tasks applicable to such data, but also in a richness of data representations. To name just two examples, panel data is often represented:

* in the long format, with rows representing time points and columns representing the unique identifier of independent instances and variables;
* in the wide format, with rows representing instances and columns representing time points.

For the purpose of specifying and applying machine learning workflows to time series data, some key requirements for data containers are to handle:
* a single time series as well as multiple i.i.d. instances of time series (panel data), 
* univariate and multivariate time series, and
* time heterogeneous data where time indices vary across instances and/or variables (e.g. unequal length series). 

There is currently no consensus on how to best represent time series data for this purpose, and to the best of our knowledge, there is no library that is flexible enough to meet all of the requirements. For a list of available data containers that we have considered, please see our [wiki entry on related software](https://github.com/alan-turing-institute/sktime/wiki/Related-software#time-series-data-containers). 


## How does sktime represent time series data?
For the purpose of machine learning with time series, the common formats of representing time series have drawbacks. We decided to follow the scikit-learn's and the standard mathematical representation, with rows representing i.i.d. instances and columns representing variables. To meet the requirements above, we extend this representation by allowing variables to not only represent primitive values (e.g. integers, floats and strings) but also entire series. 

To do this, sktime uses [pandas](https://pandas.pydata.org) data containers, but in a slightly different way than the intended usage. Pandas data containers are designed to store primitive data types in their cells, e.g. integers, floats or strings. Technically, however, pandas cells can store arbitrary types. Inspired by [xpandas](https://github.com/alan-turing-institute/xpandas), we exploit this possibility to store not just primitive types, but entire series in cells. This gives us a very flexible representation of time series data. It enables us to represent time heterogenous series, i.e. series which do not share a common time index across instances and/or variables. At the same time, we can still make use of most of pandas' functionality and familiar interface. Nevertheless, there are a number of disadvantages, which we try to address in future work (see below).

## Why not xarray?
* xarray only supports equal length series and series that share a common time index (grid like time series data)
* Padding unequal length series may be one solution so that one could still use xarray, but we would then have make sure to distinguish between actually missing values and padded values. One way to achieve this (as suggested by Omar) is to introduce a new type (e.g. `sktime.pad`) to distinguish it from `np.nan`.  

## Extending pandas
In future work, we hope to add functionality to pandas. Our main reasons for extending pandas are as follows:

* Typing columns with new types for time series,
* Typing of columns based on scitypes to provide counterpart to task objects and estimator compatibility checks (for more details, see e.g. [MLJ's scitype module](https://github.com/alan-turing-institute/ScientificTypes.jl)),
* Single input checks which create flags in the data container, rather than running the checks every time the data is passed to an estimator (e.g. checking data against column types, presence of missing values, unequal length series, shared time index, univariate or multivariate, presence of additional time-constant variables),
* Separation of additional meta-data, e.g. flags from input checks and scitypes,
* More efficient slicing/selecting in nested dataframe, especially in the time index/dimension,
* More efficient nesting and un-nesting operations (e.g. tabularisation), repeated and possibly unnecessary data re-formatting can be a bottleneck, as composite implementations of highly composite learner have shown,
* Intuitive user interface for time series data, optimally similar to familiar pandas data containers, 

Other reasons are:
* linking data to file via secure hash values,
* typing columns using scientific types (scitypes) to allow for task and estimator look ups and compatibility checks with the given data. 


## Alternative data containers in Python
* [numpy structured arrays](https://docs.scipy.org/doc/numpy/user/basics.rec.html)
* [awkward-array](https://github.com/scikit-hep/awkward-array)
* [modin.pandas](https://github.com/modin-project/modin)
* [datatable](https://www.h2o.ai/blog/speed-up-your-data-analysis-with-pythons-datatable-package/)
* sparse numpy/scipy arrays
* tensorflow [ragged tensors](https://www.tensorflow.org/guide/ragged_tensor)
* pandas custom series with [ExtensionArrays](https://pandas.pydata.org/pandas-docs/stable/development/extending.html)
* [xarray](http://xarray.pydata.org/en/stable/)