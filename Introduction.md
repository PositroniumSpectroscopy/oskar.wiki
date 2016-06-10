Introduction, acknowledgements, and excuses.

***

oskar [1] is a collection of tools written using LabVIEW 2013 [2]. The project is designed to assist in coordinating hardware control and to provide a framework for acquired data using [HDF5](https://www.hdfgroup.org/why_hdf/) [3].  

![oskar](https://github.com/PositroniumSpectroscopy/oskar/blob/master/Docs/images/oskar.png)

Essentially, oskar is a tool for running experiments, with a focus on:
*  extensibility (it should be reasonably easy to add new control/ DAQ hardware)
*  structuring acquired data
*  explicitly pairing data with metadata (attributes)

The code was written by Adam Deller at University College London for experiments in laser spectroscopy of positronium. Some features are conceptually based on a program he developed at Swansea University (openseq), which was inspired by a similar system invented by Aled Isaac.  Many of the features were developed with feedback and help from Tim Mortensen. Much of the testing of oskar was done by Ben Cooper and Alberto Munoz Alonso.    HDF5 support is provided by the [h5labview](http://h5labview.sourceforge.net/) library developed by Martijn Jasperse.

To make use of oskar some experience writing in G (LabVIEW code) is essential. The project is useless without control hardware and data acquisition devices, however, no drivers have been included. You will need to interface any drivers  with oskar yourself, however, this is a fairly simple process and examples are included.  Once you have successfully  built the controls you need, sequencer.vi solves the problem of covering large parameter spaces systematically and flexibly.  There is very little going on under the hood (see [this page](https://github.com/PositroniumSpectroscopy/oskar/wiki/Sequencer.vi) for an overview, or appendix~\ref{sex:pseudo} for a simplistic pseudo-code version),  nonetheless, you will need a decent grasp of LabVIEW to be able to inspect the code and modify it to suit your needs.

Also, please bear-in-mind that I am not a professional LabVIEW developer and none of the VIs are necessarily examples of good coding practice. Though I've found oskar is generally very stable and easy to use (once you know the basics), be sure to test everything thoroughly for yourself and be vigilant for unexpected behaviour!

1. Tenuous acronym: Orchestrate Sequences. Keep Attribute Record
2. LabVIEW is a registered trademark of [National Instruments](http://www.ni.com/)
3. HDF (Hierarchical Data Format) is a trademark of the [HDF group](http://www.hdfgroup.org/)