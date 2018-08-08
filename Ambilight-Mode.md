Ambilight is a feature of ArduLED, that allows you to have a strip of LEDs behind your monitor, that mimics the outer colors of you screen.

![]
(https://1qpzbg.db.files.1drv.com/y4pP148X2MbIneFDYJQj263dKhKTjtqh8Hnydj6FKHTO7emPiS6Pr6Yzr9LyzpTZbWF_jG-yE152yrm_1Ux5-8QcP2XlSqlpLwvWeRwcCXWKrddnMFUJl3eVO2I6nJY-GdvkDRtYAMaMVX7Kak-fztdcL71hnmS-LN5oG_ozZ2Wi60cjWWQu8OxJgX3N2dE9Xl7Pzj8aNk8BqOSFRe2R28zrw/ambilightshow.gif)

## Basic settings

![](https://16pebg.db.files.1drv.com/y4patYhbUqFn59-vXYd4JadZo4YE-Y3-kHZHZRfIdnRxiljkN8YLI5NNnI6KUkQpKHtQ2YlhpEyx5pF2CMexmfhTOoFYtqyXvEPH8WMsekF76GbIdHo4R5Q6Ht7TV5hNODqpisj6H7OovTuFBOCc-4x9jqBCzDqg555uyklc-IeVayE-Nln1_UDD9Q94YBxJoq-xcNb1py1LT9ztgNRBUKH5A/blocks.png?psid=1)

The Ambilight works in block sections arround the edge os you monitor, these blocks can become visable if you press the **Show/hide Blocks** button. An example could be my own setup, where you can clearly see the white blocks arround the edges off the screen. These are the blocks thats being assigned to a set of LEDs. ArduLED will then constantly get the dominant color in that box, and send it over to the Arduino. Be aware, dont use too many LEDs for this, because its a lot of data to send over to the Arduino all the time, and it can easy flod it with data. The **Minimum refresh rate** should not be set to 0, since its also the time it takes between sending the color data between the sides. **Blocks sample split** is there to tell how big a mesh of samples to take from a box, eg. 25 means every 25 pixels in the X and Y dirrection. This option is here to make sure that we dont take too long time to calculate the combined color. **Screen ID** is the screen that you want to take color data from. **Fade Factor** is there to make a more smooth transision in colors. 