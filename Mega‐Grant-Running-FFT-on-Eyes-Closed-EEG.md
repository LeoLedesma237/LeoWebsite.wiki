# Overview



## Part 1: Load in `EEG Raw File Names3 (ready for FFT).xlsx`

- To view script that created this excel file: [Mega-Grant EEG Preprocessing Outcome Excel](https://github.com/LeoLedesma237/LeoWebsite/wiki/Mega%E2%80%90Grant-EEG-Preprocessing-Outcome-Excel)

```
% Set the working directory
cd('Y:\STUDY 1\All EEG Files Organized\Preprocessed_RAW')

% Specify the filename
filename = 'EEG Raw File Names3 (ready for FFT).xlsx';

% Read the data from the Excel file (Eyes-Closed)
data = readtable(filename, 'Sheet', 1);
```

## Part 2: Set the input and save pathways

```
% 1. Set the folder path to record the names of all the files that are done
input_filepath = 'Y:\STUDY 1\All EEG Files Organized\Preprocessed_RAW\RAW_eyes_open_and_eyes_closed_after_component_rejection\';

% 2. Pick pathway where you want to save the FFT data
save_pathway_csv = 'Y:\STUDY 1\All EEG Files Organized\Preprocessed_RAW\CSV_eyes open and eyes closed FFT\';
```

## Part 3: Remove file names that have already have FFT data

```
% % % % % % Part 1: Reading in all the files in specified folder % % % % %
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
fileNames = data.FileName;

% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed= dir(save_pathway_csv);

% Extract .set files
Already_Processed = {Already_Processed(contains({Already_Processed.name}, ".set")).name};

% Remove files that have already been preprocessed
eegFiles = fileNames(~ismember(fileNames,Already_Processed));
```

