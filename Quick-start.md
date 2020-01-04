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
