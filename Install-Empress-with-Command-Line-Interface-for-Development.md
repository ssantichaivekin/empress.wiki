## Install python
Empress uses python 3.7. If you don't have python 3.7 installed, follow the installation instructions below.

### For macOS
1. Go to [python.org website by clicking this link](https://www.python.org/downloads/release/python-379/) and scroll down to Files section.
2. Download the macOS 64-bit installer.
3. Use the installer to install python.

### For Windows
1. Go to [python.org website by clicking this link](https://www.python.org/downloads/release/python-378/) and scroll down to Files section.
2. Download the Windows x86-64 executable installer.
3. Use the installer to install python.

### For Linux
1. Install python 3.7 and tk
```bash
sudo apt-get install python3.7-dev tk-dev python3.7-tk
```

## Install goes (macOS and Linux only)
### For macOS
```bash
brew install geos
```

### For Linux
```bash
sudo apt-get install libgeos-dev
```

## Install pipenv package manager
Empress uses [pipenv](https://pipenv-fork.readthedocs.io/en/latest/) as its package manager to install dependencies. You can install pipenv using the terminal and typing in the command:
```bash
pip3 install pipenv  # use python3 pip to install pipenv
```

## Download empress repository
If you have `git` installed, you can download empress by typing in the terminal
```bash
cd folder-you-want-to-install  # go to the folder you want to download empress to
git clone https://github.com/ssantichaivekin/empress.git
```

## Use pipenv to install dependencies
Go to terminal, run:
```bash
cd empress  # go to the empress folder you downloaded from last step
pipenv install --dev # create a virtual environment and install dependencies for development
pipenv shell  # enter the virtual environment with dependencies installed
```
Every time you restart the terminal, make sure you run `pipenv shell` before running empress script.

If you make a mistake during your installation and you want to reinstall your environment, run
```bash
pipenv --rm
```
at the root directory of empress project before starting over.

If you have trouble installing the dependency removing `Pipfile.lock` at the root of the project might resolve the issue.

## Run empress GUI
```bash
python empress_gui.py
```
