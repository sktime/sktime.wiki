## Introduction
sktime is not a pure Python package. sktime contains some Cython and C files that need to be compiled before they can be used. 

We could of course leave it to users to compile the files locally, however this requires users to have the necessary compiler installed and compilation often isn't very straightforward. To make it easier for users, we distribute compiled files. 

The compiled files, also called wheels, are specific to the Python versions and [platforms]([platform-specific](https://packaging.python.org/guides/distributing-packages-using-setuptools/#platform-wheels)) (or operating system, i.e. Linux, MacOS, Windows). We rely on continuous integration (CI) services to compile and package all files across different Python versions and platforms. 

More info can be found here:
* [Cython guide on compilation/distribution](https://cython.readthedocs.io/en/latest/src/userguide/source_files_and_compilation.html), 
* [Python guide for packaging](https://packaging.python.org/guides/)

## Release instructions
When releasing a new sktime version, follow these steps:
1. Update the version number in the [`__init__.py`](https://github.com/alan-turing-institute/sktime/blob/master/sktime/__init__.py) file in the root directory using [semantic versioning](https://semver.org).
2. Update the online documentation on the website as described below. The website is deployed automatically on `master` branch using travis and Github pages.
2. Push all changes to the protected `master` branch via a pull request, ideally following the recommended [Git workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) with a separate release branch that collects all the new changes.
3. Create a new [release](https://help.github.com/en/articles/creating-releases) on Github using [tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging) with [semantic versioning](https://semver.org).
3. Changes on master (or new tags depending on CI configuration) will trigger new builds on the CI services which provide the wheels for different platforms, either via automatic deployment to Github releases or as downloadable build artefacts.  
3. Collect all platform-specific wheels in local `/dist` folder and distribute the new version via [pypi](https://pypi.org/project/sktime/) following the steps [here](https://packaging.python.org/tutorials/packaging-projects/). See available wheels on pypi [here](https://pypi.org/simple/sktime/).

## Website
Instructions for updating the website:
* Create symbolic links using `ln -s <file> <new_file>` to link the original tutorial notebooks in the example folder to the example folder in `sktime/documentation/source/examples/` or use the bash helper script `symlink_examples` in `sktime/documentation`.
* Update the `examples.rst` adding any new tutorial notebooks.
* If needed, make changes to the website configuration in `conf.py`.
* If needed, update the `index.rst` file to change the home page of the website and to add new pages. For example, add new pages by adding new `.rst` files to the `sktime/documentation/source/` folder.
* Finally, check website locally before pushing: first run `make html` in `sktime/documentation/` directory to create and update html files, then open `sktime/documentation/build_doc_site/index.html` in browser to check website.  
* When deploying the website on a custom domain, make sure to add the corresponding option to travis (see `.travis.yml`).