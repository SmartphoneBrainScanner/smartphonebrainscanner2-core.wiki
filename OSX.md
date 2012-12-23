#summary OSX-specific things.

= OSX =

== General ==

OSX supports all major functions of SBS2.

== Data reading ==

Data reading on OSX is performed using [http://www.signal11.us/oss/hidapi/ hidapi]. Unluckily there is a bug (seems like race condition) that sometimes prevent the app from starting to read the data from the device. Restarting the app one or several times fixes it, but the problem occurs randomly. Once data reading starts, it is reliable. See issue 1.

## OpenGL

VSync is not enabled by default in Qt/OpenGL resulting in tearing.
In order to enable it, in `glwidget.cpp`:


    #if defined(Q_OS_MAC)
    #include <OpenGL.h>
    #endif
    ...
    void GLWidget::initializeGL()
    {
    #if defined(Q_OS_MAC)
        const GLint swapInterval = 1;
        CGLSetParameter(CGLGetCurrentContext(), kCGLCPSwapInterval, &swapInterval);
    #endif
    ...