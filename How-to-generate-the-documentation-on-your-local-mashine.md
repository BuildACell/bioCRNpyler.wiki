# Installation (OS independent):
- go to the docs folder
- pip install -r requirements.txt

# Generating documentation

## On Linux:
- step into the project folder (where you see docs, Tests, bioncrnpyler, etc)
- make docs


## On Windows:
### option A: 
- install GNUmake
- step into the project folder (where you see docs, Tests, bioncrnpyler, etc)
- make docs
### option B:
- step into the project folder (where you see docs, Tests, bioncrnpyler, etc)
- cd docs
- sphinx-apidoc -o source/ ../biocrnpyler 
- python generate_nblinks.py
- make.bat clean
- make.bat html


## Viewing the documentation
The documentation can be accessed via your favorite browsers 
open: `docs/build/index.html`