The [Alan Turing Institute](https://turing.ac.uk) is developing ML/AI toolboxes, including
* a Julia package called [MLJ](https://github.com/alan-turing-institute/MLJ.jl), Machine Learning in Julia,
* the sktime Python package.

# Aims
The aims of this joint development sprint are to:
* Conduct first-line user testing of our latest stable version,
* Create tutorials,
* Improve documentation,
* Interface, implement or integrate existing models from other packages,
* Implement new features.

# Schedule
tbc

# Potential projects

## Time series classification
* Workshop Project 1: Time Series Classification with Deep Learning. Lead James Large. 
https://github.com/alan-turing-institute/sktime/projects/5

Deep learning has become the most popular approach for time series classification. In this project we wish to provide an interface between sktime and keras that makes it easy to develop alternative network structures within the same framework we use for other classification algorithms. List of tasks is here
For background, the starting point is this paper 
https://arxiv.org/abs/1809.04356
the lead author, Hassan Fawaz, has begun the integration. 
* Workshop Project 2
https://github.com/alan-turing-institute/sktime/projects/6
Shapelets are a popular time series data mining primitive. We use them as a transform (overlap with project 5). Other popular uses are as a forest and as a form of convolution. There is some shapelet functionality already in sktime. This project will look at standardising this, then porting in popular variants, such as Shapelet Forest 
paper (https://dl.acm.org/citation.cfm?id=2992709) repo (https://github.com/isakkarlsson/wildboar)


## Forecasting
* Implement pipeline and transformer functionality for classical forecasting,
* Develop tuning framework,
* Extend orchestration and evaluation from time series classification to forecasting setting,
* Add other reduction strategies.

## Supervised forecasting
tbc