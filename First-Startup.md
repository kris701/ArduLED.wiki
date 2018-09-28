**_Up to date as of version 1.6_**

The first thing you will see as you start ArduLED, is a loading screen like this one:

![](https://vnvvqq.db.files.1drv.com/y4mxhjdSGGY-cRCyQyMhgWBFN8vxiUSJa6lgnonevluT5riVpswoaBPi7VaAHu0lHgxAmEFy46fOFj78bhdX_z9WFhQFccWGynyQGViz2zOqi6ogMMxrF173_13o2dqGXyRJ-hnpOFxrlhEzUmK5GUvoKdn4rulb7ZhamatfOuqHvbCDUsMkl0bp6LSqaJaGGTWmjA7BH4tLfzHFFzL9Xma1A/loadingscreengif.gif?psid=1)

When it fades away, after it have loaded the program, a little box will appear up in the right corner of your screen:

![](https://vtvktg.db.files.1drv.com/y4m3nYvS1mX0ScRl1w9pE-mZs3JHcf5HjRbwtSPdjrJffHYboQk0JfYf-_qicR3P9p0K2PeWv1eI-tMqlbbr_Kpc3mLlVyoSaE6HFy6kEE0WLiONab-OUIpUlEROPLPUXOB6vjQn84LtQZeeC3XNZMCIBzKjIDGyXEVfGAGM0Cai4SvBopmwFlTudXwpzB7ncivEtGTYvnS0hkkJr_Z5Q0R7w/menubuttonshow.gif?psid=1)

This is the menu button of the program, if you have not startet it before, it will direct you to the General Settings Section:

![](https://ycoazg.db.files.1drv.com/y4mQDtJZfKmpaV62SSayQx3qshOGg6iJj9KJWQTOt2mVm7wBh7yVZapH-CbRDJOiQTApCPpRpXuiTek0Xjc4r_TqqEotk7yb5C41r1g0OWwAvFPzn39se9FTsbMiK9_wu_hO1h3LTvZ_pIqLEP-QD-5VWWarJRM8l6FDcNWFN0dxKsX2OE0d36Ph2_F6R5d6Rpekm1FHZGaGDPwZOdPOgrTqg?psid=1?width=600&height=478&cropmode=none)

Here the first thing you should do, is connected to the COM port, that your Arduino is on. After you have pressed connect, a configuration screen will pop up after the PC have received a signal from the Arduino:

![](https://kgwkfg.db.files.1drv.com/y4m1OV3E4stdw_WP4JamMxt-O80aitwUg1ZeP79pmfwK_91JNUq8amNBExFH4tF4HbzdjzYP6u5_6uSuI9OhSneWdS96xtX7In4JtUSFRJkXKCuzx4aOYpibg9ro9GI999soWxtS_m0bPOpbTA8AJU98bR11gSxBkaQmG2wkYSgJjOMfML7YVmyemdNpgGjlmwTp_kVdJIhW6TYJ_OvqKP5Vw?psid=1?width=600&height=297&cropmode=none)
<br> _(this is a sample of my own setup)_

Now comes the part, where you have to configure your LED setup. You can select some different options, **X** and **Y** how many LEDs that the strip have. As an example, if you want a horizontal strip of 10 LEDs, you should put in X = 10 and Y = 1. The **Invert X** and *'Invert Y** just inverts the direction of which the hardware ID starts from. Then there is the **From ID** option, this is the hardware ID of the pixel. As an example, in my setup, i have three boxes that's on the same strip, this means that i have to set the second box, to start from id 11, since that's where the first box's hardware ID ends. Then comes **Pin** this is a value between 0 and 7, that tells which pin the strip is physically set to. In my setup, i use pin 2 and 3 of an Arduino Nano. Then comes **Pixel Type** and **Bitstream**. These to options should generally just be the default, with some exceptions (https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-use). On the boxes are there to numbers pr LED, its hardware ID (the top one) and its number in the series (the bottom one). The series ID can be changed, to alter the direction the LED's work, in as an example the visualizer. It can be seen in my own setup, that i inverted the direction of the series, to make sure that the visualizer follows around my to monitors.
When all these options are good, you can press Add Strip, this will generate a box, on the panel, you can move this box around, by dragging it in the sides. You can also move the entire field of panels, by dragging the brighter back panel. When you have your setup all done and dandy, it would be a smart idea to save it, since you are most likely going to need it again. When you save a setup, it also makes a autosave, which the program will automatically load next time it starts. Now you can press the "Send" setup, and wait for the transfer to finish. If you have check the **Auto send current setup next time** checkbox in the General Settings Section, a little progress bar will appear next time you start the program that shows the transfer state.
When the transfer state is complete, and if you configure your setup correctly, all the LEDs should light up, in the series given. Then the program will switch over to **Fade Colors** mode, which is located in the main menu panel. From here you can send a command to the Arduino, regarding what color it should fade over to, as well as the delay between fade steps, and the factor to fade with, and so on.

To make it easier to set up a series, you can check the **Click to set up series ID checkbox**, where you can set the series by clicking on a box. This can be seen here:

![](https://wnw7oq.db.files.1drv.com/y4moBNQYXLVu1CQZ3vuTZ2W7xAvufZHuYGoW8n6ywiuypqRA9RyKl4Z6CoAO9RjlpWlAmYuPHZK6EXq6aCLO6QqTCRGB8wUUSm8QI3ImTLPmnekQY1SanWB6gkDp5uvHqW8lnRHZauS002m0iPFYs75qoFzV054oRUA9c1wC3B3_dveXHMF-lZmPwp0suafUD8JOdjgSxt-EOz6un3vqihkrw?psid=1?width=600&height=462&cropmode=none)