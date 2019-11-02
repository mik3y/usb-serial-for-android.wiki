This is a collection of FAQ-style troubleshooting tips.

## My USB device is not recognized

Check with an App that uses this library and shows all USB devices, e.g. [Serial USB Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_usb_terminal). 
The *Serial Example* app in this project is not sufficient , as it does not show devices where no driver is detected.

If still no USB device is shown, check the web for [USB Host Mode](https://developer.android.com/guide/topics/connectivity/usb/host.html) aka. [USB OTG](https://en.wikipedia.org/wiki/USB_On-The-Go) support for your Android device.
Missing support is more likely for older devices. 

For an incomplete list of Android devices with known issues look [[here|Compatible-Android-Devices]].


## My USB device is recognized, but no driver is detected

The library includes a list of USB vendor and device ID's (VID/PID) that are typically used by the supported chips. In case of unusual ID's, use a [Custom Prober](https://github.com/mik3y/usb-serial-for-android#probing-for-unrecognized-devices) or specify a fixed driver.

Non USB-to-Serial devices like mass-storage, mouse, GPC receivers, ... and rarely used USB-to-Serial chips including Hoitek HE2325U and FTDI FT312D are not supported.  


## I use one of the supported USB devices, but connection fails

This library is not compatible with very old CH340 chips.


## My device is connected, but I receive no / wrong data

A common issue is wrong baud rate.


## I am using an Arduino Uno, Sparkfun Pro Micro, or other Arduino and `if (Serial)` doesn't work.

Most Arduinos with CDC driver use the DTR line to determine serial channel readiness.  In your Android code, call `setDTR(true);`


## How do I access `/dev/ttyUSB0`?

You don't.  `/dev/tty*` is the Linux kernel's driver interface to various serial devices.  Certain devices and custom ROMs *may* expose serial devices this way, but this library does not use this interface.


## When reading a message, why don't all bytes arrive at the same time?

The protocol layer does not guarantee all bytes will arrive in a single message. In fact the protocol layer doesn't have any knowledge of what your "message" is — it is just an interface for sending a serial stream of bytes.

For example, to receive a 100 byte string, you might read 64 bytes, then 36 bytes, instead of a single message of 100 bytes.

You need to account for this problem when designing your protocol. Some common techniques:

* Fixed length messages: If you a message is always going to be 100 bytes, just keep reading until you have all 100.
* Length-prefixed messages: Prefix every message with a fixed-length `size` value; your message is complete after you've read `size` more bytes.
* Newline-terminated messages: Read until you see a `\n` (or any other "terminal" character).


## How to eliminate continuous *D/UsbRequestJNI* messages in logcat output for FTDI devices

FTDI devices send the control line status each 16 ms. You can reduce the tracing level with `adb shell setprop log.tag.UsbRequestJNI info`. There have been reports this this does not work on older Android versions.


## Does this library work with Ionic/Cordova/Xamarin/App Inventor/... development framework?

If your framework can import Java .jar files, look [[here|Build-Variants#Jar]] for instructions about creating a .jar file. 
