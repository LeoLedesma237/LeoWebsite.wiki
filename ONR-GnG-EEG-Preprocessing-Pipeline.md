Last updated on February 28th, 2024.

# Directories

In order to efficiently automated several lines of code to multiple EEG data files (as in one by one), it is best to first set the directory where data will be pulled from and the directory where the transformed EEG file will be saved. Below I have the directories mentioned. Additionally, I also included some objects that can quickly change the parameters of the cleaning code as seen fit. 

I have written several scripts and each have a version of this code below. In the interest of writing a succinct report, the code below will be shown only once. 

```
% Load in EEGLAB
cd("C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0")
eeglab

% 1. Set the folder path to record the names of all the files there
folder = 'M:\EEG_XDFs_Copy_2\0_EEG_DATA_WITH_MARKERS'; % replace with the path to your folder

% 2. Set Line Noise Criterion
LineNoiseCriterion = 7;

% 3. Set down sampling rate (Higher the number the less length needed for
% godd ICA)
Sample_Rate = 500;

% 4. Set the folder path that you want the EEG data saved in
save_pathway = 'M:\EEG_XDFs_Copy_2\1_Preprocessed EEG data - needs ICA';

% 5. Set the folder path that you want the CSV reports to be saved
save_pathway_csv = 'M:\EEG_XDFs_Copy_2\CSVs_Interpolation number';

```
# Beginning where last finished

When writing scripts, it is important to note that each time a script incorporates a for loop, it will rerun the manipulations on each EEG file from scratch, even if that certain file was already transformed. This is very inefficient. Thus, this code of block has two functions. The first is to check if the currently loaded EEG file has already been transformed by checking to see if it is presented in the saved EEG file after transformation directory. The next step is to check for an EEG files that have unidentified problems that cause the code to break. These EEG files are added in manually. Each EEG transformation script includes a version of the code shown below.

```
% % % % % % Part 1: Reading in all the files in specified folder % % % % %
files = dir(folder);

% Create a for loop that keeps only real files present from the folder
AllFileNames = {};
for i = 1:length(files)
    if files(i).isdir == 0 % check if the file is not a directory
        AllFileNames{end+1} = files(i).name;
    end
end

%Use the startsWith function to find the location of where the .eeg files
eegIndx = endsWith(AllFileNames, '.set');

%Use the location of the .eeg files to extract them and save only them
eegFiles = AllFileNames(eegIndx);


% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed_Files = dir(save_pathway);

% Create a for loop that keeps only real files present from the folder
All_Processed_Files = {};
for i = 1:length(Already_Processed_Files)
    if Already_Processed_Files(i).isdir == 0 % check if the file is not a directory
        All_Processed_Files{end+1} = Already_Processed_Files(i).name;
    end
end


% Removes the already processed files from the vector that will be input into the for loop 
for i = 1:length(eegFiles)
    for j = 1:length(All_Processed_Files)
        if strcmp(eegFiles{i}, All_Processed_Files{j})
            eegFiles{i} = [];
            break
        end
    end
end


% Remove empty cells from the vector
eegFiles = eegFiles(~cellfun('isempty',eegFiles));

% Problematic EEG files
filesToRemove = {'example 1', 
                 'example 2'};


% Removes the remove files from the rsEEG files vector
for i = 1:length(eegFiles)
    for j = 1:length(filesToRemove)
        if strcmp(eegFiles{i}, filesToRemove{j})
            eegFiles{i} = [];
            break
        end
    end
end

% Remove empty cells from rsEEG files vector
eegFiles = eegFiles(~cellfun('isempty',eegFiles));
```
# EEG General Cleaning

The following for loop does the following tasks:

1) adds channels using the dpfit function
2) removes unnecessary channels such as AUX1-3
3) filters the EEG data from 1 - 30 Hz
4) changes the sampling rate to 500 Hz
5) re-references the data to TP9 and TP10
6) uses the pop_clean_rawdata() function to identify problematic channels
7) interpolates problematic channels using a spherical method
8) creates and saves information about the number of channels interpolated as a CSV
9) saves this cleaned EEG file

