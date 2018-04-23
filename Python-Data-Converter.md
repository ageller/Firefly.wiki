If you do not have Python already installed, please do so. We recommend installing [Anaconda](https://www.anaconda.com/download/) Python version 3.x .

Within the data directory, there is one python code (FIREreader.py) and a few example iPython notebooks.  The notebooks use the python file to convert FIRE .hdf5 data into the format needed for Firefly

## FIREreader.py 

This contains the FIREreader class that does all the heavy lifting.  There are many options that you can set.  Perhaps the best way to view all of the available options is to print the docstring : 

```
$ python
>>> from FIREreader import FIREreader
>>> print(FIREreader.__doc__)

```

In practice, you probably don't want to edit this python code directly.  Instead you can import this into an iPython notebook (or another stand-alone Python code), and set the options in the notebook.
