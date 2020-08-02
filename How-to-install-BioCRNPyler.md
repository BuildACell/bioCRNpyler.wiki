

### Installing BioCRNPyler with pip
BioCRNPyler is available through the Python Package Index (PyPI).
```
pip install biocrnpyler
```
BioCRNPyler only requires [python-libsbml](https://pypi.org/project/python-libsbml/) to be functional. For plotting simulation results, further packages are required such as numpy, matplotlib, bokeh, fa2, and networkx (see [setup.py](https://github.com/BuildACell/BioCRNPyler/blob/master/setup.py#L28)). 

All dependencies (mostly visualization packages) are installed by the pip installer automatically if you run 

```pip install biocrnpyler[all]```
 
Attention! **zsh** users need to pay attention to brackets: [see here](https://stackoverflow.com/questions/30539798/zsh-no-matches-found-requestssecurity)

### Virtual environment
As a best practice, we recommend working inside a virtual environment, such as a [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands), [virtualenv](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/), or [pipenv](https://realpython.com/pipenv-guide/#pipenv-introduction) virtual environment.
A good explanation for virtual environments in python can be found [here](https://www.youtube.com/watch?v=N5vscPTWKOk).


### Installing BioCRNPyler from source
```
mkdir biocrnpyler
git clone https://github.com/BuildACell/BioCRNPyler.git biocrnpyler
cd biocrnpyler
pip install --user .
``` 
To install all dependencies: 
```
pip install --user .[all]
```
#### getting an update 
When you install from the source, we recommend removing BioCRNPyler before installing a new version. (pip update, might not work as the version number might not change between commits to a GitHub repo)

```
pip uninstall biocrnpyler
git pull 
pip install --user .
```
If you are planning to edit the core code of the package, please install with a ```-e``` option
```
pip install --user -e .
```

### Installing the dev branch on GitHub
The dev branch on GitHub contains the latest developments, and you may install it at your own risk!
```
pip install git+git://github.com/BuildACell/BioCRNPyler.git@dev
```
It is strongly recommended to install experimental code, such as the dev branch, inside a virtual environment! 




