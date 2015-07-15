## udev permission setup
Running the application on a Linux computer may require special setup of the permission of the device. Although it is possible to run the program as root it is not recommended. It is better to run the program as a user and then change the setup of `udev`.

On an Ubuntu computer touch and edit the following file:

`/etc/udev/rules.d/99-emotiv-epoc.rules`

Add something like: 

    #E: ID_MODEL=Receiver_Dongle_L01
    #E: ID_MODEL_ENC=Receiver\x20Dongle\x20L01
    #E: ID_MODEL_ID=ed02
    #E: ID_REVISION=0003
    #E: ID_SERIAL=Emotiv_Systems_Pty_Ltd_Receiver_Dongle_L01_SN20120229000459
    #E: ID_SERIAL_SHORT=SN20120229000459
    #E: ID_USB_INTERFACES=:030000:
    #E: ID_VENDOR=Emotiv_Systems_Pty_Ltd
    #E: ID_VENDOR_ENC=Emotiv\x20Systems\x20Pty\x20Ltd
    #E: ID_VENDOR_ID=1234
    #E: MAJOR=189
    #E: MINOR=385
    #E: PRODUCT=1234/ed02/3
    #E: SUBSYSTEM=usb

    ACTION=="add", SUBSYSTEMS=="usb", ENV{ID_VENDOR}=="Emotiv_Systems_Pty_Ltd", MODE="0666"
    ACTION=="add", SUBSYSTEM=="hidraw", ATTRS{interface}=="Emotiv RAW DATA", MODE="0666", SYMLINK+="emotiv_epoc"

After saving you might need to let the changes take affect with 

    $ sudo udevadm trigger --action=change

## Dependencies