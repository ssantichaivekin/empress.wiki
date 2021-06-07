# Install eMPRess for development

## Install python
Empress uses python 3.7. If you don't have python 3.7 installed, follow the installation instructions below.

### For macOS
1. Install [Homebrew package manager](https://brew.sh/).
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Install python 3.7 using homebrew.
```bash
brew install python@3.7
```
Note: This distribution of python has some problems with dark mode. If you are developing the GUI, use light mode.

### For Windows
1. Go to [python.org website](https://www.python.org/downloads/release/python-378/) and scroll down to Files section.
2. Download the Windows x86-64 executable installer.
3. Use the installer to install python.

### For Linux
1. Install python 3.7 and tk
```bash
sudo apt-get install python3.7-dev tk-dev python3.7-tk
```

## Install tk (Linux only)
Empress uses tk to create the GUI. MacOS and python.org python's distribution ships with tk, so macOS and Windows user do not have to follow this step.
Install tk
```bash
sudo apt-get install tk-dev python3.7-tk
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
pipenv lock --keep-outdated # look for required dependencies
pipenv install --dev # create a virtual environment and install dependencies for development
pipenv shell  # enter the virtual environment with dependencies installed
```
Every time you restart the terminal, make sure you run `pipenv shell` before running empress script.