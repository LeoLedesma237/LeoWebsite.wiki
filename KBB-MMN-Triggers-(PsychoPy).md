Below is the code for the triggers in the MMN task. Triggers are signals sent by the software -in our case PsychoPy- that give information of the stimulus type and its latency. This is crucial for EEG research that incorporates event related potentials analysis. PsychoPy has code templates available for trigger sending via this link: [Sending triggers via serial port](https://psychopy.org/hardware/serialPortInstr.html). This will function for devices that have a serial port (like we do). 

Our MMN Task has three main routines that are presented in this order:

1) Tone_trial
2) Speech_trial
3) words_trial

Inside each routine, there is Custom Code Component that contains the code for sending the triggers named code_3. There are different tabs when this component is opened on the GUI. Below is an example of what it should like when the Begin Experiment tab is opened.


<img width="737" alt="Code3 MMN" src="https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/d68bc256-345f-43c9-b048-2bfcbab4adfd">


We start first by identifying which port name needs to be added into the code. Open 'Device Manager' and scroll to Ports (COM & LPT). Once there, remove and plug in the TriggerBox and notice which of the Ports disappears/reappears from this. That will be the name of your port to use. Ours is COM4.


```


```