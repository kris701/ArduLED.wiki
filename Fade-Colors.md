**_Up to date as of version 1.6_**

### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Fade-Colors#overview)
* [RGB Values](https://github.com/kris701/ArduLED/wiki/Fade-Colors#rgb-values)
* [Fade speed and factor](https://github.com/kris701/ArduLED/wiki/Fade-Colors#fade-speed-and-factor)
* [Brightness](https://github.com/kris701/ArduLED/wiki/Fade-Colors#brightness)

### Overview

This is the simplest function of the program to use.
It has five options RGB values, fade speed and fade factor:

![](https://wxwzoq.db.files.1drv.com/y4mndIVjXAmmc25dgN3xZOsYZVWdO24J_EVvady7qYlfbpc_cEh55axa2-yGtzKjQSb1pa6Paj1kdRxbskIgyGwyiJj4ES4Ld6eGqwaUsxttqoNhSFGUMOUpeeZB0v8mKAzpB5jIpFIu6uknptTudXY33K8DBGXfVewRS-511l0ve4ooY2CUMw7NTucwLXtfQcpx2dY6IpkqE2vDDrMZtq0DA?psid=1?width=387&height=243&cropmode=none)

### RGB Values

The values of the colors Red, Green and Blue are in RGB format. That means that the values are within 0 to 255.
You can drag these bars up and down to generate different color sets. It automatically sends a color when you lift your mouse button. 

### Fade speed and factor

These two values, **Fade Speed** and **Fade Factor** determine how fast, and how steep the fading is going to be. The function for each color "jump" is as follows:

       ColorJumpR = (PreviousColorR - NewColorR) * FadeFactor
       ColorJumpG = (PreviousColorG - NewColorG) * FadeFactor
       ColorJumpB = (PreviousColorB - NewColorB) * FadeFactor
       CurrentColorR = PreviousColorR - ColorJumpR
       CurrentColorG = PreviousColorG - ColorJumpG
       CurrentColorB = PreviousColorB - ColorJumpB

Overtime a jump have been made, the Previous Color values changes to the current colors, and then the function starts from the top again, after a delay, determined by the Fade Speed are made. 

**Example**

We can make an example:

       ColorJumpR = (0 - 0) * 0,10 = 0
       ColorJumpG = (0 - 255) * 0,10 = -25,5
       ColorJumpB = (0 - 128) * 0,10 = -12,8
       CurrentColorR = 0 - 0 = 0
       CurrentColorG = 0 - (-25,5) = 25,5
       CurrentColorB = 0 - (-12,8) = 12,8

Now that this current jump have been determined, and the new color set, we wait for the delay that have been set by Fade Speed. When that have been done, we do it again, however now the Previous Color values have changed:

       ColorJumpR = (0 - 0) * 0,10 = 0
       ColorJumpG = (25,5 - 255) * 0,10 = -22,95
       ColorJumpB = (12,8 - 128) * 0,10 = -11,52
       CurrentColorR = 0 - 0 = 0
       CurrentColorG = 25,5 - (-22,95) = 48,45
       CurrentColorB = 12,8 - (-11,52) = 24,32

As you can see, the jump made for each time, will get smaller and smaller. This is done until all the Current Color values are equal to the New Color values. 

### Brightness

The brightness level is determined from the computer, out of the RGB values. It is determined as follows:

       Brighness = ((NewColorR + NewColorG + NewColorB) / (3 * 255)) * 100

Where the 3 * 255 is the maximum brightness the LEDs can show.
