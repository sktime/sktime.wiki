# Packaging and distribution
sktime has some Cython files that have to be compiled before they can be used. One option to achieve this is to make users compile the source code on their operating systems. This, however, requires all users to have or install a compiler. To avoid this, we follow [Cython's recommendation](https://cython.readthedocs.io/en/latest/src/userguide/source_files_and_compilation.html) and try to distribute the compiled files directly. Compiled files (or wheels) are [platform-specific](https://packaging.python.org/guides/distributing-packages-using-setuptools/#platform-wheels) (Linux, MacOS, Windows). To distribute wheels for users on different platforms, we use continuous integration (CI) services, including travis and appveyor, which allow to compile sktime on different platforms and download the resultant wheels for distribution. Alternative CI services include azure-pipelines and circle CI. 

The basic configuration files are `.travis.yml` and `appveyor.yml`, which rely on scripts adapted from scikit-learn in `sktime/build_tools/`.

For useful guides to packaging and distribution, see this [overview](https://packaging.python.org/guides/).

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
* Create symbolic links using `ln -s <file> <new_file>` to link the original tutorial notebooks in the example folder to the example folder in `sktime/documentation/source/examples/` or use the bash helper script `update_documentation.sh` in `sktime/documentation`.
* Update the `examples.rst` adding any new tutorial notebooks.
* If needed, make changes to the website configuration in `conf.py`.
* If needed, update the `index.rst` file to change the home page of the website and to add new pages. For example, add new pages by adding new `.rst` files to the `sktime/documentation/source/` folder.
* Finally, check website locally before pushing: first run `make html` in `sktime/documentation/` directory to create and update html files, then open `sktime/documentation/build_doc_site/index.html` in browser to check website.  