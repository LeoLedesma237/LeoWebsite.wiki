Below is the code for the triggers in the MMN task. Triggers are signals sent by the software -in our case PsychoPy- that give information of the stimulus type and its latency. This is crucial for EEG research that incorporates event related potentials analysis. PsychoPy has code templates available for trigger sending via this link: [Sending triggers via serial port](https://psychopy.org/hardware/serialPortInstr.html). This will function for devices that have a serial port (like we do). 

Our MMN Task has three main routines that are presented in this order:

1) Tone_trial
2) Speech_trial
3) words_trial


We start first by identifying which port name needs to be added into the code. Open 'Device Manager' and scroll to Ports (COM & LPT). Once there, remove and plug in the TriggerBox and notice which of the Ports disappears/reappears from this. That will be the name of your port to use. Ours is COM4.

The next instructions will almost identically follow that mentioned in the [Sending triggers vial serial port](https://psychopy.org/hardware/serialPortInstr.html) link from above. 

In your routine, create a Code Component and give it a name. When opened, there are several tabs. The following code needs to go into the respective tab. 

## Tone Task

Tab: Begin Experiment

This is the tab where the name of the serial port goes.

```
# Import the necessary libraries
import serial

# Open a connection to the serial port (replace 'COM1' with your actual port)
ser = serial.Serial('COM4', baudrate=115200)

```

Tab: Begin Routine

```
stimulus_pulse_started = FALSE
stimulus_pulse_ended = FALSE

```

Tab: Each Frame


This is the chunk of code where most of the specifications in code are written in. For one, `Tone_Task` represents the name of the Sound Component in our routine. Thus the code is saying when the auditory stimuli is present do the following. The part of code inside this if statement is strictly for the trigger information. We created additional if statements that look into the excel file that was used to create this task. In that excel file, there is a column/variable named `Trial_Type` that is made up of the values Deviant and Standard, with the former representing deviant tones (1200 Hz). When a stimulus is a deviant tone, then the trigger code that gets sent through is the number 1, else if it is not a deviant stimulus (meaning it is a standard), then the trigger code that gets sent through is the number 2. 

```

if Tone_Task.status == STARTED and not stimulus_pulse_started:
    # Check if the current stimulus is the deviant or standard
    if Trial_Type == 'Deviant':
        trigger_code = '1'  # If it's deviant
    else:
        trigger_code = '2'  # If its standard
    
    # Send the trigger signal
    win.callOnFlip(ser.write, str.encode(trigger_code))
    
    # Record the start time of the trigger pulse
    stimulus_pulse_start_time = globalClock.getTime()
    
    # Mark that the trigger pulse has started
    stimulus_pulse_started = True

if stimulus_pulse_started and not stimulus_pulse_ended:
    if globalClock.getTime() - stimulus_pulse_start_time >= 5:
        # Send the trigger signal to end the pulse
        win.callOnFlip(ser.write, str.encode('0'))
        
        # Mark that the trigger pulse has ended
        stimulus_pulse_ended = True

```

## Speech Task



