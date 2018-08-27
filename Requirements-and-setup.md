##  What you need

The requirements for this program is very simple.

 - An Arduino (Almost any Arduino can work (All that supports Adafruits NeoPixel library), take a look at the known supported Arduinos in the bottom of this page)
 - [Adafruits NeoPixel library](https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation)
 - NeoPixels (Or any of the pixel types supported by Adafruits NeoPixel library)
 - An external power supply for the LEDs
 - A USB cable from the PC to the Arduino

Thats it! All configurations are done from the PC, so you only have to upload the default .ino file supplied.

## What are the limits of this program?

This program supports up to 8 LED strips, at a total of 128 LEDs stable (in normal mode, possable to run more in compression mode). It is possable to push that number at bit higher, but it is not recommended, since most Arduinos only have 2kb og memory.

The pins that are supported are preset to pin 0 to 7. (These can be changed if desired in the .ino file)

## How do i set it up?

A setup could look like this:

![](https://vkqyzq.db.files.1drv.com/y4m7CMCmcVByC_hQyybX1dscsSj-WJpOVYXa2UqtiIPC9Hg5E5e0Lf5qxI9NG0K7h79Ijus0MBc1lEktMic3WyOwePEP-FYgfyhp1bhPxnvM5swYi7qC2TGpB_4sCyNGtB5SP9O0Ft_HMgKSs2rrsqZ4dAyGf9A2Y09u_qNt8-6kAaV3mj14l57Sr-3GrRKhW40iEWoCvqFybu667O4BOQmEg/examplesetup.png)

Where the data pin could be on any of the pins from 0-7

## Do i need to configure anything in the .ino file?

From a normal standpoint, no, all configurations for the strips are done from the PC. If you want to run more LEDs using a diffrent Arduino with more than 2kb of memory, you can change all the default macros in the top of the .ino file.

## Current known supported microcontrollers

 - Arduino Nano (1M Baud rate)
 - Arduino Uno (1M Baud rate)
 - Arduino Due (250000 Baud rate)

If you try to use a microcontroller that cannot run at 1M baud rate, you will have to change the first line in cfg.txt at the ArduLED.exe location.
