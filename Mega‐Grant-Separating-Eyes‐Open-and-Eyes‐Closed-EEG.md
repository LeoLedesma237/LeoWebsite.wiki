# Overview

The original BrainVision Recordings for resting-state EEG contained both eyes-open and eyes-closed recordings. These data need to be separated from each other. The goal of this script is to do just that.

Code for **Part 1, Part2, and Part 3**: [Mega-Grant Initial Recording and Marker Problems](https://github.com/LeoLedesma237/LeoWebsite/wiki/Mega%E2%80%90Grant-Initial-Recording-and-Marker-Problems)


# Part 1: Initial Recording Problems

- How many files are missing one of the three files needed to be opened in EEGLAB?
- How many files need to be binded?

These files will not go through the automated preprocessing pipeline. To identify how many files have three types of recordings, we can use the following script to match filenames that contain .eeg, .vmrk, and .vhdr files. We then create a variable that indicates whether completion is present or not. We can then use the `case_when` function to identify any recordings that will need binding. The recordings that have all 3 files and do not need binding will move on to the next section. 

We can now use the `table` function to make sense of this data.

We have 629 rsEEG files that contain both eyes-open and eyes-closed conditions. This shows that we have **605 files** can be divided into eyes-closed and open conditions without issues. Four recording files will need to be merged respectively before they can be divided by conditions. Lastly, there are 20 recordings that are missing at least one file- thus they cannot be opened and their data is lost. 


| Status | n |
|----|-----|
|Needs merging | 4 |
|Missing at least 1 file | 20 |
|Contains all 3 files| 605 |
|All Recordings | 629 |

# Part 2: Marker Problems

This next step applies to the 605 recordings that have all 3 files. 

## Number of markers

Using the `pop_squeezevents(EEG)` function from ERPLAB, we see that there are three stimulus markers. From visual inspection it seems that  'S 1' represents when the eyes-closed condition begins. 'S 2' is when the participant is instructed to open their eyes (beginning the eyes open condition) and 'S 3' is when this condition is over. 


<img width="330" alt="Screenshot 2024-08-13 at 12 50 13 AM" src="https://github.com/user-attachments/assets/f96161d6-cfa6-4155-855a-e0bef915ac5c">

## Visual Inspection of the Markers

Below is the visualization of a resting-state EEG recording. Notice that during the 'S 1' marker there is an increase in power in occipital electrodes, which likely represent [posterior dominant alpha rhythms](https://www.ncbi.nlm.nih.gov/books/NBK390343/figure/f07/#:~:text=The%20normal%20background%20EEG%20during,eye%20opening%20and%20mental%20alerting.). Additionally, this power in these regions decreases when 'S 2' begins. Both are evidence for 'S 1' representing eyes-closed and 'S 2' representing eyes-open.


Eyes Closed             |  Eyes Opened         | 
:-------------------------:|:-------------------------:|
<img width="500" alt="Eyes Closed" src="https://github.com/user-attachments/assets/458dd887-797a-46c8-916b-e9a8d3f13907"> | <img width="500" alt="Eyes Opened" src="https://github.com/user-attachments/assets/5fb9783e-cc18-4051-9b05-32b236b9eed9">


## Problematic Files

There are a good number of files that do not have these markers in the data. Thus making the data difficult to separate into either condition. Below is an example of one file when using the `pop_squeezevents(EEG)` function. It is missing 'S 1', thus we do not know for certain when the eyes-closed condition begins. 

<img width="330" alt="Screenshot 2024-08-13 at 1 08 14 AM" src="https://github.com/user-attachments/assets/7c6c831b-b085-4302-8339-10e827ce37f9">

A more comprehensive view is available below. Here we see three 'RAW' files that contain more than the marker numbers we would expect. On closer inspection, files **82511_RAW**, **26187_RAW**, and **94766_RAW** have excessive markers that might indicate another task, thus these files will be archived. 

Frequency of Markers      |  82511_RAW       |  94766_RAW   |
:-------------------------:|:-------------------------:|:-------------------------:|
<img width="303" alt="Screenshot 2024-08-13 at 4 54 34 AM" src="https://github.com/user-attachments/assets/050148b4-1b6a-494d-a1d5-b6c1fb9f79b9"> | <img width="303" alt="Screenshot 2024-08-13 at 4 57 47 AM" src="https://github.com/user-attachments/assets/57710b82-e653-4457-9ec3-5dcfcbca2604"> | <img width="303" alt="Screenshot 2024-08-13 at 4 58 11 AM" src="https://github.com/user-attachments/assets/e4eaf0c8-78ed-4541-9c09-a8ca2aa66a76">

We also have recordings with the opposite problem. There are 50 recordings that contain less than 3 markers, which may mean they are problematic. In theory, we only care about those who are missing 'S 1' or 'S 2'. Thus, after removing the files with excessive markers from above, we can now transform the data into wide format to see which files are missing which markers. The file **47255_RAW** has two 'S 1' markers in the data giving us issues, they will be removed from the analyses below. 

We also have several files (n=47) that are missing at least one of the three stimulus markers.

<img width="329" alt="Screenshot 2024-08-13 at 8 49 15 AM" src="https://github.com/user-attachments/assets/4d4f37ff-67dd-4b18-952c-0c6acd716732">


# Part 3: Creating a Comprehensive Dataset

Only the files that meet the following criteria will be preprocessed through an automated process.

- Have all 3 files present (.eeg, .vhdr, .vmrk)
- Do not need to be binded to another recording
- Have all 3 required stimulus makers ('S 1', 'S 2', 'S 3')

However, we can also identify files that have at least 'S 2' but a different script will be required for them to divide them into open or closed conditions. We will do this by not relying on 'S 1' or 'S 3' to tell us when a condition begins or ends. Instead, we will use 3 minutes before and after!

| Final Status | n |
|----|-----|
|Needs merging | 4 |
|Missing at least 1 file | 20 |
|Missing 'S 2'|  26 |
|Can Interpolate Markers| 46|
|Contains Markers| 533 |
|All Recordings | 629 |

By using this option, we see that we can keep 46 EEG files that have 'S 2'. Thus the max rs-EEG files we could potentially have is 533 + 46 = 579.

# Part 4: Saving Eyes-Open and Eyes-Closed Recordings

We need to identify which files are problematic and which are ready for preprocessing. This can be done using R code on the .vmrk files. If an EEG file has 'S 1', 'S 2', and 'S 3', then they will be split into eyes-open and eyes-closed recordings that will be saved in a separate directory. However, if at least one of these markers are missing then they will be temporarily placed on hold until a further plan is developed. 





