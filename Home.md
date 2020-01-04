# Welcome to the pystall wiki!

Pystall is a utility to help download & install resources to help you setup your OS. Unlike regular configuration and monitoring utilities pystall is designed to be run-and-done without leaving any daemons or obscure monitoring services running on your machine.

## Goals
1. Make setting up fresh OS installs easier.
2. Create an extensible framework that can be expanded upon to meet custom dependency installation management.
3. Simple to use, with minimal boilerplate.
4. Automation of tedious configuration and downloading.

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