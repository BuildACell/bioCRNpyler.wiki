At the moment, this package cannot be installed through a package manager's repository (PyPI or Conda).  Until then, we suggest the following workflow


### installing BioCRNPyler for the first time
```
mkdir biocrnpyler
git clone https://github.com/BuildACell/BioCRNPyler.git biocrnpyler
cd biocrnpyler
pip install --user .
``` 
### getting an update 
Given the early stage of the package, we recommend removing BioCRNPyler before installing a new version. (pip update, might not work as the version number might not change between updates)

```
pip uninstall biocrnpyler
git pull 
pip install --user .
```
If you are planning to edit the core code of the package, please install with a ```-e``` option
```
pip install --user -e.
```

### virtual environment
As the best practice, we recommend working inside a virtual environment, like [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands), [virtualenv](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/), or [pipenv](https://realpython.com/pipenv-guide/#pipenv-introduction).
A good explanation for virtual environments in python can be found [here](https://www.youtube.com/watch?v=N5vscPTWKOk).


### installing the dev branch
The dev branch on GitHub contains the latest developments, and you may install it at your own risk!
```
pip install git+git://github.com/BuildACell/BioCRNPyler.git@dev
```
It is strongly recommended to install experimental code, such as the dev branch, inside a virtual environment! (see above)




