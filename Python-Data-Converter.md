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

In general, the FIREreader class will do the following:

* Read in the hdf5 files within the FIREreader.directory and FIREreader.snapnum location into a python dictionary to be converted with .json format for Firefly.
* Create a directory within your data directory (FIREreader.dataDir : either user-defined, or generated automatically based on the snapshot number) that will contain all the necessary .json files.
* Save the keys from the dictionary that you define within the "returnKeys" parameter for use by Firefly.
* Set options that will be used to display the data (e.g., the default particle sizes, colors, names, which data to include as filters, etc.)
* Create the following .json files within the FIREreader.dataDir:
    * multiple data files (e.g., FIREdataGas*.json) containing chunks of the full data set, 
    * one options file (e.g., FIREdataOptions.json) that stores the options you defined to customize the Firefly interface, and defaults.
    * Create a .json file (filenames.json) that points Firefly to the rest of the data files. 
* Create a final .json file called startup.json within the data directory that points to the FIREreader.dataDir (used by Firefly at startup, though not technically required for Firefly to run).


## Using FIREreader.py

We provide a number of example iPython notebooks in the data directory that show how to use the FIREreader.py code to convert your data.  The [simplest example](https://github.com/ageller/Firefly/blob/master/data/convertFIREdata_simple.ipynb) uses the default values, while only defining the directory, particle names, and decimation.  Note: you will likely have to decimate the data before sending it to Firefly (or else the browser may perform very sluggishly or simply not be able to load in all the data). 

We also provide an [example with customization](https://github.com/ageller/Firefly/blob/master/data/convertFIREdata_custom.ipynb).  Many of the customizable features are defined separately for each particle in dictionaries, with keys defined by FIREreader.returnParts.  Also note that with FIREreader, you can create different preset files to define different configurations you want to load into Firefly (without recreating the entire data set).  This is demonstrated at the bottom of the example with customization linked above. 

An advanced tutorial for those familiar with the FIRE data is [available](https://github.com/ageller/Firefly/blob/master/data/openWithHaloFinder.ipynb) as well. This tutorial will show you how to add quantities derived from snapshot arrays to Firefly and filter by them.  In it, we open the AHF halo finder files to locate the main halo, compute the galactocentric radii of each particle, and add it as a filter-able quantity. We also compute the gas temperature (and add it as a filter-able quantity) and remove the center of mass velocity (of the star particles nearby the main halo) from the particles. 

Our most prolific power-user has also shared their [workflow](https://github.com/ageller/Firefly/blob/master/data/convertLinefinderData.ipynb) for visualizing "worldlines" of particles using the particle tracking code [linefinder](https://github.com/zhafen/linefinder). It shows how you can extend the basic functionality of Firefly to create your own unique visualizations. 

These examples can also be found in `.py` format [here](https://github.com/ageller/Firefly/tree/master/data/py_conversions).