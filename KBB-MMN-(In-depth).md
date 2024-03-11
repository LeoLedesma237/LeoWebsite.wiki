Our MMN task was created using PsycoPy-2023.2.3. This program is commonly used in psychological related research. It provides a graphical user interface to make programming tasks easier than writing code in Python. It is also designed to work well with Excel. Thus, researchers that have very low familiarity with Python code (including myself) can create columns (variables) in Excel with different values that can be used for trial manipulation in PsychoPy. This is exactly the approach we took.

However, instead of manually creating variables and their respective values in Excel, R scripts were used to create data frames that were saved as separate Excel files. Not only does this approach save time and allow for easy modifications to these variables in the future, but it also mitigates potential errors from manually entering values. Additionally, to verify that the R scripts and PsychoPy are producing the trials that we intended, a separate R script was created to report on the data quality of pilot data collection.

# Initial R script

The R scripts create a data frame with 4 variables and saves them as an excel file. The variables are as follows:

- file_name
- Stimuli_duration
- SOA_start
- SOA
- Trial_Type

Each MMN version was created by their respective R script. The `file_name` variable has two functions. It tells PsychoPy which stimulus to present and in which order, and it tells the program where to find the audio files locally on the directory. The `Stimuli_duration` indicates the max length of time the audio stimulus will be presented for. 



The `SOA` variable is the stimulus onset asynchrony (SOA) of each trial. The SOA is defined as the duration of time between the start of a stimulus and the start of the next stimulus. For out study, we set the SOA to 850 milliseconds (ms) for the tone version, based on recommendations from other MMN studies in children and young adults (Cheour et al., 2000; ).



1) Tones 

2) Phonemes

3) Words



# References

Cheour, M., Leppänen, P. H., & Kraus, N. (2000). Mismatch negativity (MMN) as a tool for investigating auditory discrimination and sensory memory in infants and children. Clinical neurophysiology, 111(1), 4-16.
 



