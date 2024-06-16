# Overview

To do event-related potential (ERPs) analyses, we need to know when in time a stimulus was presented in the EEG data. In typical EEG research, trigger codes can be written into the software displaying the tasks that save the EEG files with this marker information. For ONR, however, we are creating and saving .xdf files that contain marker and EEG data saved separately. 

The goal of this script is to use some MATLAB code to extract the markers from the EEG Pilot data.  

## Part 1: Open 'Pilot IDs need Mobi'

- This is a list of GnG and Nback files from the Pilot IDs that need Mobi. This means these are .xdf files which we do not have extracted marker information from. 

![Files that need to go through MoBi](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/20a6f7de-fb79-4ccc-9012-6de995f88889)



## Part 2: Open 'Extracting Markers from XDF Files.m'


