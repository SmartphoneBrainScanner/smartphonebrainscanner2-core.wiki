## Data reading

Data reading on OSX is performed using [hidapi](http://www.signal11.us/oss/hidapi/). 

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