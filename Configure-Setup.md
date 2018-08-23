Most of this is said under [First Startup](https://github.com/kris701/ArduLED/wiki/First-Startup), however there are some extra tips and tricks that you can do with the configuration of a setup.

The program also allows the as many of the same "software ID" on different hardware ID´s, this means that you can create strips that light up simultaneously or one strip with one centre where the light starts, instead of the leds starting from the end. This is demonstrated on the picture below:

![](https://x0o90a.db.files.1drv.com/y4mXJeaFVxak1ybWvizD32RB5UrUmic2iOVJ14M1S_sqppxMx8gf8cMuhzm2nS24dCV9_b3P6RGUrnlXgA8BPjZ_JQzw-knnNIhIXWvyc8mT44YqKSVNjZ918eOMHQiCNxJg11IPMj-MAlpXFqWXSX4ttS3wiWqp-4adx4HjzLY2hLVSdufpnekepaaeGOcaQvXtWdlvcNrLUUwpSIIi2BYhg/wikimultipleled.png?psid=1)

For best performance, it is recomended to define individual strips for each part that contains a multiple "software ID", as shown on the picture above. This can make a wonderful setup, like this one:

![](https://vnvbqq.db.files.1drv.com/y4mwMKcnvUpncoS9k6ob-G-BwyU-waH6Vr4DtbL3kzZF67uVVG5j89YFAVc6fsjYEUOXNc3w9HDYUdYuVUSxduDjro0fbhM8blqFNI6u19HcMkORg6wjuqVxA_gj25dSbDBtgKvgq7rjMG28o5ZxUMWmEAtHoNfs9cRlzn-sfngIa-QycoqWlLftQSLjeAml1sX2NlbcaO0VDrqS6ARWqeXKA/sampletwo.gif?psid=1)

### Data Compression mode

**Data compression mode** is a mode that you can enable to run more LEDs on the same hardware. In normal mode, every LED have an ID in the series and what pin its on. However with data compression mode, it usess ranges instead of direct IDs. As an example, in my own setup, in normal mode, it would save 79 IDs and 79 Pin IDs, at a total of 158 values being saved. That filles quite a lot of space, so in data compression mode, it would save about 12 values instead. The way it works is it takes the highest and lowest values of a "box" in Configure Setup and uses those two values as to and from. So in my setup, the first box, would have the ranges 0-10, eg two values pr box. It then treats the hardware IDs from 46 to 36 as being linear and from there on, it works as if it was setup in normal mode. 
Using this mode, you can adress a lot more LEDs than in normal mode, the only limit being 64 "boxes" in the Configure Setup section. 
**IT IS HIGHLY RECOMMENDED TO USE DATA COMPRESSION MODE, SINCE ITS TESTED THE MOST**

### RGB Color order

This feature have been added, since some have an issue, where the color channels on LEDs have been mixed up. Here you can change the normal RGB to fx RBG if you green and blue channels are mixed. You do so by entering a capital R, G or B in the boxed, corresponding to the colors you want to output.