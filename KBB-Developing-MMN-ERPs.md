# Overview


## Part 1: Identify the type and frequency of markers

- Use the `pop_squeezevents(EEG)` to obtain these numbers.
- This function only works if ERPLAB is installed. 

## Part 2: Create an Event List


![Creating an Event List](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/981a1bbe-3800-4cd4-983f-bab357c59ffa)

The marker names will be associated with the following numbers:

- 3 = S3 (Deviant syllable) 
- 4 = S4 (Standard syllable)  
- -99 = boundary
- 14 = R4 (meaningless)
- 17 = R7 (meaningless)
![Assigning markers numeric values](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/5aa53f19-a310-4117-800e-61698e26b5ba)

- Afterwards press 'override'

```
EEG  = pop_creabasiceventlist( EEG , 'AlphanumericCleaning', 'on', ...
    'BoundaryNumeric', { 3  4 }, ...
    'BoundaryString', { 'S3  ' 'S4' }, ...
    'Eventlist', 'Z:\Leo\KBB_EEG_Pilot\Event List\Leo_MMN_syllable_condition_event_list.txt' );
```

## Part 3: Creating Bins

The step before was necessary to create this text file. In other tasks, like the [GnG Paradigm](https://github.com/LeoLedesma237/LeoWebsite/wiki/ONR-GnG-EEG-ERP-Creation), you can add markers after markers to make them condition. For example, interest in this marker only if it is followed by a marker that indicates if it is correct. In our case, we are interested solely in each marker separately. This is because the task is passive.  

![Creating Assignment Bins](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/568ced6c-6f82-41c1-844f-a8f4852a6a4c)

- Create an assigned bin. You can create it in MATLAB and then save it as a .txt file.

```
bin 1
Deviant stimulus
.{3}

bin 2
Standard stimulus
.{4}

```

- Set the pathway to the assigned bin on the GUI.

![Indicate Pathway to Assigned Bins](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/b21912e5-062b-4c46-b5b5-11daa4ac33ca)


## part 4: Extracting Epochs

- Set the time range of interest
- We did -100 to 300, which should capture the MMN

![Extracting Epochs ERPLAB](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/8e5099e5-9e5c-4dfd-a21c-e849ebccf4e5)


## Part 5: Removing segments with inappropriate marker location

- Some markers have been moved from where they are supposed to be based on earlier segmentation rejection. 
- These segments need to be removed.

![Removing Segments with Inappropriate Marker Location](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/62fada7a-d5f4-4cdb-9915-d2922884a271)


## Part 6: Compute average ERPs

![Computing averaged ERPs](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/fa28ccac-c28e-42e7-ac6e-01f3a6383e61)

- Naming and saving ERPs

![Naming and Saving MMN ERPs](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/210aa5f5-1cf0-4a56-bba8-2626bbdb7d22)

## Part 7: Manually Inspect the ERPs for each channel




## Part 8:





