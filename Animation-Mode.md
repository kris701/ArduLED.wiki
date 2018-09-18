### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Animation-Mode#overview)
* [Basic Settings](https://github.com/kris701/ArduLED/wiki/Animation-Mode#basic-settings)

### Overview

**_Up to date as of version 1.5.1_**

This mode enables you to design your own animations with your LEDs, which can look really cool, in a setup like this:

![Error Loading Image](https://0qpgtq.db.files.1drv.com/y4mDdHycpSF7l1fD4lRllV5AgJa49ly2tqAfyTo_RmqJLUepP-Y8dWRsEbE8eCLzm4rCpxveS_L_0QW4GYBbqup8tIXTrA4SJhzJX7CY2cTHYU9u8LJGntNBxa-IvQZwZC35LGnlTKU2jkwXmNRupI33-07kbiXtcHswviYRJzeeltPxPAB6OIE2Yjk8VYXfeFrBi08_8lOA9xsVPPVP5Vp1Q/fullspectrumsetupsample.png?psid=1?width=690&height=655&cropmode=none)

![Error Loading Image](https://wv4xmw.db.files.1drv.com/y4mqNqYH30_Adreyl0swlixZ89DFWIbOswPCROuA9b75_4Rofk9rI0aD4eQjijTRH1_-phEHpde3sObmx9rbjIGYkbt_olFC05fS5o40QybxKzIcoyD3rIyjJJX1J_r3975l20Q-KlQkXROqK1RWPORlmq7_RfWOW2Vysnb5al-gaFjQdy2JfpW6t39_7EXgtjxy03Yswjj-JzI7J_y3AJRZg?width=869&height=748&cropmode=none)

### Basic Settings

The main setting of this mode is the **LEDs pr line**, which is the amount of LEDs to have in one line of the animation. There after there is the **From and To Series ID** inputs, which tells where to display the animation between. The **interval** is the time to wait, in ms, between each frame in the animation. Then when you press the **Add a Line** button, a box will appear up in the **Animation Window**. You can now select what color you want with the three RGB sliders, and then you can simply press the boxes to color them. You can also color the entire line with the selected color by marking the checkbox called **Color entire line**. **High Compression** mode is taking the compression method from the Ambilight section, that means that in compression mode, you have 512 colors (9 bit) to do with while without compression mode you have 16.581.375 colors to do with. However, without compression mode, to color just a single LED, it can take up to 11 characters to send, while in compression mode, it can get all the way down to just one character, that's a 11:1 compression ratio, which will improve the APS a lot. That being said, APS is animations pr second, which is how long time it takes to run through the entire animation set. Down in the bottom you can then start, stop, save, load or loop animations. When you start the animation (if the interval is higher than 20 ms for performance) the **Live view** panel will then show a live view of what the LEDs are showing.