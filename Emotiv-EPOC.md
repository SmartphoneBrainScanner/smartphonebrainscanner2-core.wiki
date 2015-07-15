[[Images/Emotiv-EPOC/emotiv.jpg]]

[Emotiv EPOC](http://www.emotiv.com/) is a low-cost end-user oriented neuroheadset. 14 channels are positioned according to 10-20 system at P7, FC6, T7, P8, O2, O1, FC5, F3, F4, T8, F7, F8, AF4, AF3. Two reference channels (CMS and DRL) are positioned at P3 and P4. Sampling rate is 128Hz. EPOC also includes gyroscopes (X and Y axis).
Emotiv licensing model is based on providing access to different level of data depending on license (see [store](http://emotiv.com/store/)). Only **research license** provides access to raw EEG data. 

## Obtaining Emotiv EPOC decryptor

In order to obtain the binary decryptor for SBS2, please contact support@emotiv.com. Mention that the decryptor is for Smartphone Brain Scanner 2 project and your platform (Android/Linux 32 bit/Linux 64 bit/OSX).

## Including Emotiv EPOC decryptor in the projects

The binary decryptor for Emotiv EPOC provides decryption of the raw EEG stream from the device. Due to the licensing limitations, we do not ship the open-source or binary version of this decryptor: we only provide open-source dummy version that outputs a random signal. 
You will need binary decryptor library for every platform you are going to use. The generic name of the static library is:

     libsbs2emotivdecryptor_platform.a

Examples: 

     libsbs2emotivdecryptor_android.a
     libsbs2emotivdecryptor_linux-g++-64.a
     libsbs2emotivdecryptor_macx.a

## Manual configuration for library 

Once you have the file or files for all platforms you are planning to use, you will need to:

* Change in your project .pro file from `include(/path/to/smartphonebrainscanner2/core/src/sbs2.pri)` to `include(/path/to/smartphonebrainscanner2-core/src/sbs2_binary_decryptor.pri)`
* Add static library to your project:
 * Right click on your project and choose 'Add library'
 * Choose 'External library' 
 * Select your .a decryptor file and chose for which platform it should be used 
  * This will add proper directives to your project .pro file and when compiled, the application will use proper decryption module

## Automatic inclusion of library

The following scheme should work in the future:

If the libraries are included in a `decryptor_libraries` directory on the same level as then the decryptor version will be automatically included.

    smartphonebrainscanner2-core/
    decryptor_libraries/libsbs2emotivdecryptor_linux-g++-64.a

