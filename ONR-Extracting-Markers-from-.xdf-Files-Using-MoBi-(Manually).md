# Overview

To do event-related potential (ERPs) analyses, we need to know when in time a stimulus was presented in the EEG data. In typical EEG research, trigger codes can be written into the software displaying the tasks that save the EEG files with this marker information. For ONR, however, we are creating and saving .xdf files that contain marker and EEG data saved separately. 

The goal of this script is to use some MATLAB code to extract the markers from the EEG Pilot data.  

## Part 1: Open 'Pilot IDs need Mobi'

- This is a list of GnG and Nback files from the Pilot IDs that need Mobi. This means these are .xdf files which we do not have extracted marker information from. 

![Files that need to go through MoBi](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/20a6f7de-fb79-4ccc-9012-6de995f88889)


## Part 2: Open 'Extracting Markers from XDF Files.m'

- This is a MATLAB script that is divided into three parts.
- To run MATLAB code in chunks, highlight the lines of code of interest, right-click it and then click on `Evaluation Selection in Command Window F9`.

#### Part 2a: Type in the name of the data enterer

- This part needs to be done one time. Do it every time you open MATLAB for the day. As long as this code is run and MATLAB stays open then it is not required to re-run.


#### Part 2b: Type in the ID Number and the Testing Day
 
- Only two lines of code need to be changed in this chunk. That is the value for the object `ID` and `Day`. Type in the ID number and the testing day in accordance with the file names in Part 1. 
- Highlight and run the lines of code as shown below.
- Keep note on the bottom left corner for the 'busy' sign. Wait for it to go away. 

![Open file in Mobi Lab](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/42c5225d-26a9-4dac-8ca8-2c6ae049becc)

#### Part 2c: Manually assigning 'Data' and 'Events'

- We need to tell Mobi Lab which of the 6 streams are the EEG data and which ones are the marker.

![Exporting Steps](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/39904746-a9c5-4c15-ab3a-7bc3078e8077)

![Assigning Data and Events](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/4f0eda1e-c88b-4088-ad65-f5baf8c85512)


#### Part 2d: Saving the markers as a .CSV

- Highlight the save portion of the code and run it as shown below.



## Part 3: Go back to Part 2b

- If there are still files in Part 1 that need to be processed through Mobi.
- This means we do not have their marker data information saved as a .CSV file yet. 
- Keep in mind, these files will not update immediately after markers have been saved. 
