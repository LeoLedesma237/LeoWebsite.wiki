Below is the code for the triggers in the MMN task. Triggers are signals sent by software -in our case PsychoPy- that give information of the stimulus type and its latency. This is crucial for EEG research that incorporates event related potentials analysis. PsychoPy has code templates available for trigger sending via this link: [Sending triggers via serial port](https://psychopy.org/hardware/serialPortInstr.html). This will function for devices that have a serial port (like we do). 

Our MMN Task is comprised of three blocks/routines that are presented in this order:

1) Tone_trial
2) Speech_trial
3) words_trial


We start first by identifying which port name needs to be added into the code. Open 'Device Manager' and scroll to Ports (COM & LPT). Once there, remove and plug in the TriggerBox from your computer's port and notice which port name disappears/reappears from this window. That will be the name of the port to write into the code. Ours is COM4.

The next steps will almost be identically to those in the link mentioned above. [Sending triggers vial serial port](https://psychopy.org/hardware/serialPortInstr.html)

In your routine, create a Code Component and give it a name (ex: trigger.code1). When opened, there are several tabs. The following codes needs to go into their respective tabs. 

## Tone Task

Tab: Begin Experiment

This is the tab where the name of the serial port goes.

```
# Import the necessary libraries
import serial

# Open a connection to the serial port (replace 'COM4' with your actual port)
ser = serial.Serial('COM4', baudrate=115200)

```

Tab: Begin Routine

```
stimulus_pulse_started = False
stimulus_pulse_ended = False

```

Tab: Each Frame


This is the chunk of code where most of the modifications for each researcher's study design can be written in. For starters, `Tone_Task` represents the name of the Sound Component in our routine. Therefore, you would want to change this to the name of your Component while keeping the .status that follows (ex: Image_Task.status). The if statements below this correspond to the name of the triggers you want to send to actiChamp. They must be numeric. We are telling PsychoPy specifically that we want our deviant stimuli to be coded in the EEG as the number 1 and our standard stimuli to be coded as the number 2. We can do this by using information already available in the excel sheet created to run the MMN task. One of these columns is named `Trial_Type` and contains the values Deviant or Standard for each cell. Thus, the information from that variable can be used to send the triggers we want to the EEG for later analysis. The remaining portion of the code should be left as is. 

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

tab: End Experiment

```
port.close()

```

## Speech Task

Tab: Begin Experiment

Leave this blank since we already coded this information in the previous task

```

```

Tab: Begin Routine

```
stimulus_pulse_started = False
stimulus_pulse_ended = False

```

Tab: Each Frame


For this task, the Sound Component is named Speech_Task, thus that was used for the first if statement in the code. The excel file that codes for the rows for this task also contains a column named Trial_Type that contains the values Deviant or Standard in each cell. Just like before, if the cell contains a Deviant value, then the trigger code will send the number 3. If not then the trigger code will send the number 4. 

```
if Speech_Task.status == STARTED and not stimulus_pulse_started:

    # Check if the current stimulus is the deviant or standard
    if Trial_Type == 'Deviant':
        trigger_code = '3'  # If it's deviant
    else:
        trigger_code = '4'  # If its standard
    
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

## Word Task

Tab: Begin Experiment


```

```

Tab: Begin Routine

```
stimulus_pulse_started = False
stimulus_pulse_ended = False

```

Tab: Each Frame



Same logic as the previous tasks apply. The Sound Component in this task is named Word_Task and the excel file that created it also contains a column named Trial_Type that is populated with Deviant and Standard cells. 


```
if Word_Task.status == STARTED and not stimulus_pulse_started:

    # Check if the current stimulus is the deviant or standard
    if Trial_Type == 'Deviant':
        trigger_code = '5'  # If it's deviant
    else:
        trigger_code = '6'  # If its standard
    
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

# Are the triggers sending?


### Visual Inspection
There are a couple of ways of checking whether the trigger codes are being transmitted as expected. The first and easiest is to open an EEG recording software such as PyCorder or BrainVision Record and physically look at your data. It does not have to be recording- just view your data in real time and see if any triggers are being embedded on to the data. Below is a picture to illustrate this. 


### Text File Inspection
Another and more thorough way is to record brain activity using one of the softwares just mentioned. Using BrainVision Recorder, saving an EEG file will output three file types:

1) .eeg
2) .vhdr
3) .vmrk

We would be interested in opening the .vmrk file, which can be done with NotePad. Additionally, this information can be read into R using the read.csv function, however, you would have to delete some of the rows in this file to get it to work properly. This text file shows you the order and types of triggers that were received by the software and thus embedded into the EEG data. Additionally, these markers include the latency in milliseconds for each trigger (however you need to multiply this value by 2 if your sample rate is 500 Hz to convert them into this time value). 






