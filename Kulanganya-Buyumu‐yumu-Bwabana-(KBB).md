# Overview

This following page is to slowly organize the pages dedicated to KBB related work.


# Protocols

- dry-EEG data collection protocol: [KBB Dry-EEG Data Collection Protocol](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Dry%E2%80%90EEG-Data-Collection-Protocol)


---


<img width="1200" alt="Screenshot 2024-09-24 at 1 00 58 AM" src="https://github.com/user-attachments/assets/eced5ed8-fd57-478c-aa35-0403bdd30873">


---

- Most behavioral data is collected through tablets and then uploaded to KoboToolBox (cloud)
- An R script downloads the data directly from KoboToolBox to a TIMES server
- These data are then scored/preprocessed, however, some data require manual inspection (screener data)
- The following behavioral data are **not** available through KoboToolBox:
    - Auditory Attention
    - Response Set
    - Narrative Task
- Receptive Vocabulary is in KoboToolBox, but is unable to be downloaded automatically due to conflicting versions in the questionnaire
- Physical Data is also in KoboToolBox, but is unable to be downloaded automatically as well. 
- EEG and Genetic data are not saved on KoboToolBox

# Screening

This section covers all of the scripts used to get through the screening scoring process. The **WorkFlow Part 2** script calls several of the scripts above, thus you can start at that code and go from there. 


- A general summary of the scripts below and what they are doing:

- In depth CFM2-4 and Birbeck Epilepsy Scoring: [KBB CFM2-4 and Birbeck Scoring](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM2%E2%80%904-and-Birbeck-Epilepsy-Scoring)

- In depth CFM5-17 and Birbeck Epilepsy Scoring: [KBB CFM5-17 and Birbeck Scoring](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM5%E2%80%9017-and-Birbeck-Epilepsy-Scoring)

- In depth CFM2-4 and CFM5-17 cleaning before matching: [KBB CFM2-4 and CFM5-17 DD Data WorkFlow Part 1](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM2%E2%80%904-and-CFM5%E2%80%9017-DD-Data-Work%E2%80%90Flow-Part-1)

- Fuzzy Matching HOH IDs for quality control purposes: [KBB Fuzzy Matching HOH IDs](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Fuzzy-Matching-HOH-IDs)

- Manually matching procedure: [KBB CFM2-4 and CFM5-17 Matching WorkFlow Part 2](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM2%E2%80%904-and-CFM5%E2%80%9017-Matching-Work%E2%80%90Flow-Part-2)

- Incorrect Tester Error: [KBB Screener Tester Error](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Screener-Tester-Error)


# Scoring Functions

- Overview of Scoring Function1 [KBB Scoring Function1](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Scoring-Function1)



# Behavioral Measures:

- Scoring Pattern Reasoning: [KBB Scoring Pattern Reasoning](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Scoring-Pattern-Reasoning)



# Physical Data

- Scoring Physical Data: [Physical Data Scoring](https://github.com/LeoLedesma237/LeoWebsite/wiki/Physical-Data-Scoring)


# Resting State

- To learn an overview of rsEEG [KBB Resting-state EEG](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Resting%E2%80%90state-EEG)

# Mismatch Negativity (MMN)

- To learn an overview of the MMN [KBB MMN](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN)

- To lean more in depth about the creation of the MMN [KBB MMN (In depth)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-(In-depth))

- To learn about the trigger codes used for the MMN [KBB MMN Triggers (PsychoPy)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-Triggers-(PsychoPy))

# Continuous Performance Task (CPT)

- To learn an overview of the CPT [KBB CPT](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT)

- To lean more in depth about the creation of the CPT [KBB CPT (In depth)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT-(In-depth))

- To learn about the trigger codes used for the CPT [KBB CPT Triggers (PsychoPy)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT-Triggers-(PsychoPy))

# Final Trigger Codes (MMN & CPT in Zambia)

- The MMN & CPT trigger code used in Zambia [KBB MMN & CPT Triggers used in Zambia](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-&-CPT-Triggers-used-in-Zambia)

# Neuroimaging Pilot

## Resting-state EEG (Eyes Open and Closed)

- Preprocessing resting-state EEG data: [KBB rsEEG Preprocessing (Manually)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-rsEEG-Preprocessing-(Manually))

- Running FFT on the clean rsEEG data: [KBB rsEEG FFT](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-rsEEG-FFT)

- Visualizing the rsEEG power spectrum: [KBB rsEEG Power Spectrum](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-rsEEG-Power-Spectrum)

## Mismatch Negativity (MMN)

- Preprocessing MMN EEG data: [KBB MMN Preprocessing (Manually)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-MMN-Preprocessing-(Manually))

- Developing the MMN ERPs: [KBB Developing MMN ERPs](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Developing-MMN-ERPs)

- Visualizing the MMN in R: [KBB Visualizing the MMN](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Visualizing-the-MMN) 


# Identifying EEG Sample

- This is the first attempt to identify who from our recruited subjects is eligible for dry-EEG: [KBB dry-EEG Sample Redesign](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-dry%E2%80%90EEG-Sample-Redesign)


# Creating the Parent Reports

- This is a guide for how the parent reports are constructed: [KBB Parent Reports Outlined](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Parent-Reports-Outlined)


# Analyses

- Different types of CFM data analyses: [KBB Analyzing CFM data](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Analyzing-CFM-data)