This tutorial is a step-by-step reference for building a basic SmartphoneBrainScanner2 application. The application will display a raw value from a single channel, by default using Emotiv EPOC headset. 

## Getting the code

Default applications for SBS2, including sbs2-HelloWorld can be found in a separate [repository](https://github.com/h0pbeat/smartphonebrainscanner2-apps). You should clone both repositories ([smartphonebrainscanner2-core](https://github.com/h0pbeat/smartphonebrainscanner2-core) and [smartphonebrainscanner2-apps](https://github.com/h0pbeat/smartphonebrainscanner2-core)) into the same directory. If you clone them in different places, you will need to fix the include paths manually.

## Setting up the project

SBS2 framework is written in Qt C++. This means that the same code-base can be compiled and deployed on many different platforms. The platform-specific bits are described in the wiki