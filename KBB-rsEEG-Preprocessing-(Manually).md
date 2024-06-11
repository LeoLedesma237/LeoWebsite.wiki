### Overview

The listed scripts do the following to the resting-state EEG (rsEEG) data. 


- Part 1: Load in the data
- Part 2: Getting to know the data
- Part 3: Filter the data (1-45 Hz)
- Part 4: Re-reference (TP9, TP10)
- Part 5: Interpolating noisy channels
- Part 6: Segmentation rejection
- Part 7: Running ICA
- Part 8: Removing blink components
- Part 9: Documenting the steps
- Part 10: Saving cleaned EEG data


### Part 1: Load in the data

- These steps work specifically for BrainVision recordings. EEG recordings with other software will require different steps (ex: ONR .xdf files). 
- This also seems to load in channel information automatically.

![Loading BrainVision Files](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/2493fe83-3bfc-42d7-a776-6aef8652ea81)


### Part 2: Getting to know our data (one data recording)

- 31 Channels were loaded (is consistent with the .vhdr file; Pz is the reference so it is not counted)
- Sampling rate is 500 Hz (500 data points recorded in a second)
- Epochs is equal to 1. This means the data is continuous- there are no segments.
- Epoch end (sec) is 181. Divide this number by 60 and we get 3 minutes.
- Frames per epoch is 90920. This number is calculated by multiplying 500 by the number of seconds (181 x 500 = ~90920).
- Reference is unknown because we have not re-reference the data yet. We do know already that Pz was the reference electrode during the dry-EEG recording. 
- ICA weights are set to 'No' because ICA has not been run yet.
- Dataset size (Mb) indicates how large the recording is. 12.8 Mb is pretty small, I have several stat textbooks saved as PDFs that are 2-4 times larger than this. 

![Get to know our data](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/352a771e-a73c-4758-a4f5-f7988e2aa105)


### Part 3: Filter the data
- 1 - 45 Hz

![Filtering the data](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/3da6ab62-a99d-4f7f-8dcc-26a73a913801)


### Part 4: Re-reference
- TP9 and TP10
- The channel numbers coincide with the .vhdr file
- Notice after doing this the Reference row will be changed to Yes

![Re-reference the data](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/dec32ef9-3a7b-48de-bad4-f318a99d1551)

### Part 5: Check for noisy channels and interpolate them

- There are two ways to investigate for noisy channels. Both give the same information. The first is comparing the signals of each channel to each other in the recording. The other is calculating the power spectra of each channel and comparing those to each other. The signals that tend to deviate too much from the rest are considered noisy and should be interpolated. 

#### Investigate using scrolling

![Investigating Noisy Channels (Scroll)](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/d5a22f82-2fcc-49ec-b3a9-646c97d05d14)

#### Investigate using spectra and maps

![Investigating Noisy Channels (Spectra and Maps)](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/4851e3a3-6005-4db6-ac4e-e72c71cf9d74)

- Save the channel names in a separate excel file for each EEG recording.

![Interpolation Noisy Channels](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/52cd0183-d6e4-4e62-9c6b-3459e52b0088)


### Part 6: Segmentation rejection

- Set viewer to 120 microVolts
- Remove segments of data that look noisy. However, if the noise seems to be blink related then leave that in.
- Record the EEG recording length before and after segmentation rejection in a separate excel sheet. 

![Segmentation Rejection](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/f89dcae2-aa10-4cc4-ae39-7b2688f8aa72)


### Part 7: Running ICA

![Decomposing data by ICA](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/39646446-4ea4-419d-8c2d-c52bcf071f8f)

- Must manually enter 'pca' argument plus the number after it. This number will be equal to the starting number of channels, minus the number of channels used for a reference (the value is 1 if re-reference to the whole head), minus the number of channels interpolated. 
- Notice after doing this the ICA weights will be changed to Yes 

![Decomposing data by ICA Part 2](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/7fd3416a-56c7-4d04-8a65-58937e7f0499)


### Part 8: Removing blink components

![Inspect or label components](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/e9f3cf0d-8367-40e0-ad5b-951e6ff0a226)

- Flag the components that look like blinks.

![Blink Components](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/4e5d41b4-fbc7-49f4-b720-b7d5eba23817)

- Must remove the flagged components. 

![Remove Components](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/52ede80d-beb2-40ae-82d5-9d179f3e9a28)

### Part 9: Documenting the cleaning steps

- This is an example of what the excel sheet recording all of this information would look like. 

![Excel Sheet Tracker](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/4af35782-cc4d-4ae1-ac9c-82651520ba6d)


### Part 10: Save the EEG data

Notice the following about our saved data
- 2 channels were 'lost' due to them being re-referenced
- There are 10 events now. These represent 'boundary' events that show in the data were a segment was removed from the data. 
- The sampling rate was kept at 500 Hz
- The length of the recording was reduced by ~8 seconds.
- TP9 and TP10 were used for re-referencing
- ICA was conducted
- The dataset became larger (probably due to ICA)

![Saving EEG data](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/0d1a0cc0-e85b-4594-92ee-b0143e0eb513)


 
