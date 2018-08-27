**On this page, the limits of what the Visualizer can do will be testet, these tests may change over time, as more optimizations gets included!**

## LEDs vs RPS

Here is the best and the worst values taken into place, that means that the size of data being sendt is a constant (eg. 255;255;255 for the worst and 0;0;0 for the best). Where green is the best value, and red is the worst.

### Beat

The first thing that would be interesting to look at, is how the RPS (Refresments pr Second) scales with the amount of LEDs that you have. This can be testet on my own setup, where i change what ranges the visualizer needs to update to and from.
First we take a look on the visualization mode Beat, where the numbers are as follows:

![Error Loading Image](https://odaxyw.db.files.1drv.com/y4mmiYSaBcuCN4LbqDpfMGwhSr8hQ8H2wpx_FytxecyCq2u20eoHLPAe47xl07XvCS3ew6nTRnYHa8H7Fg0dAxZmMPnK7l-ZQkjAg6rdvTEO8C1wUe2EJc7c0Bznpi6J-vGipUb-QX8cLTh_GXDZe7r0o8nZKlCN_FY-GGobJTyCFRQkp1eZUuAD2-So7VMtBW3yhZSlhzSpGvZABqzl26G-A?width=524&height=373&cropmode=none)

_(Where x = LEDs and Y = RPS)_

And with follow lines for best and worst in each end:

![Error Loading Image](https://odayyw.db.files.1drv.com/y4mKYVerExkYDrgxONk4_j8KIPivY9pyG7c1uZFVM9vaJYXcafVUwjKNK5IhxOIlSlUObSTxBq7-eDce5njwdaWsySzPEsZ4u2pbuFMoVMNtIc4erWUbMCbc97XJEdLZUmamSiXOotEBOnPe5Z8BOl2qvWn3uoe8pIrsNaMwTP17F1XYo_q_NnY4Mf2j6Qe6XwMu0X9oQnqhxKGYg_Go-UAbw?width=532&height=383&cropmode=none)

The first thing that comes to mind is that you can see there are some big drops, thats when i change pin ID, where i have a LED strip on pin 2, 3, 4 and 5. The next thing you might see is that sometimes the worst value, is better than the best value, the reason for this is that Beat in itself does not transfer that much data (only a value between 0 and 100), so there can be a large diffrence between best and worst in this mode. That being said, we can take a look at the RPS/LED drop from the start, to the end. Where the first strip gets:

-0,9 RPS pr LED in best, and -0,83 RPS pr LED in worst

While the other end, with the last strip gets:

-0,06 RPS pr LED in best, and -0,26 RPS pr LED in worst.

In conclusion to that, there is not much diffrence between the best value, and the worst value in this mode, however if you are aiming for great performance, then get your entire strip on one pin, instead of mine, where i use four diffrent once.

### Spectrum Beat

Spectrum beat is a bit difrent, since the RPS highly depends on what data is being send. So the performance of the spectrum beat can wiggle a lot. That being said, we can still get an approxiamte like before:

![Error Loading Image](https://nza3yw.db.files.1drv.com/y4mndeDtVW71DbezNEHq5qhVag25Xc68g1g2IZzBrfJ0tW-LpRpcHuVRqjKuC58d4qdSXEqcSfMqUBs41si6zZhKwJ2_bnrcSGK2dPMwkSAtcHwWJOzB-5Pe8kmaKnkZ4Kqm1rWOB2SHnDH_qdWFeYzhc1inw37QhDeM4FkYwtPKPMCo89g8HIzF5aa60sSNnuV3Q42H2Mxc9pl4n-wXe5KsA?width=597&height=464&cropmode=none)

And with follow lines for best and worst in each end:

![Error Loading Image](https://odawyw.db.files.1drv.com/y4m95w1_IZxwYBYCLDAZ5PlVEZHua91cDYzCLFN4djxAvfjqT24JjkQCnF_EQltoWC7Rq0YA1_ZxVEgpATE4MSjiuzMgPWji6fE06NsqD_EBJKllljfBxxdkVTLNa-mftQc8aOk8LARgGdHV97gHGViNzwBWkAAnKSfPueSsuOK8eTQv6iuxNFPMl3AW8KJnS8BcG5Z9lFzLi-ioNpQZV9hog?width=607&height=478&cropmode=none)

This time it is diffrent, there is no significant drop between pins, and the RPS is suppriceingly linary. To underscore that, we can again look at the RPS drop pr LED:

-0,23 RPS pr LED at best, and -0,2 RPS pr LED at worst

while at the end we have:

-0 RPS pr LED at best, and -0,08 RPS pr LED at worst

In conclusion, the spectrum beat mode scales very nicely.

### Spectrum Wave

The spectrum wave mode is not like the two before, since now there is a lot more actions the Arduino have to take. So the RPS drop pr LED looks like this:

![Error Loading Image](https://oda3yw.db.files.1drv.com/y4mB04FS85R0o68KnVC1kdoX5MFEayeChRqTSTTZt6zXK_JuIuTTTStQVq9lbUtfAd6wb7MdBFYxY8gljJ6780AOzsBGilqCAijr6BOhxIOygMxilZbONYo9SGnbouwPTxFQ3P_vPCylCoSFTIIFSUISeN2XsoNQ1EUk2hI246WAMc0rDNpuyckl2yi4_nInGHbk0OuUi8cIwMhVNKyEsn0Zw?width=660&height=561&cropmode=none)

And with follow lines for best and worst in each end:

![Error Loading Image](https://oda2yw.db.files.1drv.com/y4m1kyeqml8RPS15HwWhb4JUH_xB0HvXT0HMCxkfkPhB9pFZdyyVGjWmx3UIRMwhmjH2tWck50cqg-ADxPWb0-Ur1kDsnU6zwcAPaklYTB4AQx1L7zrLaTohNt7Bz85Xpj2omDbnDuSf2UryFOVepnal27FYHyN4gE_Ev8S6OYs-i58AruhdYl8JsRRJcO0VUcHMPY9gLu_8atxez_wIi24Ww?width=658&height=570&cropmode=none)

Where we can see a significant drop in the worst values, while the best values are relative stable. The RPS drop pr LED at the start and in the end is as follows:

-0,53 RPS pr LED at best, and -1,7 RPS pr LED at worst

and at the end:

-0,06 RPS pr LED at best, and - 0,2 RPS pr LED at worst

So we see the RPS stabelize towards the end.

### Beat Wave

This one is much like Spectrum Wave, since they use the same functions, its RPS over LED graph looks like this:

![Error Loading Image](https://nza7yw.db.files.1drv.com/y4mY7UAbAmcusfQgvwqC3-Mq9C2zY4sufIlvYPb3uiFW4VXTpjMtSdt_fPz18GN5_3-t0PH9gpFoxGazz5YZvi4gxrjSsiMHMgAWDvHlI4Yt5pFD4tt2t-77QnlpITxOoWr8YLOdNWYzRQzfTbyMkS8T46bTXS8ockq_IR0EEfdnABjefLmHNO1RyZiaLftMsKPB1yXcQq0WfkON_DG3_PmnA?width=567&height=426&cropmode=none)

Here we see a large drop in RPS / LED in the start, however it stableizes at the end, wich gives us a RPS/LED at:

-1.07 RPS pr LED

in the start and at the end:

-0.12 RPS pr LED

As said this is much like the previous Wave style, so not much to say here.

### "Beat Wave" Beat

This one is much like the Spectrum Beat, however its using the Wave Beat values instead, the RPS/LED graph looks as follows:


