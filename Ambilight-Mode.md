### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#overview)
* [Basic settings](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#basic-settings)
* [Auto set offsets](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#autoset-offsets)
* [Gamma setting](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#gamma-setting)

### Overview

Ambilight is a feature of ArduLED, that allows you to have a strip of LEDs behind your monitor, that mimics the outer colors of your screen.

![](https://0arqkq.db.files.1drv.com/y4mClr5g2t87AaCl3qqzkXnAMgUUK5JsVwtjrvp4N350iPeNAi8REgWRTJpJxPhFNA7b6XYUbV4_l1cVCsYT02rkeu5IP0InnZiPY1T84afNx_ATIva-Ma-kcePf0tlbBT0TEluD-MMPLvur307KAkean_rda1VdkIARzUIgZ1L7wBRoelm_y69gmf4ks7kPV7U2YT-ZDVZGKrmdFzvRCuugA?width=693&height=690&cropmode=none)

## Basic settings

![](https://16pebg.db.files.1drv.com/y4mO6Z44BHRMf83mSRXWFC2rg3NTU_s_U3JzTy6Zmv-mEw9NahuaoqqCkNMp_S1rF5P9apAPRwhFCJpnnM4hVM7S8fanC7dwSMhd7cQQrWvHHDhrkEJ28wMk6n4Sd1ISeYsJPIxQZizf8L9PAmkMEYQf9S-vVerpq0ag8iOdZWxQ_1E4UDAkwtM-c0UUJKBzGjJCaFuzzjJdgAr2HZiHwLqkA?width=960&height=540&cropmode=none)

The Ambilight works in block sections around the edge of you monitor, these blocks can become visible if you press the **Show/hide Blocks** button. An example could be my own setup, where you can clearly see the white blocks around the edges off the screen. These are the blocks that's being assigned to a set of LEDs. ArduLED will then constantly get the dominant color in that box, and send it over to the Arduino. Be aware, don't use too many LEDs for this, because it's a lot of data to send over to the Arduino all the time, and it can easy flood it with data. The **Minimum refresh rate** should not be set to 0, since its also the time it takes between sending the color data between the sides. **Blocks sample split** is there to tell how big a mesh of samples to take from a box, ex. 25 means every 25 pixels in the X and Y direction. This option is here to make sure that we don't take too long time to calculate the combined color. **Screen ID** is the screen that you want to take color data from. **Fade Factor** is there to make a more smooth transition in colors. From here on you choose what sides you want to be included, how big the Blocks should be, the distances between then etc.

### Auto set offsets

ArduLED can automatically set the offsets towards the middle of the screen, this is useful in movies, where there can be black bars in the top and bottom. It simply homes in on the first pixel that's not black (as the bars) and sets the offset to that.

### Gamma setting

You can adjust the gamma, so that the colors will look correct. The reason why orange may not seam orange by the first look, that is just because our eyes does not see colors binary, as the LEDs display. This means that a small change in the RGB color code (ex from 0 to 5) will look like a big change, however a change from the top of the RGB values (ex 250 to 255) can be very hard to see.

![](https://0arpkq.db.files.1drv.com/y4mN1SlPjFHJ_gbpITB8ZvzTcdsGd9Y6jFFl_5BNsDTqTKI67vcVTcHQXS4r_hHatihiEmdW7QKBpLGK7uXskKcd3AvnkKU-2i8SyRCOylCL4l_kW6FeooIm6RJqzwRS2895P-zv20vm0PZGMU1HBbw8_4RkGme-JqjWDK1Qu5he7xMk4Nu0WVjBOBvGo3H5OcQ6gjqmHdDfOn3anqH1LFfwA?width=350&height=350&cropmode=none)

The colors will generally look good at a gamma value around 2, however it may differ from LED to LED.