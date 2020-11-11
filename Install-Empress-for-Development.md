# Install empress for development

## Install python
Empress uses python version 3.7 and has not been set up to run on higher versions. You can check whether you have `python3.7` installed on your computer by typing the following command in the terminal:
```bash
python3.7 --version
```
If the command gives you a python version (say, `3.7.8`) it means you have `python3.7` installed. If it says `command not found`, please follow the steps below to install `python3.7`.

If you don't have `python3.7` installed in your computer, you can download the installer from [python.org website](https://www.python.org/downloads/release/python-378/). For macOS, choose the macOS 64-bit installer. For Windows, choose the Windows x86-64 executable installer.  There is currently no python 3.7 installer for linux on python.org. Alternatively, you can download python3.7 from [Anaconda website](https://www.anaconda.com/products/individual#Downloads) or from your favorite package manager tool such as `apt-get`.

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

If you don't have `git` installed, you can [click on this link to download the zip file](https://github.com/ssantichaivekin/empress/archive/master.zip). Name the zip file `empress` instead of `empress-master` and unzip it into the location of your choice.

## Use pipenv to install dependencies
Go to terminal, run:
```bash
cd empress  # go to the empress folder you downloaded from last step
pipenv install  # create a virtual environment and install dependencies
pipenv shell  # enter the virtual environment with dependencies installed
```
Every time you restart the terminal, make sure you run `pipenv shell` before running empress script.