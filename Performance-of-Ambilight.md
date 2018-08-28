### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Performance-of-Ambilight#overview)
* [Maximize FPS](https://github.com/kris701/ArduLED/wiki/Performance-of-Ambilight#maximize-fps)

### Overview

_Up to date as of version 1.3.3 - Testet with an Arduino Nano_

**On this page, the limits of what the Ambilight can do will be testet, these tests may change over time, as more optimizations gets included!**

## Maximize FPS

A table of performance can be made:

| LEDs pr block | LEDs | Sample Split | Left | Top | Right | Bottom | FPS (Static)[1] | FPS (Video)[2] |
|---------------|:----:|:------------:|:----:|:---:|:-----:|:------:|:---------------:|:--------------:|
|1(On all sides)|  47  |      10      | Yes  | Yes | Yes   |   No   |        19       |       14       |
|1(On all sides)|  47  |      25      | Yes  | Yes | Yes   |   No   |        21       |       15       |
|1(On all sides)|  47  |      50      | Yes  | Yes | Yes   |   No   |        21       |       16       |
|2(On all sides)|  47  |      10      | Yes  | Yes | Yes   |   No   |        21       |       16       |
|2(On all sides)|  47  |      25      | Yes  | Yes | Yes   |   No   |        21       |       16       |
|2(On all sides)|  47  |      50      | Yes  | Yes | Yes   |   No   |        21       |       17       |
| 1             |  47  |      10      | Yes  | No  |  No   |   No   |        61       |       34       |
| 1             |  47  |      25      | Yes  | No  |  No   |   No   |        62       |       37       |
| 1             |  47  |      50      | Yes  | No  |  No   |   No   |        62       |       40       |
| 1             |  47  |      10      |  No  | Yes |  No   |   No   |        54       |       30       |
| 1             |  47  |      25      |  No  | Yes |  No   |   No   |        59       |       31       |
| 1             |  47  |      50      |  No  | Yes |  No   |   No   |        60       |       33       |

As it is seen, it is not possable to go much higher than 20 FPS, if you want all the sides.

[1]: Just showing desktop, with nothing moving

[2]: A youtube video running at fullscreen full HD and 60 FPS