The **rapid.m** class which is a subclass of magstim.m, is used to control Rapid^2 Magstim stimulators. This subclass inherits all the methods from its parent class, magstim.m, while also overwriting a few (i.e, _getParameters_, _remoteControl_, and _setAmplitude_) as well as adding some more commands for dealing with a **Rapid** device.

**Inherited methods** include [Initialising](https://github.com/ncrogasch/MAGPIE/wiki/Magstim-Class), [Connecting](https://github.com/nigelrogasch/MAGIC/wiki/Magstim-Class), [Disconnecting](https://github.com/nigelrogasch/MAGIC/wiki/Magstim-Class),, [Enabling and Disabling the device](https://github.com/nigelrogasch/MAGIC/wiki/Magstim-Class), [Sending Single Trigger](https://github.com/nigelrogasch/MAGIC/wiki/Magstim-Class), and [Getting Coil Temperature](https://github.com/nigelrogasch/MAGIC/wiki/Magstim-Class). 

**_Note_** that some of the following commands might not be available in your device depending on its version.


### **Enabling/Disabling Remote Control:**

This function overwrites the one in the parent class and maintains effective communication with a Rapid device.

`magstimObject.remoteControl(enable);`

* enable {boolean}: is a boolean that can be True(1) to enable and False(0) to disable the device

### **Setting Amplitude:**

To change to your target power value in a Rapid device, you can call this function:

`magstimObject.setAmplitudeA(power);`

* power {double}: is the desired power amplitude for stimulator A.

### **Setting Frequency, Duration, and Number of Pulses:**

This method allows you to alter the working stimulation frequency, duration of train and number of pulses in a single train for your device.

`magstimObject.setTrain(struct('frequency',Frequency,'duration',Duration,'numberOfPulses',NPulses));`

*  trainParameters {double struct}: is a numeric struct with three fields indicating the desired 'frequency', 'numberOfPulses', 'duration'. In each call of the function, only two of the three parameters can be set, leaving the third field null ([]). Frequency, Duration, and NPulses must be double numeric values.

```diff
-Note that one of the three fields must always be left empty. 
-The toolbox will automatically set the third parameter to the only possible valid value.
```

This function automatically checks for valid input boundaries with respect to the corresponding Energy-Power table of your Rapid device. 


### **Enabling/Disabling Enhanced Power Mode:**

In order to switch your device to work in enhanced power mode, you need to simply call the following function. 

`magstimObject.enhancedPowerMode(enable);`

* enable {boolean}: is a boolean that can be True(1) to enable and False(0) to disable the enhanced power mode.

### **Ignoring Coil Interlock Switch:**

Calling this command will cause the device to function while ignoring coil safety interclock. 

`magstimObject.ignoreCoilSafetyInterlock();`

### **Switching Between Single-Pulse and Repetitive Mode:**

This is done by calling the following function:

`magstimObject.rTMSMode(enable);`

* enable {boolean}: is a boolean that can be True(1) to enable and False(0) to disable the switching between single-pulse and repetitive mode.

### **Getting Rapid Parameters:**

This function overwrites the same method in its parent class and provides you with all the available information about the current instrument status and its various parameters.

`magstimObject.getParameters();`

### **Getting Device Version:**

To retrieve the version of your device, you can call:

`magstimObject.getDeviceVersion();`

### **Getting System Status:**

To retrieve the status of your device (i.e, Rapod and Instrument status), you need to call the following function: 

`magstimObject.getSystemStatus();`

```diff
- This command is not available in stimulator software versions prior to V9.0.
```


### **Getting Error Code:**

To be informed of the type of any possible error that might have occurred, you can call:

`magstimObject.getErrorCode();`

You can refer to the Rapid^2 user manual for a complete list of possible error codes.






