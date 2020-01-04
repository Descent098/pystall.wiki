# Welcome to the pystall wiki!

Pystall is a utility to help download & install resources to help you setup your OS. Unlike regular configuration and monitoring utilities pystall is designed to be run-and-done without leaving any daemons or obscure monitoring services running on your machine.

## Goals
1. Make setting up fresh OS installs easier.
2. Create an extensible framework that can be expanded upon to meet custom dependency installation management.
3. Simple to use, with minimal boilerplate.
4. Automation of tedious configuration and downloading.

## Quick start

### Installation

clone this source repo using either the github button or ```git clone https://github.com/Descent098/pystall```.

Then in the root directory (the one with setup.py) run ```pip install .``` or ```sudo pip3 install .```. This will install the package and it's dependencies.

### Basic Usage

```python
from pystall.core import EXEAssets, Resource

python_installer = Resource("python-install", "https://www.python.org/ftp/python/3.8.1/python-3.8.1.exe", None)

rustup = Resource("rustup", "https://win.rustup.rs/", None)

languages = EXEAssets("Languages", python_installer, rustup)
 
python_install.get() # Download and run the .exe's
```


### Assumptions & Dependencies

**Assumptions**

- Python 3+ is installed
- Pip for python 3 is installed

**Dependencies (Standard lib & Third-Party)**

- requests
- subprocess
- os
- sys
- docopt
- tqdm
- colored


## Binary installers
Note that there are plans to be able to create binary installers that don't require python 3 by implementing a compile system using [pyinstaller](https://pypi.org/project/PyInstaller/) but this functionality is not natively available (though hack-able into a script).