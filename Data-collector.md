Data Collector is an application designed to record data from EEG device and to write the in the form of two files (.raw & .meta)


## Using the applicaton

### Start Page
Once you have successfully installed the application on your device, the page as below should appear the the screen.

![Step 1](https://raw.github.com/SmartphoneBrainScanner/smartphonebrainscanner2-DataCollector/devel/Screenshots/Screenshot_2013-10-18-22-04-47%5B1ddd%5D.png)

Here you specify the name of the subject and a 'one word' description of the current session (note that the name of the subject will be in the file names of the two generated files).

To insert the data, tap onto the box under the "Subject's Name" and then enter the name from the keyboard. When finished, close the keyboard and tap onto the box under "Session's Desc". Close the keyboard again and now  you should be able to press "Start" button.

### Collecting Data

![Step 2](https://raw.github.com/SmartphoneBrainScanner/smartphonebrainscanner2-DataCollector/devel/Screenshots/Screenshot_2013-10-18-22-06-3sdfs2.png)

In the top left corner you should see the information about the session which you entered previously. 

If the data emitter and receiver are set up correctly you should instantly see the number in the middle of the screen to increase, it denotes the number of data packages that has been received by the application. In case the number stays at "00" check whether the emocap is turned on and if the bluetooth receiver is plugged in to your device.

When the session is finished press "Save & Quit" button in the top right corner (or leave the application in any other way) and the files with data will be stored on your device.

To interpret these files see the page about [Data Handling](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core/wiki/Data-Handling)
