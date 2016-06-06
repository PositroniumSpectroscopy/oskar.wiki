A tool for conducting experimental series.

## History
The openseq version of sequencer.vi was written to parse configuration files for an FPGA and analogue output device, which together were used to control a series of electrodes for a positron trap [1]. The program acted as a bridge between the simple text files and device drivers, providing a way to automatically run series of experiments where timings and voltages could be systematically varied. Later, a simple system for control of ancillary devices (e.g. a waveform generator) was integrated into the sequencer using VARS. This VARS system was designed to flexibly accommodate any number of additional devices without requiring modication to the sequencer.vi code, and extended its power to control of devices across a network. The sequencer.vi is most powerful when used in combination with modder.vi. The latter was written to automatically generate thousands of sequences for investigating very large parameter spaces.

As well as conducting control of hardware, the sequencer is used as a hub for a data acquisition
framework based on the HDF5 format. By generating unique run IDs (RID) and hdf5 files for every
series of experiments it executes, the sequencer can coordinate programs written for data acquisition
(e.g. from cameras/ oscilloscopes) to organise the recording of data into a structure suitable for
batch analysis.

This version of sequencer.vi has been rewritten for generically conducting experiments/ data acquisition with control over many variables. No hardware drivers are included, however, the VARs and data acquisition system can be rapidly adapted to control/ coordinate fairly complex experiments.

1. Clarke et al. (2006), Rev. Sci. Instrum. 77, 063302

## Overview
The basic premise of sequencer.vi is to read experimental scripts, i.e., sequence files (see below), which
describe how parameters should be changed during a measurement series. The program then ensures
that the requested conditions (VARS) are met at the right time, and that any data acquisition software
is informed of how to save data so that it can be mapped back to these conditions. sequencer.vi is
effectively the conductor of an experimental measurement and does not perform the actual hardware
communication (which is delegated to individual VAR vi's). This modular approach makes extending
control to new instruments relatively painless.

## Sequence files
The sequence file (*.osq) provides a means to script a simple experiment. Every line contains a single
configuration of the experimental variables that one wishes to set, and recorded data is mapped to these
using a sequence ID (SQUID) that iterates as each configuration is executed in turn.

The osq files are stored as xml and each line is an element of an array called SEQs. Each of these
elements are clusters that, in the simplest case (see section B for possible extensions), contain only a
string called Comment and an array called VAR Array. The former does nothing but provide a way to
add a comment to each line; the latter is a two column string array: the first column contains every
VAR name relevant to a given experiment and the second each corresponding value. This cluster is
called a sequence line, each of which correspond to one measurement configuration of variables. A
series of lines make up the sequence (i.e., a collection of measurement conditions), the execution of
which constitutes an experimental RUN. 

As a simple example, use Editor.vi to open and view the file ./Examples/example seqs.osq. This sequence contains just two lines, each with a single VAR called PAUSE, with a value set to 1000 then 2000.



## Running sequences
A sequence file is loaded into sequencer.vi by entering its file path into SEQ File (*.osq) on the
Run/Sequencer tab. Loading a file will automatically count the number of lines and will indicate the
names and values of VARs in the series; this list is updated by pressing Refresh. The parameter Acquire
should be set to the amount of time that data will be recorded for per line before proceeding to the next.
Loops sets the number of times that the sequencer should loop over the whole series.

When Run is pressed a time-stamp is used to create a RID (%Y%m%d %H%M%S) that uniquely indentifies the measurement series. The sequencer then reads the XML and proceeds by demanding that the desired experimental conditions of the first line (SQUID = 1) are met, after-which it waits for the acquisition period to complete (Elapsed > Acquire), then
continues to the following line (SQUID = 2), and so forth until all lines have been run for all requested
loops.

If shuffle is selected when run is pressed then the lines are randomly reordered at the start of every loop, and successive loops will be ordered differently.  

If Run is pressed when SEQ File is empty, the sequencer will not attempt to set any VARs but will otherwise continue as normal (this can be used if you just want to save data without setting anything, e.g., to monitor stability or to quickly record a few images).

The `History` tab contains a list of all sequence file names and the times which they were run. You
can cycle SEQ File (*.osq) over previously ran files by hovering over it and scrolling your mouse wheel
(press Refresh to reload the sequence).

## Saving
The folder `./[YYYY]/[MM]/[DD]/[RID]/`, wherein a copy of the osq and the `[RID] raw.h5` file relating
to a given run are recorded, is built during initialisation by date_path_h5.vi, using the RID and base(s)
specified in the `Save Base` array (Settings tab of sequencer.vi). Specifying more than one base can be
used to duplicate data recording. This HDF5 file (or files) is that which data acquisition programs are
directed to for recording data; the path is distributed by sequencer.vi using the global variable H5.
When a run is started it will raise a dialogue that allows the user to record information regarding the
Author and Description. This information is written to attributes of the data file. Details written
here often prove very useful during subsequent analysis.