A tool for conducting experimental series.

## History
The openseq version of sequencer.vi was written to parse configuration files for an FPGA and analogue output device, which together were used to control a series of electrodes for a positron trap [1]. The program acted as a bridge between the simple text files and device drivers, providing a way to automatically run series of experiments where timings and voltages could be systematically varied. A simple system for control of ancillary devices (such as a waveform generator) was integrated into the sequencer using VARS. The VARS system was designed to flexibly accommodate any number of additional devices without requiring modification to the sequencer.vi code. The program modder.vi was written to automatically generate thousands of sequence files for investigating very large parameter spaces.

As well as conducting control of hardware, the sequencer is used as a hub for a data acquisition framework based on the HDF5 format. Unique run IDs (RID) and sequence IDs (SQUID) are used to coordinate programs written for data acquisition
(e.g. from cameras/ oscilloscopes), to organise the recording of data into a structure suitable for batch analysis.

This version of sequencer.vi has been rewritten for generically conducting experiments/ data acquisition with control over many variables. No hardware drivers are included, however, the VARs and data acquisition system can be rapidly adapted to control/ coordinate fairly complex experiments.

1. Clarke et al. (2006), Rev. Sci. Instrum. 77, 063302

## Overview
The basic premise of sequencer.vi is to read sequence files (see below), which describe how parameters should be changed during a measurement series. The program then ensures that the requested conditions (VARS) are met at the right time, and that any data acquisition software is informed of how to save data so that it can be mapped back to these conditions. The program is effectively the conductor of an experimental measurement and does not perform the actual hardware communication (which is delegated to VAR vi's). This modular approach makes extending control to new instruments relatively painless.

## Sequence files
The sequence file (*.osq) provides a means to script a simple experiment. Every line contains a single
configuration of the experimental variables that one wishes to set.

The osq files are stored as xml and contain an array called SEQs. Each of the 
elements of this array are called `lines`, and these are simply clusters with only two fields,
* `Comment` (string). Does nothing but provide a way to add a comment to each line.  The comment will be displayed by sequencer.vi as it is being run.  The comment can be modified during the actual experiment to add information to the attribute record (e.g., "ignore this point - laser was blocked"). 
* `VAR Array` (two column array of strings). The first column contains every VAR name relevant to a given experiment and the second column lists the corresponding values. 

As a simple example, use Editor.vi to open and view the file ./Examples/example seqs.osq. This sequence contains just two lines, each with a single VAR called PAUSE, with a value set to 1000 then 2000.

## Running sequences
The execution of a sequence constitutes an experimental run, identified by the RID. The execution of each sequence line is identified by its sequence ID (SQUID), which iterates during the course of a run.  Together the RID and SQUID are used to map data to VARs.

A sequence file is loaded into sequencer.vi by entering its file path into SEQ File (*.osq) on the
Run/Sequencer tab. Loading a file will automatically count the number of lines and will indicate the
names and values of VARs in the series; this list is updated by pressing Refresh. The parameter Acquire
sets the amount of time that data will be recorded for per line before proceeding to the next.
Loops sets the number of times that the sequencer should loop over the whole series.

When Run is pressed a time-stamp is used to create the RID (%Y%m%d_%H%M%S). The sequencer then reads the XML and proceeds by demanding that the desired experimental conditions of the first line (SQUID = 1) are met, after-which it waits for the acquisition period to complete (Elapsed > Acquire), then it continues to the following line (SQUID = 2), and so forth until all lines have been run for all requested loops.

If shuffle is selected when run is pressed then the lines are randomly reordered at the start of every loop, and successive loops will be ordered differently.  

If Run is pressed when SEQ File is empty, the sequencer will not attempt to set any VARs but will otherwise continue as normal (this can be used if you just want to save data without setting anything, e.g., to monitor stability or to quickly record a few images).

The `History` tab contains a list of all sequence file names and the times they were run. You can cycle SEQ File (*.osq) over previously ran files by hovering over it and scrolling your mouse wheel (press Refresh to reload the sequence).

![sequencer](https://github.com/PositroniumSpectroscopy/oskar/blob/master/Docs/images/sequencer.png)

## Saving

Data is saved to the directory listed in the in the `Save Base` array on the _Settings_ tab of sequencer.vi.  If more than one base is listed the data will be duplicated. For each run a HDF5 file `./[YYYY]/[MM]/[DD]/[RID]/[RID]_raw.h5` is created. This HDF5 file (or files) is that which data acquisition programs are directed to for recording data. The path is distributed by sequencer.vi using the global variable H5.

When a run is started it will raise a dialogue that allows the user to record information regarding the
Author and Description. This information is saved as attributes of the file.

For each line of the sequence a group will be created in the HDF5 file, identified by the SQUID.  The VAR values corresponding to the SQUID are saved as attributes of the group.  Data acquired during the SQUID acquisition period are saved inside of the group; datasets are thus intrinsically associated with their experimental settings.  Attributes can also be written to the individual datasets, e.g., to record camera settings.

To prevent read/ write conflicts data acquisition programs should acquire the semaphore `hdf5` before opening the H5 file.