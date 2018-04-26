If you do not have Python already installed, please do so. We recommend installing [Anaconda](https://www.anaconda.com/download/) Python version 3.x .

Within the data directory, there is one python code (FIREreader.py) and a few example iPython notebooks.  The notebooks use the python file to convert FIRE .hdf5 data into the format needed for Firefly.

## FIREreader.py 

This contains the FIREreader class that does all the heavy lifting.  There are many options that you can set.  Perhaps the best way to view all of the available options is to print the docstring : 

```
$ python
>>> from FIREreader import FIREreader
>>> print(FIREreader.__doc__)

```

In practice, you probably don't want to edit this python code directly.  Instead you can import this into an iPython notebook (or a stand-alone Python code), and set the options in the notebook.

In general, the FIREreader class will to the following:

* Read in the hdf5 files within the FIREreader.directory and FIREreader.snapnum location into a python dictionary.
* Save the keys from the dictionary that you define within the "returnKeys" parameter.
* Set options that will be used to display the data (e.g., the default particle sizes, colors, names, which data to include as Filters, etc.)
* Create the a new directory within your data directory, and place a number of .json files (e.g., FIREdataGas*.json) containing chunks of the full data set
* Create a .json file (e.g., FIREdataOptions.json) that stores the options you defined to customize the Firefly interface, and defaults.
* Create a .json file (filenames.json) that points Firefly to the rest of the data files. 


## Using FIREreader.py

We provide a number of example iPython notebooks in the data directory that show how to use the FIREreader.py code to convert your data.  The [simplest example](https://github.com/ageller/Firefly/blob/master/data/convertFIREdata_simple.ipynb) uses the default values, while only defining the directory, particle names, and decimation.  Note: you will likely have to decimate the data before sending it to Firefly (or else the browser may perform very sluggishly or simply not be able to load in all the data). 

We also provide an [example with customization](https://github.com/ageller/Firefly/blob/master/data/convertFIREdata_custom.ipynb).  Many of the customizable features are defined separately for each particle in dictionaries, with keys defined by FIREreader.returnParts.  Also note that with FIREreader, you can create different preset files to define different configurations you want to load into Firefly (without recreating the entire data set).  This is demonstrated at the bottom of the example with customization linked above. 