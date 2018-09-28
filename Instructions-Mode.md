### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Instructions-Mode#overview)
* [Adding Items](https://github.com/kris701/ArduLED/wiki/Instructions-Mode#adding-items)
* [Moving and removing instructions](https://github.com/kris701/ArduLED/wiki/Instructions-Mode#moving-and-removing-instructions)
* [Making it run](https://github.com/kris701/ArduLED/wiki/Instructions-Mode#making-it-run)
* [Saving and loading](https://github.com/kris701/ArduLED/wiki/Instructions-Mode#saving-and-loading)

### Overview

**_Up to date as of version 1.6_**

In this mode, you can make a set of instructions for the LEDs to be run in the background. 

![](https://vnvxqq.db.files.1drv.com/y4myZHhXU-8VcDnkHQ3XfDVO_jaTW8fBVv24ym7kzxGVUNORwoC3-w887-IfJ5Oiuvpd_ZYgkLrgvuJXKhrZvsC1zc7ckrK7JoppFmqS4F0O_Vq0tyzGJvYXF_Q_rgVeqP4yCZIeL14zHdFbwOFC6nasN3IQ2QJk1kIgknHKW6OJoen4qqc0Llu5RrP8IH1-5DwW9E69nNl0VHoV9QxdJp01w?psid=1?width=600&height=539&cropmode=none)

### Adding Items

The box down in the left corner, shows the different items that can be added. If you click on them, the box right of it, will display the settings that can be made for the item. As an example, fade colors settings are the same as from the menu. When you have some settings you like, you can press the **Add button**, and a panel with that instruction will appear, as well as the info related to that instruction. For fade colors, a instruction could look like this:

     Fade Colors : 0 : -1 : 255 : 0 : 0 : 10 : 0,1

This means that it is the instruction Fade Colors, from LED ID 0, to the last LED, the red value is 255, the green is 0, the blue is 0, the fade speed is 10 ms and the fade factor is 0,1.

### Moving and removing instructions

You can move, or remove instructions, by using the **up and down arrows** to the right of the box, and remove by pressing the **X button** of the box.

### Making it run

To start the series of instructions, press the **start button** down next to the add items panel. You can also make it run in a loop, by checking the **checkbox called loop**. If you want to stop the loop, you can either unchecked the loop checkbox, to let it run the series done and then stop. You can also force it to stop, by pressing the **stop button**, which the just stops the loop.

### Saving and loading

In the bottom, you can see two buttons, **save instructions** and **load instructions**. They are kinda self-explanatory, and is used to save and load a series of instructions. When you save an instruction set, the program will also automatically make a auto load file, which the program will load automatically at startup.