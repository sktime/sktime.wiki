## Representing time series data
Time series data comes in many different forms and there are many different ways to represent them. For an overview, see our [paper](https://arxiv.org/pdf/1909.07872.pdf). For the ongoing discussion about data representation, see [issue #15](https://github.com/alan-turing-institute/sktime/issues/15).

When learning with time series, it is important to understand the different forms such data may take. The data can come in the form of a single (or univariate) time series; but in many applications, multiple time series are observed. It is crucial to distinguish the two fundamentally different ways in which this may happen:
* Multivariate time series data, where two or more variables are observed over time, with variables representing different kinds of measurements within a single experimental unit;
* Panel data, sometimes also called longitudinal data, where multiple independent instances of the same kinds of
In multivariate data, it is implausible to assume the different univariate component time series are i.i.d. In panel data, the i.i.d. assumption applied to the different instances is plausible, while time series observations within a given instances may still depend on adjacent observations. In addition, panel data may be multivariate, which corresponds to i.i.d. instances of multivariate time series. In this case, the different instances are i.i.d., but the univariate component series within an instance are not.

This richness of generative scenarios is mirrored not only in a richness of learning tasks applicable to such data, but also in a richness of data representations. For example, panel data is often represented in one of the following two ways:

* In the long format, rows represent time points and columns represent the unique identifier of independent instances and variables.
* In the wide format, rows represent instances and columns represent time points.

 
## How does sktime represent time series data?
For the purpose of machine learning with time series, the common formats of representing time series have drawbacks. In machine learning, it is important to clearly represent and separate observations from different independent instances and different kind of measurements (variables). Because of this, we choose to choose to follow scikit-learn's data representation based on numpy arrays by representing instances as rows and variables as columns, but extending it by allowing variables to consist not only of primitive values but also of entire time series. 

sktime uses pandas data containers, but in a slightly different way than they are intended to be used. Pandas data containers are intended to store primitive types in their cells, e.g. integers, floats or strings. Technically, however, pandas cells can store arbitrary types. We make use of this technical possibility to store series in the cells. This gives us a very flexible representation of time series data, enabling us to represent series which do not share a common time index across instances and/or variables. 

There are alternative data containers in Python that we considered, for an overview see our [wiki entry on related software](https://github.com/alan-turing-institute/sktime/wiki/Related-software). 

## Why not xarray?
* xarray only supports equal length series and series that share a common time index (grid like time series data)
* Padding unequal length series may be one solution so that one could still use xarray, but we would then have make sure to distinguish between actually missing values and padded values. One way to achieve this (as suggested by Omar) is to introduce a new type (e.g. `sktime.pad`) to distinguish it from `np.nan`.  

## Extending pandas
In future work, we hope to add functionality to pandas. Our reasons for extending pandas are as follows:

* typing time series columns,
* typing columns using scientific types (scitypes),
* separation of meta-data for high-level interface,
* single input checks (checking data against column types, presence of missing values, unequal length series, shared time index, etc.)
* slicing/selecting in nested dataframe, with time as third dimension,
* linking data to file via secure hash values.

## Key data container requirements  
* Inspectability, especially regarding (implicit) type, content, format; e.g., to allow type checks or content dependent control statements - one of the reasons we were considering xpandas as a custom solution
* Efficiency and access layer - repeated and possibly unnecessary data re-formatting can be a bottleneck, as composite implementations of highly composite learner such as RISE/BOSS have shown
* Light-weight and intuitive user interface, optimally pandas data frame like 