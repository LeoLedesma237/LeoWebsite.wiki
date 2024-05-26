Below is the code for the triggers in the CPT task. Triggers are signals sent by software -in our case PsychoPy- that give information of the stimulus type and its latency. This is crucial for EEG research that incorporates event related potentials analysis. PsychoPy has code templates available for trigger sending via this link: [Sending triggers via serial port](https://psychopy.org/hardware/serialPortInstr.html). This will function for devices that have a serial port (like we do). 

Our CPT is comprised of two blocks/routines in this order:

1) CPT Practice
2) CPT Real Task

We start first by identifying which port name needs to be added into the code. Open 'Device Manger' and scroll to Ports (COM & LPT). Once there, remove and plug in the TriggerBox from your computer's port and notice which port name disappears/reappears from this window. That will be the name of the port to write into the code. Ours is COM4.

The next steps will almost be identical to those in the link mentioned above. [Sending triggers via serial port](https://psychopy.org/hardware/serialPortInstr.html)

There is a clear distinction in this task than is present in the [KBB MMN Triggers (PsychoPy)]()


