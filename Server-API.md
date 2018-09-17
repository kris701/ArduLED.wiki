### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Server-API#overview)
* [Server Settings](https://github.com/kris701/ArduLED/wiki/Server-API#server-settings)
* [Test Program](https://github.com/kris701/ArduLED/wiki/Server-API#test-program)
* [The API Commands](https://github.com/kris701/ArduLED/wiki/Server-API#the-api-commands)

### Overview

**_Up to date as of version 1.5.3_**

A new feature is a server API, so that you can make a program yourself, that can use the features of ArduLED.

### Server Settings

![Error Loading Image](https://nzblbq.db.files.1drv.com/y4mCgW_SZdhjITL1ExiaBtPiSs1DFJE7FoX-OK1Opgukgffnnmndkl6kXq8WpiP7KkLo9bZ3BQO_glf9A5x_OiZQhfLwAVLmGTwvlHU1zHneqeK7hxgmiLzpk9hGCrQtOpZfLxi2td3YrJtkU4rl1SROwm-SaFCzBCljCXKXBbbHM50CVxSvE4yaUjvWjvZl1bfvGAOjWCifMYoNIpfnpxv4A/show.png?width=872&height=619&cropmode=none)

The server settings window is really just a console, where you can start and stop the server. As well as making the server start by it self on startup of ArduLED. The IP address can also be changed if desired, however the default should work in most cases.

### Test Program

With this new API, a test program have been added (under Source Code) where you can manually send commands to ArduLED, just so you can se how it works, and so that you have a sample of how to connect to it in your own program.

![Error Loading Image](https://nzbkbq.db.files.1drv.com/y4mhdKGt_YNuptdob7CfSkQMYRgm0WXQnPz8-IfW99OkNVXiM10eB8uL1ZvtXOdDmR6PBYffolbDlvbMOyDfonrFO2KowJz9_xTCz0lczozr1unjjw0V5vU4aqfR3unKTRBHP0gxzb1TdiGquwcnw5NFml4y7YQay3n-X4mUuv_0KfrwIUuPzBYrcZLS9oZbPjGMyBsR5KEzlcqP3_7l51yZw/testprogramshow.png?width=802&height=447&cropmode=none)

### The API commands

There is a preset number of commands to choose from, wich are listed here:

| Command                                 | Function      |
| --------------------------------------- |:-------------:|
| GETTOTALLEDCOUNT() | Gets the current total LED count in the currently send setup
| GETSERVERNAME() | Gets the name of the server
| FADECOLOR(bool FromZero, int FromID, int ToID, int R, int G, int B, int FadeSpeed, int FadeFactor)      | **bool FromZero:** If the program is to first set the LEDs to RGB code 0 0 0, before sending the desired colors <br> **int FromID:** From what Software ID to start from <br> **int ToID:** To what Software ID to go to <br> **int R:** The color code for Red (0-255) <br> **int G:** The color code for Green (0-255) <br> **int B:** The color code for Blue (0-255) <br> **int FadeSpeed:** The speed in ms it take for each color jump (see the Fade Colors section for more info) <br> **int FadeFactor:** The factor of how hard to make each color jump (the value 10 would be equal to a fade factor of 0.1) (see the Fade Colors section for more info)
| INDIVIDUALCOLOR(int Pin, int ID, int R, int G, int B)      | **int Pin:** The Pin on your Arduino that the LED string is connected to <br> **int ID:** What Hardware ID to use <br> **int R:** The color code for Red (0-255) <br> **int G:** The color code for Green (0-255) <br> **int B:** The color code for Blue (0-255)
| VISUALIZER(bool StartVisualizer, bool StopVisualizer, string ConfigName)      | **bool StartVisualizer:** Tells to start the visualizer <br> **bool StopVisualizer:** Tells to stop the visualizer <br> **string ConfigName:** The name of the .txt file to use as a visualizer configuration
| GETVISUALIZERCONFIGS() | Gets the name of all the current config files in the visualizer config folder.
| AMBILIGHT(bool StartAmbilight, bool StopAmbilight, bool ShowOrHideBlocks, bool AutosetOffsets, string ConfigName)      | **bool StartAmbilight:** Tells to start the ambilight <br> **bool StopAmbilight:** Tells to stop the ambilight <br> **bool ShowOrHideBlocks:** Shows or hides the blocks is set to true <br> **bool AutosetOffsets:** Autosets offsets <br> **string ConfigName:** The name of the .txt file to use as a ambilight configuration
| GETAMBILIGHTCONFIGS() | Gets the name of all the current config files in the ambilight config folder.
| ANIMATION(bool StartAnimation, bool StopAnimation, bool LoopState, string ConfigName | **bool StartAnimation:** Tells to start the Animation <br> **bool StopAnimation:** Tells to stop the Animation <br> **bool LoopState:** Tells weather to loop the animation or not <br> **string ConfigName:** The name of the .txt file to use as a Animation configuration
| GETANIMATIONCONFIGS() | Gets the name of all the current config files in the animations config folder.
| INSTRUCTIONS(bool StartInstructions, bool StopInstructions, bool LoopState, string ConfigName | **bool StartInstructions:** Tells to start the Instructions <br> **bool StopInstructions:** Tells to stop the Instructions <br> **bool LoopState:** Tells weather to loop the Instructions or not <br> **string ConfigName:** The name of the .txt file to use as a Instructions configuration
| GETINSTRUCTIONSCONFIGS() | Gets the name of all the current config files in the instructions config folder.
| CLICKBUTTON(string ButtonName, int ButtonID)      | **string ButtonName:** What button to press <br> **int ButtonID:** If there are more than one button with this name, then the index can be selected here (however 0 is usually a normal value to use)
| SETTEXTCONTROL(string TextboxName, int TextboxID, string Text)      | **string TextboxName:** What textbox to edit <br> **int TextboxID:** If there are more than one textbox with this name, then the index can be selected here (however 0 is usually a normal value to use) <br> **string Text:** The string to put into the text field
| SETTACKBARCONTROL(string TrackbarName, int TrackbarID, int Value)      | **string TrackbarName:** What trackbar to edit <br> **int TrackbarID:** If there are more than one trackbar with this name, then the index can be selected here (however 0 is usually a normal value to use) <br> **int Value:** What value to set the trackbar to
| SETNUMERICCONTROL(string NumericUpDownName, int NumericUpDownID, int Value)      | **string NumericUpDownName:** What NumericUpDown to edit <br> **int NumericUpDownID:** If there are more than one NumericUpDown with this name, then the index can be selected here (however 0 is usually a normal value to use) <br> **int Value:** What value to set the NumericUpDown to
| SETCOMBOBOXINDEXCONTROL(string ComboBoxName, int ComboBoxID, int Index)      | **string ComboBoxName:** What ComboBox to edit <br> **int ComboBoxID:** If there are more than one ComboBox with this name, then the index can be selected here (however 0 is usually a normal value to use) <br> **int Index:** What index to set the combobox to
| SETCHECKBOXCONTROL(string CheckboxName, int CheckBoxID, int Index)      | **string CheckboxName:** What Checkbox to edit <br> **int CheckBoxID:** If there are more than one Checkbox with this name, then the index can be selected here (however 0 is usually a normal value to use) <br> **int Index:** What index to set the Checkbox to
| GETCOMBOBOXLIST(string CheckboxName, int CheckBoxID)      | **string CheckboxName:** What Checkbox to edit <br> **int CheckBoxID:** If there are more than one Checkbox with this name, then the index can be selected here (however 0 is usually a normal value to use)
| GETTRACKBARVALUE(string TrackbarName, int TrackbarNameID)      | **string TrackbarName:** What Trackbar to edit <br> **int TrackbarID:** If there are more than one Trackbar with this name, then the index can be selected here (however 0 is usually a normal value to use)
| GETCHECKBOXSTATE(string CheckBoxName, int CheckBoxNameID)      | **string CheckBoxName:** What CheckBox to edit <br> **int CheckBoxID:** If there are more than one CheckBox with this name, then the index can be selected here (however 0 is usually a normal value to use)

As well as some return codes (These are by default commented out, can be found under ServerAPISection.cs):

| Return code  | Function                       |
| ------------ |:------------------------------:|
| G            | Good, input, executing command |
| U            | Unknown command                |
| B            | Error in input                 |




