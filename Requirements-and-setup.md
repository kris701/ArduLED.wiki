**_Up to date as of version 1.6_**

### Table of Content

* [What you need](https://github.com/kris701/ArduLED/wiki/Requirements-and-setup#what-you-need)
* [What are the limits of this program?](https://github.com/kris701/ArduLED/wiki/Requirements-and-setup#what-are-the-limits-of-this-program)
* [How do i set it up?](https://github.com/kris701/ArduLED/wiki/Requirements-and-setup#how-do-i-set-it-up)
* [Do i need to configure anything in the.ino file?](https://github.com/kris701/ArduLED/wiki/Requirements-and-setup#do-i-need-to-configure-anything-in-the-ino-file)
* [Current knows supported micro controllers](https://github.com/kris701/ArduLED/wiki/Requirements-and-setup#current-known-supported-microcontrollers)

## What you need

The requirements for this program is very simple.

 - An Arduino (Almost any Arduino can work (All that supports Adafruits NeoPixel library), take a look at the known supported Arduinos in the bottom of this page)
 - [Adafruits NeoPixel library](https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation)
 - NeoPixels (Or any of the pixel types supported by Adafruits NeoPixel library)
 - An external power supply for the LEDs
 - A USB cable from the PC to the Arduino

That's it! All configurations are done from the PC, so you only have to upload the default.ino file supplied.

## What are the limits of this program?

The main limits when it comes to the amount of LEDs you can run, depends on what micro controller you use. A normal Arduino have 2kb of memory, and every LED takes up one byte. That would mean that you could run almost 700 LEDs with nothing else on the Arduino. To make sure there is also space for variables use by the Arduino, it is more likely around 500 LEDs you can run at a max.

The pins that are supported are preset to pin 0 to 7. (These can be changed if desired in the.ino file)

## How do i set it up?

A setup could look like this:

![](https://vkqyzq.db.files.1drv.com/y4m7CMCmcVByC_hQyybX1dscsSj-WJpOVYXa2UqtiIPC9Hg5E5e0Lf5qxI9NG0K7h79Ijus0MBc1lEktMic3WyOwePEP-FYgfyhp1bhPxnvM5swYi7qC2TGpB_4sCyNGtB5SP9O0Ft_HMgKSs2rrsqZ4dAyGf9A2Y09u_qNt8-6kAaV3mj14l57Sr-3GrRKhW40iEWoCvqFybu667O4BOQmEg/examplesetup.png)

Were the data pin could be on any of the pins from 0-7

## Do i need to configure anything in the.ino file?

From a normal standpoint, no, all configurations for the strips are done from the PC. If you want to run more LEDs using a different Arduino with more than 2kb of memory, you can change all the default macros in the top of the.ino file.

## Current known supported micro controllers

 - Arduino Nano (1M Baud rate)
 - Arduino Uno (1M Baud rate)
 - Arduino Due (250000 Baud rate)

If you try to use a micro controller that cannot run at 1M baud rate, you can change the baud rate under the General Settings section. On the arduino side, one of the first lines that says BaudRate can be changed to the desired baud rate.