#summary Acer Iconia Tab A500.

= Acer Iconia Tab A500 =

http://upload.wikimedia.org/wikipedia/en/6/64/Acer_Iconia_A500.jpg

[http://en.wikipedia.org/wiki/Acer_Iconia_Tab_A500 Acer Iconia Tab A500] is a 10'' Android tablet. It features full-sized USB port, support for USB hubs and fair processing power (NVIDIA Tegra 2). Rooting however is a bit tricky procedure.

== Preparing Device ==


Instructions for installing HIDRAW support on Acer Iconia A500

These instructions are for Acer Iconia A500 with stock Android 3.0.1 or 3.1. If you are trying to do these steps on another device pay extra attention to small differences.


If your Android version is 3.1 go to point TODO

If your Android version is 3.2 and it is not rooted, google for instructions on downgrading to 3.0 or 3.1 and come back.



 * STEP 0: Prepare the environment (you will need Linux to do that)
  # Follow the setup presented in http://source.android.com/source/initializing.html . However, the only thing that you will need from the repo is the platform_prebuilt. The rest is manufacturer specific and the code in the repo will only work with google devices (Nexus One, Nexus S, Galaxy Nexus).
  # While executing multiline commands pay close attention to whether all the listed packages installed correctly. If one was missing, the apt get will not attempt to install the next ones. In such cases, you need to remove the missing package from the list and try again.
  # Download the 3.2 kernel source from http://support.acer.com/us/en/product/default.aspx?tab=4&modelId=3851
  # Go to settings -> applications -> accept applications form non market sources.
  # Go to development -> enable usb debugging and disable sleep while charging.
  # At all times in all those procedures make sure that the charger is connected. And that you have at least 30% of the battery.

 * STEP 1: Root your device
  # Download iconia root apk and install on table (using adb install GingerBreak-v1.20.apk).
  # Run the Iconia root app on the tablet and choose the Root option.
  # Wait and you will receive full root access.

 * STEP 2: Install CWM Recovery
  # Connect to wifi.
  # Choose to download software update but do not install it when it is finished. You can progress with the next steps. 
  # Please, do not install this update when it is finished downloading. Seriously.
  # Go to Android Market and download Acer Recovery Installer.
  # If you have problems with the Market after rooting, Force stop and clear cache on: Market, Android Services Framework and reboot.
  # Run Acer Recovery Installer and install ClockworkMod Recovery (make a backup of the original one if asked).

 * STEP 3: Update from Android 3.0.1 to 3.1
  # Download the superuser from http://androidsu.com/superuser/ and unzip it.
  # Make sure an SD card is insterted into the tablet.
  # Download your OTA update from your tablet to your computer: 
{{{
  adb shell
  su
  cd cache
  ls
  (you will see one zip file there, copy this zip file to the sdcard):
  cat <FILENAME>.zip > /sdcard/<FILENAME>.zip
  (this will take some time)
  (exit adb (type exit twice))
  adb pull /sdcard/<FILENAME>.zip
}}}
  # Try to unzip the downloaded file. If you manage, go directly to point 7. 
  # Decrypt the downloaded update file using the Xor 0.2 tool from http://aluigi.altervista.org/mytoolz.htm: (Windows needed, only Acer encrypts the updates, might not be necessary):
{{{
  xor <FILENAME>.zip update31.zip 0x12
  Unzip the new zip file. If you manage, go directly to point 7.
}}}
  # Seems they changed the encryption key. First two bytes in the original zip should say PK. find out which value you need to xor the first two bytes with to get PK and xor the whole file.
  # Unzip the update, then unzip the update.zip from the update.
  # From the unzipped super user copy the contents of the system folder and paste them into the update system folder
  # Edit the META-INF\com\google\android\updater-script. Add the missing lines for installing the super user and remove those which refer to recovery, see the attached script updater-script#1
  # Repack the files it up into zip (make sure that the files are in the root of the archive, not in a update folder inside of the archive)
  # copy the packed and modified update onto sdcard:
{{{
  adb push update31.zip /mnt/external_sd/update31.zip
}}}
  # Turn the tablet off. Power it up while holding volume down (or more specifically, volume.. left?).
  # When CWM starts, make a full backup.
  # Install zip from SDcard -> choose zip (update31.zip).
  # Reboot your tablet. It is now using Android 3.1.
  # Go to Settings=>About tablet -System updates->check now. 
  # You will get a message that an update is ready to install. This is the old update which is not there anymore. Press ok.
  # A message will say that the update was invalid. Check for updates again. It will download the next update. 

 * STEP 4: Update from Android 3.1 to Android 3.2
  # Follow points 1-8 from step 3. 
  # In the new update zip to remove the boot blob file, references to recovery and the blob, add the super user files. Use the updater-script#2 instead of the original.
  # Repeat the points 10-15 from STEP 3.

 * STEP 5: Modify the Kernel
  # Follow the steps 1-3 from http://android.serverbox.ch/?p=285 bearing in mind points 2-4 from this step.
  # Your android ndk is in the platform_prebuilt folder which you got from the google repo .
  # In the menuconfig check hidraw.
  # In the .config file set your extra version moniker (to your name for example) and make sure that all the hidraw options are enabled.
  # Make the whole kernel using make ARCH=arm CROSS_COMPILE=arm-eabi- -j4
  # If you set everything up correctly it should compile.
  # 3 important files come out of the compilation, see the last line of the compilation output for their location: 
{{{
  bcm4329.ko
  scsi_wait_scan.ko
  zImage
}}}

 * STEP 6: Place the new Kernel and the WIFI module on the device
  # Unzip the hidraw.zip from kernel_files_sbs2_acer_a500_1_0.zip from Downloads.
  # Take the .ko files which you created in step 5 and place them in the system/lib/modules/ folder of the attached hidraw.zip file.
  # Take the zImage file and place it in the kernel/ folder of the attached hidraw.zip file.
  # IMPORTANT: if your device is different than Acer Iconia A500, make sure that the updater-script points to the right mount point of the system and boot folders. (use mount command in adb shell).
  # Pack the hidraw.zip, place it on the sdcard and use CWM to flash it just like you did with the system updates.

At that point, when Emotiv EPOC USB dongle is connected, it will be mounted in /dev/hidraw1 and can be read by SBS2 applications. The software can be compiled and run in a standard way as described in the [Android Android] section.