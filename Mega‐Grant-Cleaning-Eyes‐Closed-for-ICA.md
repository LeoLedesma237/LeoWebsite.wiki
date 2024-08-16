# Overview

We are cleaning the EEG data enough for it to be ready for ICA. This is what the script is doing:

- Remove unwanted channels (EOGs and AUX)
- Adding Channels
- Filtering (0.5-30 Hz)
- Identifies and interpolated bad channels
- Remove EEG parts with +/- 100 uV
- Re-referenced to whole head
- Creates a log for the cleaning process

