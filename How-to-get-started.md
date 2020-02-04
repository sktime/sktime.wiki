Welcome to our how to get started guide! If you can't find what you're looking for, [contact us](https://gitter.im/sktime/community). 

1. We assume familiarity with [scikit-learn](). If you haven't work with scikit-learn before, take a look at their [getting-started guide](https://scikit-learn.org/stable/getting_started.html). For more, just search the web,  there are plenty of online videos and tutorials! Even if you've used scikit-learn before, it may still be useful to read through their [developers' guide](https://scikit-learn.org/stable/developers/index.html). 

2. If you're familiar with scikit-learn, run the example notebooks on [Binder](https://mybinder.org/v2/gh/alan-turing-institute/sktime/master?filepath=examples); this runs the notebooks in the cloud and doesn't require you to install anything. Play around with the different notebooks to get to know sktime - if something doesn't look right, [chat to us](https://gitter.im/sktime/community) or [raise an issue](https://github.com/alan-turing-institute/sktime/issues/new/choose). 

3. Install sktime locally. This requires a working Python installation. To install Python, we recommend downloading the [Anaconda Distribution](https://www.anaconda.com) and following their installation instructions [here](https://docs.anaconda.com/anaconda/user-guide/getting-started/). You will also need Jupyter Notebooks (which should come with the default Anaconda Distribution), here's a [guide](https://jupyter.org/install.html) on how to get started with Jupyter. We also recommend using [conda environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html). Once you have a working Python environment, you should simply be able to run `pip install sktime`. 

4. Having installed sktime, run the example notebooks locally. You need to download or [clone]() the repository  from GitHub. You should then be able to [activate your conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) and launch Jupyter notebooks by running `jupyter notebook` in the root directory of the downloaded repository. 

4. In order to contribute to sktime, you need to [fork](https://help.github.com/en/articles/fork-a-repo) the repository on GitHub and create a local [clone](https://help.github.com/en/articles/cloning-a-repository) of it, following the instructions in our [contributing guidelines](https://github.com/alan-turing-institute/sktime/blob/master/CONTRIBUTING.md).

5. You may want install the development version of sktime based on the clone of your sktime fork. Check out our advanced installation instructions [here](https://github.com/alan-turing-institute/sktime/blob/dev/README.rst) - again, if you get stuck, simply [chat to us](https://gitter.im/sktime/community). 

6. See if you can run the unit tests using [pytest](https://docs.pytest.org/en/latest/contents.html) by running `pytest` in the root directory of the repository. 

6. Finally, please take a look at our [Code of Conduct](https://github.com/alan-turing-institute/sktime/blob/master/CODE_OF_CONDUCT.md)

Once everything is set up and working, you can start implementing your contributions and [create a PR](https://github.com/alan-turing-institute/sktime/blob/master/CONTRIBUTING.md). And that's it - you've made a start!