## Introduction
sktime is not a pure Python package. sktime contains some Cython and C files that need to be compiled before they can be used. 

We could of course leave it to users to compile the files locally, however this requires users to have the necessary compiler installed and compilation often isn't very straightforward. To make it easier for users, we distribute compiled files. 

The compiled files, also called wheels, are specific to the Python versions and [platforms]([platform-specific](https://packaging.python.org/guides/distributing-packages-using-setuptools/#platform-wheels)) (or operating system, i.e. Linux, MacOS, Windows). We rely on continuous integration (CI) services to compile and package all files across different Python versions and platforms. 

More info can be found here:
* [Cython guide on compilation/distribution](https://cython.readthedocs.io/en/latest/src/userguide/source_files_and_compilation.html), 
* [Python guide for packaging](https://packaging.python.org/guides/)

## Release instructions
You can find our releases [here](https://github.com/alan-turing-institute/sktime/releases). 

To make a new release, you need write access on our master branch. 

We use continuous integration services to automatically build and distribute new releases based on [tagged commits](https://git-scm.com/book/en/v2/Git-Basics-Tagging). To make the release process easier, we have an interactive script that you can follow. Simply run:

```bash
make release
```

This calls [maint_tools/make_release.py](https://github.com/alan-turing-institute/sktime/blob/master/maint_tools/make_release.py) and will guide you through the release process. 

* Create a new [release](https://help.github.com/en/articles/creating-releases) on Github using [tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging) with [semantic versioning](https://semver.org).
* Pushing a new tag will trigger a new build on the CI services which provide the wheels for different platforms and automatically upload them to PyPI. 

## Website
Instructions for updating the website:
* Create symbolic links using `ln -s <file> <new_file>` to link the original tutorial notebooks in the example folder to the example folder in `sktime/documentation/source/examples/` or use the bash helper script `symlink_examples` in `sktime/documentation`.
* Update the `examples.rst` adding any new tutorial notebooks.
* If needed, make changes to the website configuration in `conf.py`.
* If needed, update the `index.rst` file to change the home page of the website and to add new pages. For example, add new pages by adding new `.rst` files to the `sktime/documentation/source/` folder.
* Finally, check website locally before pushing: first run `make html` in `sktime/documentation/` directory to create and update html files, then open `sktime/documentation/build_doc_site/index.html` in browser to check website.  
* When deploying the website on a custom domain, make sure to add the corresponding option to travis (see `.travis.yml`).