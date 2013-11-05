Data Collector is an application designed to record data from EEG device and to write the in the form of two files (.raw & .meta)

## Start Page
Once you have successfully installed the application on your device, the page as below should appear the the screen.

[[Images/Applications/DataCollector/StartPage.png]]

Here you specify the name of the subject and a 'one word' description of the current session (note that the name of the subject will be in the file names of the two generated files).

To insert the data, tap onto the box under the "Subject's Name" and then enter the name from the keyboard. When finished, close the keyboard and tap onto the box under "Session's Desc". Close the keyboard again and now  you should be able to press "Start" button.

## Collecting Data

[[Images/Applications/DataCollector/DataPage.png]]

This is the page where the data is being collected by the application. In the top left corner you should see the information about the session which you entered previously. Top right is the [Save & Quit Button](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core/wiki/Data-collector#save--quit), in the middle left the picture stimuli for [ERP](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core/wiki/Data-collector#event-related-potential-erp). Middle right is current [data preview](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core/wiki/Data-collector#data-preview) and on the bottom, [a map of electrodes' signals quality](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core/wiki/Data-collector#electrodes-signal-quality-map)

### Data preview
[[Images/Applications/DataCollector/data.png]]

**Collected Packages:** If the data emitter and receiver are set up correctly you should instantly see this number to increase, it denotes the number of data packages that has been received by the application. In case the number stays at "00" check whether the emocap is turned on and if the bluetooth receiver is plugged in to your device.

**Signal Quality:** Tells you how packets are being received every second. When this number is lower that 128 it means that there is something wrong with your Bluetooth connection or that the receiver is too far from the emitter and you are not getting all the data from emocap.

**Elapsed time:** Indicates the duration of current session

**Correct answers:** This counter is for ERP session showing how many times did the user press the correct symbol

### Electrodes' signal quality map
[[Images/Applications/DataCollector/scalpmap.png]]

The picture in the bottom of the page shows the setup of the electrodes where each little square represents an electrode. Different colors depicts different impedance between the electrode and the reference (hence the quality of the signal received). The qualities in decreasing order are Green (best quality), Yellow, Orange, Red, Black (worst quality).

You can switch between two arrangements of the electrodes ('emocap' & 'emotiv') by tapping onto the image of the map.

### Event Related Potential (ERP) 
[[Images/Applications/DataCollector/erp.png]]

For the purpose of possessing ERPs readings the is a pair of images appearing on the screen randomly (here circle & cross). The subject will be asked to either look out for the chosen image or tap onto the preselected image in which case the 'correct answer' counter on the right will increase.

### Save & Quit
[[Images/Applications/DataCollector/SQ.png]]

When the session is finished press "Save & Quit" button in the top right corner (or leave the application in any other way) and the files with data will be stored on your device.

To interpret these files see the page about [Data Handling](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core/wiki/Data-Handling)