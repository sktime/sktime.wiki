contributors: @fkiraly, @lynnssi, @mloning

## Contents

### Introduction
"Introduction to SKTIME, motivation, structure, high-level how to use"

* assumption about users: basic understanding of scikit-learn/tabular setting
* introductory example showing that there are multiple learning tasks in a time series context
* "there are many dedicated time series algorithms, you don't have to use deep learning to solve time series problems"

### Overview of time series learning tasks

* task diagnosis (flow diagram): "how to diagnose which task you are dealing with" - include tasks that we currently do not support
* reduction: how to adapt an algorithm for one task to solve another related task (diagram of reduction relations between learning tasks/algorithms)
* three aspects of task specification: generative setting, learning, evaluation

### Time series transformations
* many time series specific algorithms are compositions of prior transformations and tabular algorithms from scikit-learn
* series-to-series, series-to-primitive 
* variations: fitted to single series or across independent instances
* compositor: apply transforms locally (e.g. on interval) or globally over entire time series

### Time series classification
"predicting a categorical target variable from time series"
* example (data generators)
* specifying the task:
    * assumed generative settings (data format: univariate, multivariate, panel data; statistical dependency structure)
    * learning (input/output of algorithm type)
    * evaluation
* variations (univariate, multivariate, online learning)
* algorithm taxonomy:
    * dictionary-based 
    * frequency-based (e.g. RISE)
    * interval-based (e.g. TSF)
    * shapelet-based
    * distance-based
    * deep-learning
* guidance on algorithm choice 

### Time series regression
"predicting a continuous target variables from time series"
* example
* assumed generative settings (data format: univariate, multivariate, panel data; statistical dependency structure)
* learning (input/output of algorithm type)
* evaluation

### Time series clustering


### Forecasting
"temporal forward prediction"
* example
* assumed generative settings (data format: univariate, multivariate, panel data; statistical dependency structure)
* learning (input/output of algorithm type)
* evaluation


### Time series annotation
"annotating time points"
e.g. anomaly detection/outlier detection
* example
* assumed generative settings (data format: univariate, multivariate, panel data; statistical dependency structure)
* learning (input/output of algorithm type)
* evaluation


