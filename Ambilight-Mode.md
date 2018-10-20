**_Up to date as of version 1.6_**

### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#overview)
* [Basic settings](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#basic-settings)
* [Auto set offsets](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#autoset-offsets)
* [Gamma setting](https://github.com/kris701/ArduLED/wiki/Ambilight-Mode#gamma-setting)

### Overview

Ambilight is a feature of ArduLED, that allows you to have a strip of LEDs behind your monitor, that mimics the outer colors of your screen.

![Error Loading Image](https://0arqkq.db.files.1drv.com/y4mMbnUUWo3CTqBJMClIv0Tjx3JKjL3vBsPAnKqYzodiUh6hyGWDyBHBEjBlcjd_adebfP8ZAcHHOq60pzQFbu_T0ng3po_jYF48X-4gjwnO80PubrLh9uUmDo1Dklb2S5wJ9lchIWzwBKAhnojOmZ-tjJQYc_GgR4_Mj1YxN_B50Xl8WF_ewhRnhuVlyKmhZRNQHn0ueF_mmiHNhD86ePrhg?psid=1?width=688&height=715&cropmode=none?)

## Basic settings

![Error Loading Image](https://kgwlfg.db.files.1drv.com/y4mnwylsVoAnHTPbLfqgJEw1Rt6sATYJlvXIeKr36tPjgoCCKZyf7JouyRjRa_ie8363NgUIgHoOUAm-0XaProVNKd4aUqL_E6chDNxDOKeQOxFgSICXpodPWPDU2mmuQvbOPCa2oX_hBp0A2wXP-enRDY2qcLE9pKW7_Il_8_nKtjhbvjNfLmZ-iJ8GHbfCNi8bKf1CwAtcllFOaB5f2WcOg?width=1024&height=576&cropmode=none)

The Ambilight works in block sections around the edge of you monitor, these blocks can become visible if you press the **Show/hide Blocks** button. An example could be my own setup, where you can clearly see the white blocks around the edges off the screen. These are the blocks that's being assigned to a set of LEDs. ArduLED will then constantly get the dominant color in that box, and send it over to the Arduino. Be aware, don't use too many LEDs for this, because it's a lot of data to send over to the Arduino all the time, and it can easy flood it with data. The **Minimum refresh rate** should not be set to 0, since its also the time it takes between sending the color data between the sides. **Blocks sample split** is there to tell how big a mesh of samples to take from a box, ex. 25 means every 25 pixels in the X and Y direction. This option is here to make sure that we don't take too long time to calculate the combined color. **Screen ID** is the screen that you want to take color data from. (0 is the virtual screen, 1 and up is individual screens) **Fade Factor** is there to make a more smooth transition in colors. From here on you choose what sides you want to be included, how big the Blocks should be, the distances between then etc.

### Auto set block sizes

ArduLED can automatically set the hight or width of the blocks, according to the amount of LEDs pr block, and the amount of LEDs in the From to ID inputs. Just simply set the series you want, and press the autoset block sizes botton.

### Assume % and Max Variation

These are settings that can improve performance. What it does is, if the assume level is at 50%, then after it have gotten the colors of 50% of a block, it will check if the min and max color values varies more than set in the max variation. If it does not, ArduLED will just assume that the rest of the block will be the same color, and continues to the next block.

### Gamma setting

You can adjust the gamma, so that the colors will look correct. The reason why orange may not seam orange by the first look, that is just because our eyes does not see colors binary, as the LEDs display. This means that a small change in the RGB color code (ex from 0 to 5) will look like a big change, however a change from the top of the RGB values (ex 250 to 255) can be very hard to see.

### Gamma setting

You can adjust the gamma, so that the colors will look correct. The reason why orange may not seam orange by the first look, that is just because our eyes does not see colors binary, as the LEDs display. This means that a small change in the RGB color code (ex from 0 to 5) will look like a big change, however a change from the top of the RGB values (ex 250 to 255) can be very hard to see.

![](https://0arpkq.db.files.1drv.com/y4mN1SlPjFHJ_gbpITB8ZvzTcdsGd9Y6jFFl_5BNsDTqTKI67vcVTcHQXS4r_hHatihiEmdW7QKBpLGK7uXskKcd3AvnkKU-2i8SyRCOylCL4l_kW6FeooIm6RJqzwRS2895P-zv20vm0PZGMU1HBbw8_4RkGme-JqjWDK1Qu5he7xMk4Nu0WVjBOBvGo3H5OcQ6gjqmHdDfOn3anqH1LFfwA?width=350&height=350&cropmode=none)

The colors will generally look good at a gamma value around 2, however it may differ from LED to LED.