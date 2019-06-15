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

**Day 1 – Introductions, tutorials, user testing.**

* 9-10am arrival, registration, breakfast

*arrival*: Torrington Place 1-19, ground floor, main entrance reception, please wait in lobby

* 10am-11:00am: welcome, introduction rounds (what bring to table, expectations, interest), overview of week, fire walk
* 11am – 12:30pm: (short) Julia intro, MLJ intro
* 12:30pm: lunch
* 1:30-2:30pm: MLJ user testing
* 2:30pm – 4pm: time series learning intro, (short) scikit-learn reminder, sktime intro 
* 4pm – 5pm: sktime user testing
* Evening: dinner/social

**Day 2 – API overview, writing new models, contributing interfaced models**
* 10am – 10:45am: ML APIs, with focus on “joint principles”; contrib via Github
* 10:45am – 11:30am: MLJ/sktime interfaces, interfacing models, models to interface (medium difficulty projects)
* 11:30am: discussion of projects, brainstorming and coordination (split in groups) 
* 11:30am – 5pm: user testing/ model implementation
* 12:30pm: lunch
* 4pm: joint design questions discussion
* Evening: dinner

**Day 3 – special projects**
* 10-11am: “MLJ special projects part I”: tutorial & todos -> Turing.jl integration 
* 11am – 1pm: work + lunch
* 1-2pm: “sktime special projects part I”: tutorial & todos -> pipelines and reduction
* 2-5pm: work
* 4pm post: joint design questions discussion 
* Evening: dinner/social

**Day 4 – special projects**
* 10-11am: “sktime special projects part II”: tutorial & todos -> supervised forecasting, deep learning 
* 11am – 1pm: work + lunch
* 1-2pm: “MLJ special projects part II”: tutorial & todos -> MLJFlux.jl (flux integration)
* 2-5pm: work
* 4pm post: joint design questions discussion 
* Evening: dinner

**Day 5 – wrap-up and next step**
* 10am – 2pm: work & lunch
* 2-3:30pm: next steps discussion, planning 
* 3:30-4pm: goodbye
* 4pm post: social

# Projects

## Time series classification
* **Workshop Project 1: Time Series Classification with Deep Learning.** Lead James Large. 
https://github.com/alan-turing-institute/sktime/projects/5

Deep learning has become the most popular approach for time series classification. In this project we wish to provide an interface between sktime and keras that makes it easy to develop alternative network structures within the same framework we use for other classification algorithms. List of tasks is here
For background, the starting point is this paper 
https://arxiv.org/abs/1809.04356
the lead author, Hassan Fawaz, has begun the integration. 
* **Workshop Project 2 Time Series Classification with Shapelets.** Lead David Guijo
https://github.com/alan-turing-institute/sktime/projects/6
Shapelets are a popular time series data mining primitive. We use them as a transform (overlap with project 5). Other popular uses are as a forest and as a form of convolution. There is some shapelet functionality already in sktime. This project will look at standardising this, then porting in popular variants, such as Shapelet Forest 
paper (https://dl.acm.org/citation.cfm?id=2992709) repo (https://github.com/isakkarlsson/wildboar)

* **Workshop Project 3 Time Series Classification with Dictionary Based Classifiers**. Lead Matthew Middlehurst.
https://github.com/alan-turing-institute/sktime/projects/7
dictionary based classifiers count the frequency of patterns, then classify based on the similarity of a series. For each series, the steps involve running a sliding window across the whole series. For each window, the sub-time series is discretised into a word (sequence of discrete symbols). A count is made of the occurrence of each word, and the resulting histogram is used as features to classify. A good visual is here (https://www2.informatik.hu-berlin.de/~schaefpa/boss/).
This project will involve adding the functionality of three algorithms to sktime. 
1) Bag-of-Patterns (BoP)  (http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.444.177&rep=rep1&type=pdf)
2) Bag-of-SFA-Symbols (BOSS) (https://www2.informatik.hu-berlin.de/~schaefpa/boss.pdf)
3) Word ExtrAction for time SEries cLassification (WEASEL)  (https://arxiv.org/pdf/1701.07681.pdf)
The author of the last two papers, Patrick Schäfer <patrick.schaefer@hu-berlin.de> is happy to help. There is a python implementation here to use as a comparison https://github.com/johannfaouzi/pyts/tree/master/pyts

* **Workshop Project 4: Time Series to Series Transformers** Lead Tony Bagnall
https://github.com/johannfaouzi/pyts/tree/master/pyts
Many time series tasks are based on transformation. This project will involve the inclusion of many popular transformation based techniques. This is a good project for those getting started, as most transformations can be performed by interfacing to sklearn.  
https://github.com/alan-turing-institute/sktime/projects/7
Details of existing implementations we might use are here. 
https://github.com/alan-turing-institute/sktime/issues/6
We are happy to interface to tools from common packages such as scipy, but will want to port in code from less established repos such as tslearn. 


## Forecasting
* Integrate existing methods, see e.g. baselines and more advanced methods from the [M4 competition](https://github.com/M4Competition/M4-methods), 
* Adding regressor counterparts to existing time series classifiers, e.g. TimeSeriesForestRegressor 
* Implement pipeline and transformer functionality for classical forecasting,
* Develop tuning framework,
* Extend orchestration and evaluation from time series classification to forecasting setting,
* Add other reduction strategies.

## Supervised forecasting
tbc