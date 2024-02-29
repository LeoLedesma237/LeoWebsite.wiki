# Overview
As of right now, there is no way for me to automate the next steps. Thus they will be shown by hand.

# Create an Event List

We need to extract the information from our current markers and label each one with a numeric value. This has to happen for the following functions in ERPLAB to work. First, we will use the `pop_squeezevents(EEG)` function to know what the current marker names of our EEG data are and how many there are in the data. This should be the same for all subjects and the markers should add up to 1050 (including stimuli and response markers separately) since no segments have been rejected. 

![renamed marker names](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/94e2e874-84ab-4188-bacc-44da83ab8c99)

The marker names will be associated with the following numbers (Go trials are odd and NoGo are even):

1 = Colors and Shape Go trial

2 = Colors and Shape NoGo trial

3 = Colors and Shape fixed IS Go trial

4 = Colors and Shape fixed IS NoGo trial

5 = Colors Shape Arrow Go trial

6 = Colors Shape Arrow NoGo trial

7 = Colors and Shape Reverse Arrow Go trial

8 = Colors and Shape Reverse Arrow NoGo trial

9 = Saber Color Matching Go trial

10 = Saber Color Matching NoGo trial

21 = Correct trial

22 = Incorrect trial

