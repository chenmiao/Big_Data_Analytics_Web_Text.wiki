Notes on installing this package

I installed PyMix package today for doing Bayesian analysis on Ubuntu 12.04. I encountered couple of errors when installing it in the way suggested in the README file. Basically, two paths need to be updated in setup.py, and also need to install GSL development library on Ubuntu, in addition to the GSL library package.

### 1. Download the PyMix package
The Pymix package can be downloaded here http://www.pymix.org/pymix/index.php?n=PyMix.Download

### 2. Installation instruction
https://github.com/ajmendez/PyMix
But you may encounter errors if you use "python build setup.py" way to install, so please see below for solution.

### 3. Change path in setup.py
In the downloaded folder for the package ("pymix-0.8a"), change 2 paths in the setup.py file based on this webpage
http://comments.gmane.org/gmane.comp.python.pymix/32

First change is: 
from distutils.core import setup, Extension,DistutilsExecError

to:
from distutils.core import setup, Extension
from distutils.errors import DistutilsExecError

Second change is:

updated the guess_include_dirs() function to use Numpy's built-in 
method for listing include paths by using this syntax for assigning value to the "numpypath" variable:

try:
        import numpy
        numpypath = os.path.join(numpy.get_include(), "numpy")
    except ImportError:
        raise ImportError("Unable to import Numpy, which is required by 
PyMix")

### 4. On Ubuntu, need to install GSL library, and also install GSL development
sudo apt-get install libgsl0-dev
sudo apt-get install libgsl0ldbl

And then I successfully installed the package by running these commands in terminal!

python setup.py build
python setup.py install 

