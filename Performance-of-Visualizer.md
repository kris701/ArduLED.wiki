**_Up to date as of version 1.3.3_**

### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#overview)
* [LEDs vs RPS](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#leds-vs-rps)
 * [Beat](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#beat)
 * [Spectrum Beat](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#spectrum-beat)
 * [Spectrum Wave](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#spectrum-wave)
 * [Beat Wave](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#beat-wave)
 * ["Beat Wave" Beat](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#beat-wave-beat)
 * [Full Spectrum](https://github.com/kris701/ArduLED/wiki/Performance-of-Visualizer#full-spectrum)

### Overview

_Tested with an Arduino Nano at 1M Baud rate_

**On this page, the limits of what the Visualizer can do will be tested, these tests may change over time, as more optimizations gets included!**

## LEDs vs RPS

Here is the best and the worst values taken into place, that means that the size of data being sent is a constant (ex. 255;255;255 for the worst and 0;0;0 for the best). Where green is the best value, and red is the worst.

### Beat

The first thing that would be interesting to look at, is how the RPS (Refreshments pr Second) scales with the amount of LEDs that you have. This can be tested on my own setup, where i change what ranges the visualizer needs to update to and from.
First we take a look on the visualization mode Beat, where the numbers are as follows:

![Error Loading Image](https://odaxyw.db.files.1drv.com/y4mmiYSaBcuCN4LbqDpfMGwhSr8hQ8H2wpx_FytxecyCq2u20eoHLPAe47xl07XvCS3ew6nTRnYHa8H7Fg0dAxZmMPnK7l-ZQkjAg6rdvTEO8C1wUe2EJc7c0Bznpi6J-vGipUb-QX8cLTh_GXDZe7r0o8nZKlCN_FY-GGobJTyCFRQkp1eZUuAD2-So7VMtBW3yhZSlhzSpGvZABqzl26G-A?width=524&height=373&cropmode=none)

_(Where x = LEDs and Y = RPS)_

And with follow lines for best and worst in each end:

![Error Loading Image](https://odayyw.db.files.1drv.com/y4mKYVerExkYDrgxONk4_j8KIPivY9pyG7c1uZFVM9vaJYXcafVUwjKNK5IhxOIlSlUObSTxBq7-eDce5njwdaWsySzPEsZ4u2pbuFMoVMNtIc4erWUbMCbc97XJEdLZUmamSiXOotEBOnPe5Z8BOl2qvWn3uoe8pIrsNaMwTP17F1XYo_q_NnY4Mf2j6Qe6XwMu0X9oQnqhxKGYg_Go-UAbw?width=532&height=383&cropmode=none)

The first thing that comes to mind is that you can see there are some big drops, that's when i change pin ID, where i have a LED strip on pin 2, 3, 4 and 5. The next thing you might see is that sometimes the worst value, is better than the best value, the reason for this is that Beat in itself does not transfer that many data (only a value between 0 and 100), so there can be a large difference between best and worst in this mode. That being said, we can take a look at the RPS/LED drop from the start, to the end. Where the first strip gets:

     -0,9 RPS pr LED in best, and -0,83 RPS pr LED in worst

While the other end, with the last strip gets:

     -0,06 RPS pr LED in best, and -0,26 RPS pr LED in worst.

In conclusion to that, there is not much difference between the best value, and the worst value in this mode, however if you are aiming for great performance, then get your entire strip on one pin, instead of mine, where i use four different once.

### Spectrum Beat

Spectrum beat is a bit different, since the RPS highly depends on what data is being sent. So the performance of the spectrum beat can wiggle a lot. That being said, we can still get an approximate like before:

![Error Loading Image](https://nza3yw.db.files.1drv.com/y4mndeDtVW71DbezNEHq5qhVag25Xc68g1g2IZzBrfJ0tW-LpRpcHuVRqjKuC58d4qdSXEqcSfMqUBs41si6zZhKwJ2_bnrcSGK2dPMwkSAtcHwWJOzB-5Pe8kmaKnkZ4Kqm1rWOB2SHnDH_qdWFeYzhc1inw37QhDeM4FkYwtPKPMCo89g8HIzF5aa60sSNnuV3Q42H2Mxc9pl4n-wXe5KsA?width=597&height=464&cropmode=none)

And with follow lines for best and worst in each end:

![Error Loading Image](https://odawyw.db.files.1drv.com/y4m95w1_IZxwYBYCLDAZ5PlVEZHua91cDYzCLFN4djxAvfjqT24JjkQCnF_EQltoWC7Rq0YA1_ZxVEgpATE4MSjiuzMgPWji6fE06NsqD_EBJKllljfBxxdkVTLNa-mftQc8aOk8LARgGdHV97gHGViNzwBWkAAnKSfPueSsuOK8eTQv6iuxNFPMl3AW8KJnS8BcG5Z9lFzLi-ioNpQZV9hog?width=607&height=478&cropmode=none)

This time it is different, there is no significant drop between pins, and the RPS is surprisingly binary. To underscore that, we can again look at the RPS drop pr LED:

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

     -0,06 RPS pr LED at best, and — 0,2 RPS pr LED at worst

So we see the RPS stabilize towards the end.

### Beat Wave

This one is much like Spectrum Wave, since they use the same functions, its RPS over LED graph looks like this:

![Error Loading Image](https://nza7yw.db.files.1drv.com/y4mqF-T2DUt_ZRTO-3j0K5RbMgGlTp-Q3HJrQBrI5IfqhrEBpg02yLUB4V4ckm5bgeYTFIAGOsXed-hcz3cjj3q_rqFI_EqrdgTDoX_IbDId8DKCE9lrt9F_z-3-wpLQNUbW8xMkiIr3LidV8nS6_ohKnhDyF3y-Lh8RbBNHySY_lNL6lsa_f2jhqLmNnfRj9gLfizAIehqUrFf5QcpLw9CyA?width=672&height=510&cropmode=none)

And with follow lines for best and worst in each end:

![Error Loading Image](https://oda1yw.db.files.1drv.com/y4mYEE7Ujml70ga2eWiezQVRye6pUjIRns5UnSKi-rKuXcigiU_Cuz2TEbk8M56WwWQDgsodPPXpi-dCvuvY1NFBso7zlBEhlP1bc4kj58laHX46pnoR0PGxYN9zFBfElHsu_4rUCwho4NS8iZBKNO7-R5MHKdRRl8aBo3DmszheIUbiKc02H0lW6Y0eiNl4UpxxO2koAJtb1i4di9u_7WPCQ?width=702&height=550&cropmode=none)

Here we see a large drop in RPS / LED in the start, however it stabilizes at the end, which gives us a RPS/LED at:

     -0.87 RPS pr LED at best, and -1.53 RPS pr LED at worst

in the start and at the end:

     -0.06 RPS pr LED at best, -0.02 RPS pr LED at worst

As said this is much like the previous Wave style, so not much to say here.

### "Beat Wave" Beat

This one is much like the Spectrum Beat, however it's using the Wave Beat values instead, the RPS/LED graph looks as follows:

![Error Loading Image](https://ozayyw.db.files.1drv.com/y4mrSHdgsJdN4owx1FOZWkKbQH97EYVUPDq5HuIcuBA8l1sVVW5QS9SXMu5eRHNWCuoHxm9r9B0gTcC3kXnnUnwZKg3xqTGt108I_YTO9hcLQLF5MpeO7ubciqRUl7xXeMpUg8bZdXfTT2PZ6ydIQZG4R22V22quwofj9seDecdBVtAPJShli4dqoA4vxaAvEC21NhAqwTIiDblzS7vC8LCvA?width=517&height=419&cropmode=none)

And with follow lines for best and worst in each end:

![Error Loading Image](https://ozaxyw.db.files.1drv.com/y4mMIGzSOPXrUrL8y7sAtzfK5EcKun36vWVM8_65a5GLmGEWPTqTL3me4y_LpNgsw7YQAP4UPPLOniQD_K983WK6-OljPMJv2YJOjrbCUoBbLzIpGtXNniN_cNtxyytR6xOPERaWtzY7nR4PjtsvYCSsdZ_nGQ2cT5jNE0cZZ5G65IurCHYxXwDXbwn0etBNXD2OOnuvQZLr7URuTSIxJcNjA?width=527&height=420&cropmode=none)

Where we see somewhat the same as with Spectrum Beat, the RPS drop pr LED is as follows:

     0.03 RPS pr LED at best, and -0,13 RPS pr LED at worst

at the start, and at the end:

     0,16 RPS pr LED at best, and -0.08 RPS pr LED at worst

The reason for why some of the values are positive is that there's really not much difference from the values in the first place.

### Full Spectrum

The full spectrum mode is also different in that the data size to transfer does not change that much, so there is only a little difference from the best to the worst:

![Error Loading Image](https://oza3yw.db.files.1drv.com/y4m9sfGYX6xIX7EnG4FoLIbHslbsb7cg7gO3XkvQ7a1EoexKXsq6OpWqtffQT72nrHH_NWs5i3Xhr3b9tKCflxTtvsAMaCH487RytHWHubPATKxUifFIrAanqaQPJ0cS8LNjjL0j8e26Lp7t2r11TKEXaPws-5ozYVaz9Ic7RjCpIOkrpe_jyapz1_l7Fb2rJ6sN5M3rliIn5o0Bc01mB71fg?width=826&height=490&cropmode=none)

And with follow lines for best and worst in each end:

![Error Loading Image](https://oza2yw.db.files.1drv.com/y4myU6UO7PJYDMzO4k9ByIhYb9Vdu69IP-GhVLufFnYGmwlwcAtAyhv8WkzlRTtyFTP_7yUQjz4-Sf0YI0OM2XbPxlEkPbMyA_SPGPXms0yGk3Ka_tQJSwD_MIw9PluAasENP2I_hkJ_5RAYKkGNs2noP5f1mx1uFwZ0B72BiBTFizVAZiqVWj-Oq_mIxfGJBoL3DNC0hVSpgp_kO5CifeLFQ?width=838&height=529&cropmode=none)

Where we can see the RPS drop pr LED:

     0 RPS pr LED at best, and -1,38 RPS pr LED at worst

With the first section, and with the last section:

     -0,18 RPS pr LED at best, and -0,12 RPS pr LED at worst