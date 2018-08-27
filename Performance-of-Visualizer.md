**On this page, the limits of what the Visualizer can do will be testet, these tests may change over time, as more optimizations gets included!**

## LEDs vs RPS

### Beat

The first thing that would be interesting to look at, is how the RPS (Refresments pr Second) scales with the amount of LEDs that you have. This can be testet on my own setup, where i change what ranges the visualizer needs to update to and from.
First we take a look on the visualization mode Beat, where the numbers are as follows:

![Error Loading Image](https://nzaxyw.db.files.1drv.com/y4mLEjBX8_swjzXOJVKsKnQQWg3bUdI_W3rykOcMETsLEoNsBLxHq8l9U8l4g1IhP3wpt2_MkAx8D-nGCy2a0RFwDAVd4XyvZ1c1-ndpACW-EC5wYV-dwnFjTenS0fVX6AdkY1JRhvm3jyYpYGj97D6zt4wR8t3MbpZZMo21pCJUslidH1pWiT_Tk2DxEeTIWYlU8Qkm8vD53k2gOOjxcLjRw?width=464&height=369&cropmode=none)

_(Where x = LEDs and Y = RPS)_

It can now be seen that there are some drops four difrent places. These drops are where my LED strips are changing (indicated with the vertical lines) from on Pin to another, where the first one is one pin 3, the next one on pin 4 and so on. The reason for these drops, are that the Arduino now have to spent a lot more time on sending the color signals out to the LEDs. However its interesting to see how the RPS drops between the lines. From looking at the first box, we see a RPS drop of about (assuming its linary):

-0,8 RPS pr LED

Where if we look at the very end we see that number being much lower, at about:

-0,13 RPS pr LED

In conclusion, if you want high performance with beat, i recomment that you put your entire setup on one one pin.

### Spectrum Beat

Spectrum beat is a bit difrent, since the RPS highly depends on what data is being send, since the data of example:

255;255;255

is much larger than:

0;0;0

So the performance of the spectrum beat can wiggle a lot. That being said, we can still get an approxiamte like before:

![Error Loading Image](https://nza3yw.db.files.1drv.com/y4m5NOkQJ60KvjH1IHLOA2P3-LTbj5l1PEcME_ipL2AEZMajTmVpo3lfwyksJAG0ExOOiH9J9P7R6zotMKSaWhoBZgVgvQOKeEmL7ng-BYrrgaFW1FHd0mno0dQ2a5_4zxZQ_ubPexNEq9KoJkA2czE4SRQCSku0QICV81UhEHytON_vj7iDa4U4nWiE6GzmWnaKYOdHowRTEpY-j67lqz9eA?width=500&height=410&cropmode=none)

Same as before with the vertical lines, we can again see a drop, however there is a significant drop after the seccond line. The RPS drop pr LED is as follows (again assuming linary):

-0,33 RPS pr LED

while at the end we have:

-0,22 RPS pr LED

In conclusion, the RPS of this mode can change a lot, so these results are not that conclusive, however it does give an approximate of what to expect.

### Spectrum Wave

