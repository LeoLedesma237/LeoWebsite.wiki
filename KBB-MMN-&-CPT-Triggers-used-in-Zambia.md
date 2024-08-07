For a more in-depth view of how trigger codes work when programming them in PsychoPy and how they are read by BrainVision Recorder please read [KBB CPT Triggers (PsychoPy)](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CPT-Triggers-(PsychoPy)). This contains information from a pilot study done in the United States. One key difference there is the trigger box cable used contained 8 functional trigger bits, with one nonfunctional trigger bit (#6). The trigger box cables in Zambia contain three nonfunctional trigger bits (#5-7). Thus, we will need to modify the trigger codes for both the MMN & CPT Tasks and the 'Digital Port Settings' to make this functional.

In theory, we could write trigger code in PsychoPy for the tasks that are functional for two separate Digital Port Settings. However, since these settings in BrainVision Recorder have to be changed manually- and any small mistake would lead no triggers being saved, then it would be best to consider trigger codes for both tasks so the Digit Port Settings remain consistent. 

## Digital Port Settings

Open BrainVision Recorder and click on 'Amplifier'. Here we can see the number of trigger bits that are available for assigning a trigger type. There are two trigger types, 'Stimulus' and 'Response'. We will set the first three bits as 'Stimulus', since we have a variety of different stimuli for both tasks (**Four** for the MMN and **Six** for the CPT).


![Digital Port Settings](https://github.com/user-attachments/assets/c63823c8-281c-4d9e-8eb3-177cb37768c3)


## Deciding on which trigger codes to use
Reviewing what we know about binary numbers and trigger bits, we can create an excel sheet to give us an idea of which values to designate as trigger codes to create the desired 'Stimulus' or 'Response' triggers in the EEG data.

<img src="https://github.com/user-attachments/assets/abb44bcd-019a-41d4-b9d3-a89f6fa88c69" width="550">