```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
% % % Part 2: Preprocessing all EEG files in the specified directoy % % %

for ii = 1:length(eegFiles)
    Current_eegFile = eegFiles{ii}; %MUST BE SQUIGGLY LINE FOR SEGMENTATION TO WORK!!!!
    Pathway = [folder '\'];
    
    fullpath = strcat(Pathway,Current_eegFile);
    
    %Import data - change the name of the ID
    EEG = pop_fileio(fullpath, 'dataformat','auto');
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 0,'setname','ID#_Imported','gui','off');
    
    %Add channels
    EEG=pop_chanedit(EEG, 'lookup','C:\\Users\\lledesma.TIMES\\Documents\\MATLAB\\eeglab2022.0\\plugins\\dipfit\\standard_BEM\\elec\\standard_1005.elc');
    [ALLEEG EEG] = eeg_store(ALLEEG, EEG, CURRENTSET);
    
    %Aux and Sample Counter removal
    EEG = pop_select( EEG, 'nochannel',{'AUX_1','AUX_2','AUX_3','SampleCounter'});
    
    %TRACKING: starting channel number and how long the EEG recording is
    StartingChannels = EEG.nbchan;
    
    %Filter the data 1 - 30 Hz
    EEG = pop_eegfiltnew(EEG, 'locutoff',1,'hicutoff',30);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 3,'setname','ID#_Filtered','gui','off');
    
    
    %Keep it at 500 Hz; the higher the sampling rate, the better the ICA
    EEG = pop_resample( EEG, Sample_Rate);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 6,'setname','ID#_resampled','gui','off');
    
    % Rereference to TP9 and TP10
    EEG = pop_reref( EEG, [10 21] );
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 3,'gui','off'); 
    
    %Checks for channels that need interpolation
    EEG1 = pop_clean_rawdata(EEG, 'FlatlineCriterion',5,'ChannelCriterion',0.8,'LineNoiseCriterion',LineNoiseCriterion,'Highpass','off','BurstCriterion','off','WindowCriterion','off','BurstRejection','off','Distance','Euclidian');
    
    
    % The following if and else statement is IDs that have/do not have channels
    % that need interpolation. If they need interpolation they go into the if
    % statement. If not then they are directed to the code in the else.
    
    if length(fieldnames(EEG1.etc)) > 1
        
        %Returns the names of the channels that need to be interpolated
        Bad_Channels = find(EEG1.etc.clean_channel_mask == 0);
    
        %TRACKING: Number of channels that were interpolated
        Num_Interpolation = length(Bad_Channels);
    
        % Inteporlate the channels based on the object that we saved
        EEG = pop_interp(EEG, Bad_Channels', 'spherical');
    
    
    else
    
        %TRACKING: Number of channels that were NOT interpolated
        Num_Interpolation = 0;
    
    end
    
    
    % Save the data so it can be ready to use for ICA testing
    % First create like a data frame on MATLAB which is lowkey a pain in the
    % ass. This will tell us useful information about the data file, especially
    % to get us the proper PCA number
    
    RowNum = ii;
    VariableName = ["SubjectID" "RowNum" "StartingChannelNum" "InterpolationNum"];
    VariableValuesNum = [RowNum StartingChannels Num_Interpolation];
    VariableValuesNum2 = num2cell(VariableValuesNum);
    VariableValues = horzcat(Current_eegFile, VariableValuesNum2);
    DataLog = vertcat(VariableName,VariableValues);
    
    % This sets the working directory where the CSV files will be saved
    cd(save_pathway_csv);
    
    % Set the name for the CSV file that will be saved
    DataLogName = strcat(Current_eegFile,'.csv');
    
    % Saving the CSV file
    writematrix(DataLog, DataLogName);
    
    % Saving the EEG data
    Save_FileName = Current_eegFile
    EEG = pop_saveset(EEG, 'filename',Save_FileName,'filepath',save_pathway);

end
```

# Running ICA

Now that our EEG data from above is pretty clean- we need to add our next cleaning procedure known as Independent Component Analysis. This is a complex procedure that takes the EEG signals and is able to use some fancy math to identify components that correspond to the electrical signals seen in the data. For example, it can identify all of the activity in the original signal that is coming strictly from eye or muscle movements, and other artifacts. Thus, ICA is primarily used for the identification of these components that are associated with noise and to remove them- then reconstructing the signal without them. The product is cleaner EEG data with no/fewer eye blinks or muscle artifacts present. 

This process takes a very long time. Additionally, we ran ICA using Runica and incorporated the correct PCA number for each subject. 

```
for ii = 1:length(eegFiles)
    Current_eegFile = eegFiles{ii} %MUST BE SQUIGGLY LINE FOR SEGMENTATION TO WORK!!!!
    Pathway = [folder '\'];
   
    % Load in EXISTING EEG files
    EEG = pop_loadset('filename',Current_eegFile,'filepath',Pathway);
    
    % Load in excel file of interest
    Excel_fileName = [Current_eegFile(1:end-3), 'set'];
    Load_Excel_file = [Excelfiles_folder '\' Excel_fileName '.csv'];
    
    Excel_variables = xlsread(Load_Excel_file);
    Starting_Channels = Excel_variables(2);
    Interpolation_Num = Excel_variables(3);
    
    PCA_number = Starting_Channels - Interpolation_Num - 2 % The minus two represents re-referencing to TP9 and TP10
    
    % Resample the data to 250 to make ICA faster
    EEG = pop_resample( EEG, 250);
    [ALLEEG, EEG, CURRENTSET] = eeg_store( ALLEEG, EEG, 0 );

    % Run ICA
    EEG = pop_runica(EEG, 'icatype', 'runica', 'extended',1,'pca',PCA_number,'interrupt','on');
    
    % Saving the EEG data with ICA ran
    Save_FileName = strrep(Current_eegFile, '.set', '');
    EEG = pop_saveset(EEG, 'filename',Save_FileName,'filepath',save_pathway);

end
```

