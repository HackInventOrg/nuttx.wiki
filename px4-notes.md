![](https://docs.google.com/drawings/d/1O-PWnqiPlNr_BnKdnNnoHFyA0lctOiQg_o39zqE_V1c/pub?w=480&h=360)

# nuttx integration in px4: 

* nuttx is integrated as a **git submodule**
* actually it use a very old version (**NuttX-6.27 vs NuttX-7.18**)
* the nuttx is compiled and exported using (_make export_) to _NuttX/nuttx-export/libs/libnuttx.a_

# px4 application 

## Middleware

consist of 2 parts:
* DriverFramework the driver abstraction layer.
* uORB: the IPC communication layer, that handle communication between px4 components: it's an *asynchrounous* ipc. and it's implement the *reactive* manifesto. it implement (like Binder of android) a publish()/subcribe() API.
 
## Flight Stack 

the source code is hosted in: _modules_ folder like (_modules/navigator_)

the _examples_ folder is very interesting.

# Host Control 

the most used flight control software for px4 is *QGroundControl*

## Creating a new module for samv7
* source: http://dev.px4.io/advanced-drivers.html#bringing-up-a-new-platform
* 