The **magventure.m** class is used for communicating with the Magventure stimulator. Different built-in methods in this class will empower you to have master control over your device.

### **Initialising:** 

To start working with the Magventure class, you need to first create an object of the class. This object will then be passed to each method as the primary input. 
The object will be constructed by defining the serial port using which you are intending to connect to your device.

`magventureObject = magventure('PortID');`

This line of code will check your computer to find the intended port and hold it as the main object of the class. 
Next, to start working with the toolbox you need to connect to the desired port already defined in your magventureObject.

### **Connecting:**

Using the next line of script, you will be connecting to the serial port and maintaining your connection unless an error occurs or until you manually disconnect it yourself.

`magventure.connect(magventureObject);` or simply `magventureObject.connect();` 

### **Disconnecting:**

As previously mentioned, you can easily disconnect the device from your computer using the following command line:

`magventure.disconnect(magventureObject);` or simply `magventureObject.disconnect();` 


### Outputs:


**In all the following commands, you can retrieve two outputs, one indicating the success or failure of the process _(errorOrSuccess)_ and the other would be the device response _(deviceResponse)_ which is a cell struct giving you details on the current parameters of the stimulator.** 


**You can choose to retrieve the device response by setting the _getresponse_ variable, which is the last input in all functions, to 1. The default value for this input is set to 0 in all the functions.** 



After establishing your communication with the stimulator, you can now easily utilize all the available commands depending on the version and model of your device. In the following, you will find separate introductions for each of the commands.



### **Enabling and Disabling:**

To start your control over your Magventure device, you can arm and therefore also disarm the stimulator.

`magventureObject.arm();`  

`magventureObject.disarm();`


### **Getting Status:**

To get the stimulator's current status and parameters, there are two built-in methods in this class. Each will provide specific information about the device based on the released _MagPro data transmisson_.

`magventureObject.getStatus();` 

`magventureObject.getStatus2();`

### **Setting Amplitude:**

To set the desired amplitude for coil A and/or coil B (in dual or twin mode) you can use the following function by defining your desired amplitudes in percentage. In dual or twin mode, the variable _desiredAmplitudes_ would be a vector of length two. 

`magventureObject.setAmplitude(desiredAmplitudes);`
   

### **Sending Single Trigger:**

To send a single trigger to the stimulator, you can call:

 `magventureObject.fire();`

### **Starting Train:**

By calling the following function, you will evoke the stimulator by sending a train of pulses:

`magventureObject.sendTrain()`

### **Setting Train Parameters:**

To set your desired parameters for the pulse train, you can input these values to the following function:

`magventureObject.setTrain(repRate,pulses,numberOfTrains,iti);`

* repRate {int}: represents the number of pulses per second
* pulses {int}: represents the number of pulses in each train
* numberOfTrains{int}: represents the total amount of trains arriving in one sequence
* iti {int}: represents the time interval between two trains in seconds, described as the time period between the last pulse in the first train to the first pulse in the next train.

### **Setting Page:**

You can call this function to set the page which is shown on the Magventure device.

`magventureObject.setPage('page');`

* page {char}: defines the page. Valid inputs in Magventure: 'Main','Train','Trig','Config','Protocol'.

### **Setting Trig and Charge Delay Parameters:**

This function allows you to determine a number of parameters on your device. 

`magventureObject.setTrig_ChargeDelay(trigInDelay,trigOutDelay,chargeDelay);`

* trigInDelay {int}: allows setting a delay in milliseconds from the time of arrival of an external trigger input to the time for the magnetic stimulation to be provided.
* trigOutDelay {signed int}: allows setting a delay in milliseconds from the time of the magnetic stimulation to the time of the external trigger to be provided.
* chargeDelay {int}: defines the time in milliseconds to make the device wait, before recharging.


### **Set/Get Mode, Waveform, Current Direction, Burst Pulses, IPI, B/A Ratio Parameters:**

To set the desired working mode, waveform, current direction, burst pulses, IPI, B/A ratio parameters or get the current parameters from the device, you can call these commands.

1. **Set Commands:**

`magventureObject.setMode('mode');`

* mode {char}: defines the desired working mode. Valid inputs in Magventure: 'Standard','Power','Twin','Dual'.

`magventureObject.setWaveform('waveform');`

* waveform {char}: defines the desired waveform. Valid inputs in Magventure: 'Monophasic','Biphasic','HalfSine','BiphasicBurst'.

`magventureObject.setCurrentDir('currentDir');` 

* currentDir {char}: defines the desired current direction. Valid inputs in Magventure: 'Normal','Reverse'.

`magventureObject.setBurst(burstPulses);`

* burstPulseIndex {int}: _Biphasic Burst_ can be selected with 2,3,4, or 5 pulses in each stimulation. Valid inputs in magventure: 2,3,4,5.

`magventureObject.setIPI(ipi);` 

* ipi {int}: represents _Inter Pulse Interval_ which defines the duration between the beginning of the first pulse to the beginning of the second pulse.

`magventureObject.setBARatio(BARatio);`

* BARatio {int}: when working in Twin Mode, the amplitude of the two pulses A and B are controlled in an adjustable ratio between 0.2-5.0. _Pulse B_ is being adjusted to a selected percent ratio proportional to _Pulse A_.


2. **Get Commands:**

`magventureObject.getWaveform();`

`magventureObject.getMode();`

`magventureObject.getCurrentDir();`

`magventureObject.getBurst();`

`magventureObject.getIPI();`

`magventureObject.getBARatio();`