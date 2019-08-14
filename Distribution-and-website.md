# Distribution

When releasing a new sktime version, follow these steps:
1. Update the version number in the [`__init__.py`](https://github.com/alan-turing-institute/sktime/blob/master/sktime/__init__.py) file in the root directory using [semantic versioning](https://semver.org).
2. Update the online documentation on the website as described below. 
2. Push all changes to the protected `master` branch via a pull request, ideally following the recommended [Git workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) with a separate release branch that collects all the new changes.
3. Create a new [release](https://help.github.com/en/articles/creating-releases) on Github using [tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging) with [semantic versioning](https://semver.org).
3. Distribute the new version via [pypi](https://pypi.org/project/sktime/) following the steps [here](https://packaging.python.org/tutorials/packaging-projects/).

# Website
A remarks on updating the website:
* Create symbolic links using `ln -s <file> <new_file>` to link the original tutorial notebooks in the example folder to the example folder in `sktime/documentation/source/examples/` or use the bash helper script `update_documentation.sh` in `sktime/documentation`.
* Update the `examples.rst` adding any new tutorial notebooks.
* If needed, make changes to the website configuration in `conf.py`.
* If needed, update the `index.rst` file to change the home page of the website and to add new pages. For example, add new pages by adding new `.rst` files to the `sktime/documentation/source/` folder.
* Finally, check website locally before pushing: first run `make html` in `sktime/documentation/` directory to create and update html files, then open `sktime/documentation/build_doc_site/index.html` in browser to check website.  