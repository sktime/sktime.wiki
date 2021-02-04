
# Scitype interface specification: forecaster

## Conceptual model

### Conceptual model: the data

Forecasters operate on the following conceptual data model with data objects:
* observation times $t_1 < t_2 <\dots \in \mathbb{R}$, also called time stamps below.
* endogeneous observation values $y_1, y_2,\dots \in E$, where $E$ is a data frame row domain which may include missing data (usually but not necessarily $\mathbb{R}^n$ for some $n\in \mathbb{N}$). The value $y_i$ is interpreted to be observed at time $t_i$; we will alternatively write $y(t_i)$ for $y_i$.
* temporal exogeneous observation values $x_1, x_2, dotx, \in E'$, where $E'$ is a data frame row domain which may include missing data (usually but not necessarily $\mathbb{R}^{n'}$ for some $n'\in \mathbb{N}$). The value $x_i$ is interpreted to be observed at time $t_i$; we will alternatively write $x(t_i)$ for $x_i$.
* non-temporal exogeneous observation values $x'_1, x'_2, dotx, \in E''$, where $E''$ is a data frame row domain which may include missing data (usually but not necessarily $\mathbb{R}^{n'}$ for some $n'\in \mathbb{N}$). The value $x'_i$ is interpreted to be observed at time $t_i$; we will alternatively write $x'(t_i)$ for $x'_i$.

Of all indices occurring above, there are potentially infinitely many.

The data model above does not distinguish whether data has been actually "observed"; it only specifies the objects that in-principle *can* be observed.

The endogeneous and temporal exogeneous values are assumed to be "temporal", i.e., $y(t_i)$ is in-principle knowable/measurable only if current time is larger than $t_i$. The temporal exogeneous values are assumed to be "non-temporal", i.e., in-principle knowable irrespective of current time (or ahead of current time for all practical purposes).

### Conceptual model: forecaster

A forecaster is a parametric entity object (or stateful object) that has the following state variables:
* $\tau\in \mathbb{R}$, called the cut-off. Intuitively, $\tau$ is the forecaster's present time, i.e., a "now-time" state variable.
* a model representation, without any explicit domain specification.

A forecaster has two states:
* unfitted - in this state, no data has been ingested. In this state, the state variables are not set.
* fitted - in this state, some data has been ingested. In this state, a model representation and a cut-off are set.

A forecaster can transition from unfitted to fitted; once fitted, it remains fitted.

A forecaster has the following scitype-defining methods:
* `fit` - fitting, "first time ingesting of data". This method is invoked at some current time $T$. This method gives the forecaster access to some $t_i$, and some or all $x'(t_i)$; it also gives access to some $y(t_i), x(t_i)$ where $t_i\le T$. The method updates the state variable $\tau \leftarrow T$, stores a model representation, and sets the forecaster's state to fitted. Intuitively, invoking `fit` models the first time behaviour when data is ingested to the forecaster.
* `predict` - forecasting or prediction. This method requires the forecaster to be in fitted state. This method queries and outputs predictions $\widehat{y}(t'_i)$ for some $y(t'_i)$. The query is passed to the method as the (finite length) sequence $t'_1,\dots, t'_N$ for which predictions are queried; the method returns the predictions $\widehat{y}(t'_i)$. In addition, some or all $x'(t'_i)$ may be passed here. The state is not changed. It is not necessarily assumed that $t'_i > \tau$ for all $i$, i.e., some predictions might be "hindcasts" instead of foreasts in the strict sense.
* `update` - updating the forecaster with new data, "ingesting additional data", while time progresses. This method requires the forecaster to be in fitted state. This method is called at some time $T>\tau$, and sets the state $\tau$ to the new current time $T$. It gives the forecaster access to some additional $t_i$, and some or all $x'(t_i)$; it also gives access to some $y(t_i), x(t_i)$ where $t_i\le T$. The method updates the model representation. The state is not changed. Intuitively, invoking `update` models the process of updating model representation as time progresses, ingesting additional data. 

The concrete implementation of the three methods `fit`, `predict`, `update` combined defines a specific forecaster; behaviour is possibly parametric, dependent on the same parameters as the forecaster.

Note: it is expressly not assumed nor excluded that ingesting data in multiple chunks through `fit` and multiple uses of `update` results in the same model representation as ingesting the same data as a singel chunk, through a single application of `fit`.

### Restrictions of implemented interface

In comparison to the fulll conceptual model, a number of restrictions apply to the conceptual model supported by the `sktime` interface:
* support only for univariate endogenous observations, i.e., $E$ is a primitive value domain, i.e., $E$ is finite (categorical) or $E=\mathbb{R}$. This is a major restriction, and we aim to provide support for multivariate endogeneous observations in the future.
* when ingesting data through `fit`, the latest timestamp is assumed to be identical with the present time; i.e., when ingesting data with times $t_1,\dots, t_N$, the cut-off $\tau$ is always set to $t_N$ (this is not the case for `update`)
* no declarative distinction between temporal and non-temporal exogeneous observations.


## Software interface specification

This section describes the interface contract that any estimator following the forecaster scitype are expected to fulfil.


### Core interface 

### Inheritance requirements and class template

### Mandatory methods to implement


### Optional methods to implement

