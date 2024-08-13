# Overview

The original BrainVision Recordings for resting-state EEG contained both eyes-open and eyes-closed recordings. These data need to be separated from each other. The goal of this script is to do just that.

## Number of markers

Using the `pop_squeezevents(EEG)` function from ERPLAB, we see that there are three stimulus markers. From visual inspection it seems that  'S 1' represents when the eyes-closed condition begins. 'S 2' is when the participant is instructed to open their eyes (beginning the eyes open condition) and 'S 3' is when this condition is over. 


<img width="330" alt="Screenshot 2024-08-13 at 12 50 13 AM" src="https://github.com/user-attachments/assets/f96161d6-cfa6-4155-855a-e0bef915ac5c">

## Visual Inspection of the Markers

Below is the visualization of a resting-state EEG recording. Notice that during the 'S 1' marker there is an increase in power in occipital electrodes, which likely represent [posterior dominant alpha rhythms](https://www.ncbi.nlm.nih.gov/books/NBK390343/figure/f07/#:~:text=The%20normal%20background%20EEG%20during,eye%20opening%20and%20mental%20alerting.). Additionally, this power in these regions decreases when 'S 2' begins. Both are evidence for 'S 1' representing eyes-closed and 'S 2' representing eyes-open.


Eyes Closed             |  Eyes Opened         | 
:-------------------------:|:-------------------------:|
<img width="500" alt="Eyes Closed" src="https://github.com/user-attachments/assets/458dd887-797a-46c8-916b-e9a8d3f13907"> | <img width="500" alt="Eyes Opened" src="https://github.com/user-attachments/assets/5fb9783e-cc18-4051-9b05-32b236b9eed9">

## Problematic files

There are a good number of files that do not have these markers in the data. Thus making the data difficult to separate into either condition.

<img width="330" alt="Screenshot 2024-08-13 at 1 08 14 AM" src="https://github.com/user-attachments/assets/7c6c831b-b085-4302-8339-10e827ce37f9">
