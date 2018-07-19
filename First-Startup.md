The first thing you will see as you start ArduLED, is a loading screen like this one:

![](https://vnvvqq.db.files.1drv.com/y4mxhjdSGGY-cRCyQyMhgWBFN8vxiUSJa6lgnonevluT5riVpswoaBPi7VaAHu0lHgxAmEFy46fOFj78bhdX_z9WFhQFccWGynyQGViz2zOqi6ogMMxrF173_13o2dqGXyRJ-hnpOFxrlhEzUmK5GUvoKdn4rulb7ZhamatfOuqHvbCDUsMkl0bp6LSqaJaGGTWmjA7BH4tLfzHFFzL9Xma1A/loadingscreengif.gif?psid=1)

When it fades away, after it have loaded the porgram, a little box will appear up in the right corner of your screen:

![](https://vtvktg.db.files.1drv.com/y4m3nYvS1mX0ScRl1w9pE-mZs3JHcf5HjRbwtSPdjrJffHYboQk0JfYf-_qicR3P9p0K2PeWv1eI-tMqlbbr_Kpc3mLlVyoSaE6HFy6kEE0WLiONab-OUIpUlEROPLPUXOB6vjQn84LtQZeeC3XNZMCIBzKjIDGyXEVfGAGM0Cai4SvBopmwFlTudXwpzB7ncivEtGTYvnS0hkkJr_Z5Q0R7w/menubuttonshow.gif?psid=1)

This is the main menu button for the program. Press the button, and you are met with this screen:

![](https://v0qpzq.db.files.1drv.com/y4m5b8JubVt2vgvUeKIF1tqPu8kW3nmDMwMD_2xcZEGbs11DI2GkbVi_3v7pGspxWsrmJlELFAKGKYOXw6MUVFOUZuV-yrZ3JyL4hdePrUjJPrsnnfsGggbJCAK6O6ReAVJtKIK9ossyFwmmjJ6TZo8vWXgN7puV02J-IDVWxXxxmuhAbL6YeeTTcVBY1OAS7QRJSxbHHeXa06JCxWAT_y7Gg/menusample.PNG?psid=1)

Here the first thing you should do, is connect to the COM port, that your Arduino is on. After you have pressed connect, a configuration screen will pop up after the PC have recived a signal from the Arduino:

![](https://vnvrqq.db.files.1drv.com/y4m07kndWHiXMO-_acuSV3kN5pixoAnxD7ogHa19K4ILSqlaZnnUB5jMhv6CaPVY2VhPr6Hq9uF1TkjZG68jBApseYTPTmSJlE2ZdVfHN9qBPumUCOoJBZl_kNRRIkuYTp6h3zO4mAcW4uzZ0ofyFptsl4dsPEwKsHBJajpDs_F9HtCkTP79ng3MeWbsvN1BrOu5AS6a-vAc0mxacq2OVXOOw/dragpanelsgif.gif?download&psid=1)
(_This is a sample of my own setup for my to monitors_)

Now comes the part, where you have to configure your LED setup. You can select some diffrent options, **X** and **Y** how many LEDs that the strip have. As an example, if you want a horisontal strip of 10 LEDs, you should put in X = 10 and Y = 1. The **Invert X** and *'Invert Y** just inverts the direction of wich the hardware ID starts from. Then there is the **From ID** option, this is the hardware ID of the pixel. As an example, in my setup, i have three boxes thats on the same strip, this means that i have to set the seccond box, to start from id 11, since thats where the first box's hardware ID ends. Then comes **Pin** this is a value between 0 and 7, that tells wich pin the strip is physically set to. In my setup, i use pin 2 and 3 of an Arduino Nano. Then comes **Pixel Type** and **Bitstream**. These to options should generally just be the default, with some exeptions (https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-use). On the boxes are there to numbers pr LED, its hardware ID (the top one) and its number in the series (the buttom one). The series ID can be changed, to alter the direction the LED's work, in as an example the visualizer. It can be seen in my own setup, that i inverted the direction of the series, to make sure that the visualizer follows around my to monitors.
When all these options are good, you can press Add Strip, this will generate a box, on the panel, you can move this box arround, by draging it in the sides. You can also move the entire field of panels, by dragging the brighter backpanel. When you have your setup all done and dandy, it would be a smart idear to save it, since you are most likely going to need it again. When you save a setup, it also makes a autosave, wich the program will automatically load next time it starts. Now you can press the send setup, and wait for the transfer to finish. If you check the **Auto send current setup next time** checkbox, a little progressbar will appear next time you start the program that shows the transfer state.
When the transfer state is complete, and if you configures your setup correctly, all the LEDs should light up, in the series given. Then the program will switch over to **Fade Colors** mode, wich is located in the main menu panel. From here you can send a command to the Arduino, regarding what color it should fade over to, as well as the delay between fade steps, and the factor to fade with.

To make it easier to setup a series, you can check the **Click to setup series ID checkbox**, where you can set the series by clicking on a box. This can be seen here:

![](https://vtvrtg.db.files.1drv.com/y4m0vlrohleQjD1DY-LrCYCBnQZATlHG2oREsWOSLa5L2pODytIbsq5_JbZ6RZ_pA-nctvS5ew2RRcsiES0SXPr_YGJO2uJ86cJsAb9y9azvCtr_YmwtvObphSOQEOExbzEGIRHXB4wE0LqOocA_x6POPOT7Umm-WMF9K_79wTA8ygwweGgS188rbSHZu8P06fpjvpIyZHaUuah9A5t4KmyzA/clicktosetseries.gif?psid=1)

The program also allows the as many of the same "software ID" on different hardware ID´s, this means that you can create strips that light up simultaneously or one strip with one centre where the light starts, instead of the leds starting from the end. This is demonstrated on the picture below:

![](https://x0o90a.db.files.1drv.com/y4mXJeaFVxak1ybWvizD32RB5UrUmic2iOVJ14M1S_sqppxMx8gf8cMuhzm2nS24dCV9_b3P6RGUrnlXgA8BPjZ_JQzw-knnNIhIXWvyc8mT44YqKSVNjZ918eOMHQiCNxJg11IPMj-MAlpXFqWXSX4ttS3wiWqp-4adx4HjzLY2hLVSdufpnekepaaeGOcaQvXtWdlvcNrLUUwpSIIi2BYhg/wikimultipleled.png?psid=1)

For best performance, it is recomended to define individual strips for each part that contains a multiple "software ID", as shown on the picture above. This can make a wonderful setup, like this one:

![](https://vnvbqq.db.files.1drv.com/y4mwMKcnvUpncoS9k6ob-G-BwyU-waH6Vr4DtbL3kzZF67uVVG5j89YFAVc6fsjYEUOXNc3w9HDYUdYuVUSxduDjro0fbhM8blqFNI6u19HcMkORg6wjuqVxA_gj25dSbDBtgKvgq7rjMG28o5ZxUMWmEAtHoNfs9cRlzn-sfngIa-QycoqWlLftQSLjeAml1sX2NlbcaO0VDrqS6ARWqeXKA/sampletwo.gif?psid=1)