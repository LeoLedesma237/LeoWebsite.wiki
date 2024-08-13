# Overview

The original BrainVision Recordings for resting-state EEG contained both eyes-open and eyes-closed recordings. These data need to be separated from each other. The goal of this script is to do just that.

# Part 1: Recording problems

- How many files are missing one of the three files needed to be opened in EEGLAB?
- How many files need to be binded?

These files will not go through the automated preprocessing pipeline. To identify how many files have three types of recordings, we can use the following script to match filenames that contain .eeg, .vmrk, and .vhdr files. We then create a variable that indicates whether completion is present or not. We can then use the `case_when` function to identify any recordings that will need binding. The recordings that have all 3 files and do not need binding will move on to the next section. 

```
# Load in packates
library(tidyverse)

# Set working directory
setwd("Y:/STUDY 1/All EEG Files Organized/RAW")

# Load in all .eeg, .vmrk, .vhdr files 
all.eeg <- list.files(pattern = ".eeg")
all.vmrk <- list.files(pattern = ".vmrk")
all.vhdr <- list.files(pattern = ".vhdr")

# Tranforms each into a dataframe
all.eeg.df <- tibble(all.eeg) %>% mutate(file.name = gsub("\\..*", "", all.eeg ))
all.vmrk.df <- tibble(all.vmrk) %>% mutate(file.name = gsub("\\..*", "", all.vmrk ))
all.vhdr.df <- tibble(all.vhdr) %>% mutate(file.name = gsub("\\..*", "", all.vhdr ))
 
# Combine them all
all.files <- all.eeg.df %>%
  full_join(all.vmrk.df, by = "file.name") %>%
  full_join(all.vhdr.df, by = "file.name") %>%
  select(file.name, everything())

# Create a variable indicating all files are present
all.files <- mutate(all.files, complete.files = ifelse(rowSums(is.na(all.files)) > 0, "No", "Yes"))

# Need binding?
all.files <- all.files %>%
  mutate(need.binding = case_when(
    grepl(pattern = "W2", file.name) ~ "Yes",
    grepl(pattern = "_2", file.name) ~ "Yes",
    grepl(pattern = "\\(2)", file.name) ~ "Yes",
    TRUE ~ "No"
  ))
     
# Create a dataset of complete recordings that do not need binding
complete.no.binding <- all.files %>%
  filter(complete.files == "Yes" & need.binding == "No")
```

# Part 1: Marker Information

## Number of markers

Using the `pop_squeezevents(EEG)` function from ERPLAB, we see that there are three stimulus markers. From visual inspection it seems that  'S 1' represents when the eyes-closed condition begins. 'S 2' is when the participant is instructed to open their eyes (beginning the eyes open condition) and 'S 3' is when this condition is over. 


<img width="330" alt="Screenshot 2024-08-13 at 12 50 13 AM" src="https://github.com/user-attachments/assets/f96161d6-cfa6-4155-855a-e0bef915ac5c">

## Visual Inspection of the Markers

Below is the visualization of a resting-state EEG recording. Notice that during the 'S 1' marker there is an increase in power in occipital electrodes, which likely represent [posterior dominant alpha rhythms](https://www.ncbi.nlm.nih.gov/books/NBK390343/figure/f07/#:~:text=The%20normal%20background%20EEG%20during,eye%20opening%20and%20mental%20alerting.). Additionally, this power in these regions decreases when 'S 2' begins. Both are evidence for 'S 1' representing eyes-closed and 'S 2' representing eyes-open.


Eyes Closed             |  Eyes Opened         | 
:-------------------------:|:-------------------------:|
<img width="500" alt="Eyes Closed" src="https://github.com/user-attachments/assets/458dd887-797a-46c8-916b-e9a8d3f13907"> | <img width="500" alt="Eyes Opened" src="https://github.com/user-attachments/assets/5fb9783e-cc18-4051-9b05-32b236b9eed9">


# Part 2: Problematic Files

There are a good number of files that do not have these markers in the data. Thus making the data difficult to separate into either condition. Below is an example of one file when using the `pop_squeezevents(EEG)` function. It is missing 'S 1', thus we do not know for certain when the eyes-closed condition begins. 

<img width="330" alt="Screenshot 2024-08-13 at 1 08 14 AM" src="https://github.com/user-attachments/assets/7c6c831b-b085-4302-8339-10e827ce37f9">

A more comprehensive view is available below. Here we see three 'RAW' files that contain more than the marker numbers we would expect. On closer inspection, files **82511_RAW**, **26187_RAW**, and **94766_RAW** have excessive markers that might indicate another task, thus these files will be archived. 

Frequency of Markers      |  82511_RAW       |  94766_RAW   |
:-------------------------:|:-------------------------:|:-------------------------:|
<img width="303" alt="Screenshot 2024-08-13 at 4 54 34 AM" src="https://github.com/user-attachments/assets/050148b4-1b6a-494d-a1d5-b6c1fb9f79b9"> | <img width="303" alt="Screenshot 2024-08-13 at 4 57 47 AM" src="https://github.com/user-attachments/assets/57710b82-e653-4457-9ec3-5dcfcbca2604"> | <img width="303" alt="Screenshot 2024-08-13 at 4 58 11 AM" src="https://github.com/user-attachments/assets/e4eaf0c8-78ed-4541-9c09-a8ca2aa66a76">

We also have recordings with the opposite problem. There are 50 recordings that contain less than 3 markers, which may mean they are problematic. In theory, we only care about those who are missing 'S 1' or 'S 2'. Thus, after removing the files with excessive markers from above, we can now transform the data into wide format to see which files are missing which markers. The file **47255_RAW** has two 'S 1' markers in the data giving us issues, they will be removed from the analyses below. 

We also have several files (n=50) that are missing at least one of the three stimulus markers.

<img width="303" alt="Screenshot 2024-08-13 at 6 37 43 AM" src="https://github.com/user-attachments/assets/ef0ccc4e-934e-44c6-8a24-c69f9e5ab46a">


# Part 3: Preprocessing Pipeline

We need to identify which files are problematic and which are ready for preprocessing. This can be done using R code on the .vmrk files. If an EEG file has 'S 1', 'S 2', and 'S 3', then they will be split into eyes-open and eyes-closed recordings that will be saved in a separate directory. However, if at least one of these markers are missing then they will be temporarily placed on hold until a further plan is developed. 





