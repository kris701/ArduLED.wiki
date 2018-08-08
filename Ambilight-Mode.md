Ambilight is a feature of ArduLED, that allows you to have a strip of LEDs behind your monitor, that mimics the outer colors of you screen.

![](https://1qpzbg.db.files.1drv.com/y4mSAAeDtVQXCKK2dqQyodIaJZ-ZjVRIbiAvZszo1RAf4Lv5S4d2ZqcxiAIMVmU9K0GGSvyFjCYAYm44kPeruAtassX4xPoAF5h18wcriA1yF6aRYWpiFz5lDtZXXLiFeho2i2ZVujKdf9SrfKxgBSBNZZL6X9QwaUuKoCLVw-b3Nkq5QVgJkDWYQhUOt_TRyhb95SnECItQvP9oe93TJ13Ew?width=600&height=598&cropmode=none)

## Basic settings

![](https://16pebg.db.files.1drv.com/y4mO6Z44BHRMf83mSRXWFC2rg3NTU_s_U3JzTy6Zmv-mEw9NahuaoqqCkNMp_S1rF5P9apAPRwhFCJpnnM4hVM7S8fanC7dwSMhd7cQQrWvHHDhrkEJ28wMk6n4Sd1ISeYsJPIxQZizf8L9PAmkMEYQf9S-vVerpq0ag8iOdZWxQ_1E4UDAkwtM-c0UUJKBzGjJCaFuzzjJdgAr2HZiHwLqkA?width=960&height=540&cropmode=none)

The Ambilight works in block sections arround the edge os you monitor, these blocks can become visable if you press the **Show/hide Blocks** button. An example could be my own setup, where you can clearly see the white blocks arround the edges off the screen. These are the blocks thats being assigned to a set of LEDs. ArduLED will then constantly get the dominant color in that box, and send it over to the Arduino. Be aware, dont use too many LEDs for this, because its a lot of data to send over to the Arduino all the time, and it can easy flod it with data. The **Minimum refresh rate** should not be set to 0, since its also the time it takes between sending the color data between the sides. **Blocks sample split** is there to tell how big a mesh of samples to take from a box, eg. 25 means every 25 pixels in the X and Y dirrection. This option is here to make sure that we dont take too long time to calculate the combined color. **Screen ID** is the screen that you want to take color data from. **Fade Factor** is there to make a more smooth transision in colors. From here on you choose what sides you want to be included, how big the Blocks should be, the distances between then etc.

###Autosett offsets

ArduLED can automatically set the offsets towards the middle of the screen, this is usefull in movies, where there can be black bars in the top and bottom. It simply homes in on the first pixel thats not black (as the bars) and sets the offset to that.