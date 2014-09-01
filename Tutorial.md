This tutorial is a step-by-step reference for building a basic SmartphoneBrainScanner2 application. The application will display a raw value from a single channel, by default using Emotiv EEG headset. 

## Getting the code

Default applications for SBS2 ([Heelo World](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-HelloWorld), [EEG Viewer](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-EEGViewer), [Data Collector] (https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-DataCollector)) can be found in a separate [repository](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-apps). You should clone both repositories ([smartphonebrainscanner2-core](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-core) and [smartphonebrainscanner2-apps](https://github.com/SmartphoneBrainScanner/smartphonebrainscanner2-apps)) into the same directory. If you clone them in different places, you will need to fix the include paths manually.

## Setting up the project

SBS2 framework is written in Qt C++. This means that the same code-base can be compiled and deployed on many different platforms. The platform-specific bits are described in the wiki in the [[Documentation]] subpages.

To follow the tutorial, please install [Qt SDK](http://qt-project.org/downloads). If you would also like to develop for Android, please download [Necessitas SDK](http://necessitas.kde.org/). The latter should also allow you to compile for Linux, OSX, and Windows.

Once you have Qt Creator installed, create a new Qt Quick Project. Choose Built-in elements only (for all platforms). Choose for which platforms you will be compiling the project. You now have an empty Qt project, make sure you can compile and run it.

## Configuring for SBS2

To add required SBS2 files to the project, open the .pro file of your project (e.g. sbs2-HelloWorld.pro) and add

    include(../../smartphonebrainscanner2-core/src/sbs2.pri)

If your core and apps repositories are not on the same levels, modify the above path so it points to sbs2.pri file from the core repository. You can use absolute paths. 

If the SBS2 files are added correctly, you should see an sbs2 subfolder in your project tree in Qt Creator.

This include uses a dummy decryption library for Emotiv EPOC which outputs a random signal. To obtain and include the real binary decryptor, please see [[Emotiv-EPOC]] page. 

## Callback object

The [[Architecture]] if SBS2 projects is build around callback object, receiving single EEG and metadata packet and dispatching it to data handlers.
Add New... to your project, choose C++ Class and set it as shown here:

[[Images/Tutorial/mycallback.png]]  

Modify `mycallback.h` so it contains:

    #ifndef MYCALLBACK_H
    #define MYCALLBACK_H
    
    #include <sbs2callback.h>
    
    class MyCallback : public Sbs2Callback
    {
        Q_OBJECT
    public:
        explicit MyCallback(QObject *parent = 0);
        void getData(Sbs2Packet *packet);
    signals:
        void valueSignal(QVariant value);
    public slots:
    };
    
    #endif // MYCALLBACK_H

Now `mycallback.cpp` needs to reimplement `void getData(Sbs2Packet* packet)` method:

    #include "mycallback.h"
    
    MyCallback::MyCallback(QObject *parent) :
        Sbs2Callback(parent)
    {
    }
    
    void MyCallback::getData(Sbs2Packet *packet)
    {
        setPacket(packet);
    
        if (currentPacketCounter%8 == 0)
	        emit timeTick8();
    
        emit valueSignal((QVariant)thisPacket->filteredValues["O2"]);
    }

This object will emit a timeTick signal every 8 packets (about 62.5 milliseconds) and the value of single EEG channel (O2) from every packet.

## Visualization

Qt support several frameworks for creating UI and visualizations. [QML](http://qt-project.org/doc/qt-4.8/) is a high-level, declarative language for describing interfaces. We include the entire interface for this application in main.qml:

    import QtQuick 1.0
    
    Rectangle {
        id: page //unique id of the main object
        width: 640 //width of the window
        height: 640 //height of the window
        color: "black" //background color of the window
        property int value: 0 //value of one EEG channel
        property int packetCounter: 0 //used for visualizing activity

        function timeTick()
        {
	        page.packetCounter = (page.packetCounter + 1)%16;
        }

        function channelValue(value_)
        {
	        page.value = value_;
        }

        Text
        {
	        anchors.centerIn: parent
	        font.pixelSize: 60
	        color: "white";
	        text: page.value
        }
    
        Rectangle
        {
	        color: "red"
	        anchors.right: parent.right
	        anchors.top: parent.top
	        width: 50
	        height: 50
	        MouseArea
	        {
	            anchors.fill: parent
	            onClicked:
	            {
		            Qt.quit();
	            }
	        }
        }

        Rectangle
        {
	        color: "red"
	        height: 33
	        width: height
	        opacity: page.packetCounter/16.0
        }
    }

That's it, the basic visualization is now ready to receive the time ticks and values.

## Putting everything together

Qt offers a system of signals and slots for communication between various components. This is how our callback and visualization will communicate, the only thing left is to connect them. 

Change `main.cpp` to:

    #include <QApplication>
    #include "qmlapplicationviewer.h"
    #include <QtDeclarative>
    
    #include <mycallback.h>
    #include <hardware/emotiv/sbs2emotivdatareader.h>
    
    Q_DECL_EXPORT int main(int argc, char *argv[])
    {
        QScopedPointer<QApplication> app(createApplication(argc, argv));
    
        qDebug() << "catalogPath: "<<Sbs2Common::setDefaultCatalogPath();
        qDebug() << "rootAppPath: "<<Sbs2Common::setDefaultRootAppPath();
    
        MyCallback* myCallback = new MyCallback();
        Sbs2EmotivDataReader* sbs2DataReader = Sbs2EmotivDataReader::New(myCallback,0);
    
        QmlApplicationViewer viewer;
        viewer.setOrientation(QmlApplicationViewer::ScreenOrientationAuto);
        viewer.setMainQmlFile(QLatin1String("qml/sbs2-HelloWorld/main.qml"));
        viewer.showExpanded();
    
        QObject *rootObject = dynamic_cast<QObject*>(viewer.rootObject());
    
        QObject::connect(myCallback,SIGNAL(timeTick8()),rootObject,SLOT(timeTick()));
        QObject::connect(myCallback,SIGNAL(valueSignal(QVariant)),rootObject,SLOT(channelValue(QVariant)));
    
        QObject::connect(app.data(), SIGNAL(aboutToQuit()), sbs2DataReader, SLOT(aboutToQuit()));
        QObject::connect((QObject*)viewer.engine(), SIGNAL(quit()), app.data(), SLOT(quit()));
    
        return app->exec();
    } 