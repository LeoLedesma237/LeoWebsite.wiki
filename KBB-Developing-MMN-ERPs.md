# Overview


## Part 1: Identify the type and frequency of markers

- Use the `pop_squeezevents(EEG)` to obtain these numbers.
- This function only works if ERPLAB is installed. 

## Part 2: Create an Event List

This is best done by code. It is difficult to do it accurately with the GUI system if the markers having spacings in them. Below is the code that creates the Event List we need. It is essentially an .txt file that is needed for the next steps. 

For the code below, the numbers in the second row indicate the numeric values the marker names are being changed to. In the third row, those are the names of the markers in the data. Every marker must have a numeric value associated with it or else the ERPLAB may start merging them or doing something incorrectly!

You will know if this was done correctly because the Command Window will report every instance where a marker gets encoded to the numeric value we assigned it to. 

```
EEG  = pop_creabasiceventlist( EEG , ...
    'BoundaryNumeric', { -99   3   4   14   17 }, ...
    'BoundaryString', { 'boundary' 'S  3 ' 'S  4' 'R  4' 'R  7'}, ...
    'Eventlist', 'Z:\Leo\KBB_EEG_Pilot\Event List\MMN_syllable_condition_event_list.txt' );

```

Afterwards export this Event List txt file since we will need to for later steps. 

![Exporting Event List](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/f55227b7-558a-40a6-874b-1cbde901fb52)

- Lastly, you will need to import it to every new file. You create this text file one time but then needs to be imported for each EEG file that needs ERPs extracted from it. 


## Part 3: Creating Bins

The step before was necessary to create this text file. In other tasks, like the [GnG Paradigm](https://github.com/LeoLedesma237/LeoWebsite/wiki/ONR-GnG-EEG-ERP-Creation), you can add markers after markers to make them condition. For example, interest in this marker only if it is followed by a marker that indicates if it is correct. In our case, we are interested solely in each marker separately. This is because the task is passive.  

![Creating Assignment Bins](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/568ced6c-6f82-41c1-844f-a8f4852a6a4c)

- Create an assigned bin. You can create it in MATLAB and then save it as a .txt file.
- For every bin, it needs a name Ex: `bin 1`.
- The second row will be the name of trial when averaged and plotted.
- The third row is the numeric value that represents the original marker.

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

- Look at your output in the Command Window. It will inform you if this was successful or not. Ex:  `Successful Trials per bin : 50  486`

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

![MMN Syllables ERPs Example 1](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/f4ad9fb7-1116-4ff3-a224-1013bbfe98db)



## Part 8: To be determined





