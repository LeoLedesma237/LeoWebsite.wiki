sdfsd




### Part 1: Setting working and saving directories

- Indicate the pathway where the clean rsEEG files are located
- Indicate the pathway that you want to save the output of FFT on these files

```
% Load in EEGLAB
cd('C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0')
eeglab

% 1. Set the folder path to record the names of all the files that are done
% with preprocessing
folder = 'Z:\Leo\KBB_EEG_Pilot\Cleaned rsEEG data\';
files = dir(folder);

% 2. Pick pathway where you want to save the FFT data
save_pathway = 'Z:\Leo\KBB_EEG_Pilot\FFT rsEEG data\';
```