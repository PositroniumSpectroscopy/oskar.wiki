Welcome to the oskar wiki!

This wiki contains guides for installing and using oskar to run experiments with LabVIEW and to record data using HDF5.

### Installation

oskar requires LabVIEW 2013 (or higher) Full Development Edition (written using 32-bit version
 on Windows 7 64-bit).  The DAQ example `fake\_camera.vi' requires the NI Vision Development Module.

- Install [HDF5](https://www.hdfgroup.org/HDF5/release/obtain5.html). Select 32-bit/ 64-bit version to match LabVIEW install. Reboot.
- Download the latest version of the [h5labview library](http://h5labview.sourceforge.net/) and install it using the using [JKI VI package manager](http://vipm.jki.net/). 
- Download and unzip [oskar](https://github.com/PositroniumSpectroscopy/oskar). Open **oskar.lvproj**.

Recommended:

 - NI VISA (hardware drivers)
 - [HDFView](https://www.hdfgroup.org/products/java/hdfview/) (for opening and exploring HDF5 files).

There are many freely available libraries for importing hdf5 data for analysis, e.g., [h5py](http://www.h5py.org/) for python.

### Docs

* [Introduction](https://github.com/PositroniumSpectroscopy/oskar/wiki/Introduction)
* [Sequencer.vi](https://github.com/PositroniumSpectroscopy/oskar/wiki/Sequencer.vi)
  * [Overview](https://github.com/PositroniumSpectroscopy/oskar/wiki/Sequencer.vi#overview)
  * [Sequence files](https://github.com/PositroniumSpectroscopy/oskar/wiki/Sequencer.vi#sequence-files)
  * [Running sequences](https://github.com/PositroniumSpectroscopy/oskar/wiki/Sequencer.vi#running-sequences)
  * [Saving data](https://github.com/PositroniumSpectroscopy/oskar/wiki/Sequencer.vi#saving-data)
* [VARS](https://github.com/PositroniumSpectroscopy/oskar/wiki/VARS)
  * [The principle](https://github.com/PositroniumSpectroscopy/oskar/wiki/VARS#the-principle)
  * [The reality](https://github.com/PositroniumSpectroscopy/oskar/wiki/VARS#the-reality)
  * [Options](https://github.com/PositroniumSpectroscopy/oskar/wiki/VARS#options)
* [Writing sequence files](https://github.com/PositroniumSpectroscopy/oskar/wiki/Writing-sequences)
  * [Editor](https://github.com/PositroniumSpectroscopy/oskar/wiki/Writing-sequences#editorvi)
  * [Modder](https://github.com/PositroniumSpectroscopy/oskar/wiki/Writing-sequences#moddervi)
  * [Inject, Append and Combine](https://github.com/PositroniumSpectroscopy/oskar/wiki/Writing-sequences#injectvi-appendvi-and-combinevi)
  * [Filter](https://github.com/PositroniumSpectroscopy/oskar/wiki/Writing-sequences#filtervi)
  * [Review](https://github.com/PositroniumSpectroscopy/oskar/wiki/Writing-sequences#reviewvi)
* [Data acquisition](https://github.com/PositroniumSpectroscopy/oskar/wiki/Data-Acquisition)
  * [Attributes](https://github.com/PositroniumSpectroscopy/oskar/wiki/Data-Acquisition#attributes)
  * [Datasets](https://github.com/PositroniumSpectroscopy/oskar/wiki/Data-Acquisition#datasets)
  * [Viewing Data](https://github.com/PositroniumSpectroscopy/oskar/wiki/Data-Acquisition#viewing-data)