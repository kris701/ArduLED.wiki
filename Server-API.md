**_Up to date as of version 1.6_**

### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/Server-API#overview)
* [Server API Commands](https://github.com/kris701/ArduLED/wiki/Server-API#server-api-commands)
* [Server Return Codes](https://github.com/kris701/ArduLED/wiki/Server-API#server-return-codes)

### Overview

Here is a full list of all the server API commands.
for arduled to understand the command every command should end with $. For example: client.print(GETTOTALLEDCOUNT() + "$")


### Server API commands

There is a preset number of commands to choose from, which are listed here:

**Misc Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [GETTOTALLEDCOUNT Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETTOTALLEDCOUNT())    | Gets the current total LED count in the currently send setup
| [GETSERVERNAME Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETSERVERNAME())          | Gets the name of the server

**Fade Colors Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [FADECOLOR Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-FADECOLOR-Method)             | This command can be used to make the LEDs fade.

**Individual LED Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [INDIVIDUALCOLOR Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-INDIVIDUALCOLOR-Method) | This command can be used to set the color of individual LEDs.

**Visualizer Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [VISUALIZER Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-VISUALIZER-Method)           | This command can be used to start, stop and configure the visualizer.
| [GETVISUALIZERCONFIGS Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETVISUALIZERCONFIGS-Method) | This command can be used to get the names of saved config files for the visualizer.


**Ambilight Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [AMBILIGHT Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-AMBILIGHT-Method)             | This command can be used for limited control over the ambilight section.
| [GETAMBILIGHTCONFIGS Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETAMBILIGHTCONFIGS-Method) | This command can be used to get the filenames of saved config files for the Ambilight section.

**Animations Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [ANIMATION Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-ANIMATION-Method)             | This command can be used for limited control over the animations section.
| [GETANIMATIONCONFIGS Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETANIMATIONCONFIGS-Method) | This command can be used to get the filenames of config files for the animations section.

**Instructions Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [INSTRUCTIONS Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-INSTRUCTIONS-Method)       | This command can be used for limited control over the instructions section.
| [GETINSTRUCTIONSCONFIGS Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETINSTRUCTIONSCONFIGS-Method) | This command can be used to get the names of saved config files for the instructions section.

**Control Interaction Commands**

| Command                                                                                              |   Function    |
| ---------------------------------------------------------------------------------------------------- |:-------------:|
| [CLICKBUTTON Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-CLICKBUTTON-Method)         | This command can be used to press a button in ArduLED.
| [SETTEXTCONTROL Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-SETTEXTCONTROL-Method)   | This command can be used to set the text of a textbox in ArduLED.
| [SETTACKBARCONTROL Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-SETTACKBARCONTROL-Method) | This command can be used to set the value of a trackbar control in ArduLED.
| [SETNUMERICCONTROL Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-SETNUMERICCONTROL-Method) | This command can be used to set the value of a numericupdown control in ArduLED.
| [SETCOMBOBOXINDEXCONTROL Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-SETCOMBOBOXINDEXCONTROL-Method) | This command can be used to set the index of a combobox control in ArduLED.
| [SETCHECKBOXCONTROL Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-SETCHECKBOXCONTROL-Method) | This command can be used to set the state of a checkbox
| [GETCOMBOBOXLIST Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETCOMBOBOXLIST-Method) | This command can be used to get the list of items in a combobox control in ArduLED.
| [GETTRACKBARVALUE Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETTRACKBARVALUE-Method) | This command can be used to get the value of a trackbar in ArduLED.
| [GETCHECKBOXSTATE Method](https://github.com/kris701/ArduLED/wiki/(ServerAPI)-GETCHECKBOXSTATE-Method) | This command can be used to get the state of a checkbox in ArduLED.

All the return values are in a string format, since its being transmitted on a char basis. This means that you would have to parse the actural value yourself.

### Server Return Codes

As well as some return codes (These are by default commented out, can be found under ServerAPISection.cs):

| Return code  | Function                       |
| ------------ |:------------------------------:|
|      G       | Good, input, executing command |
|      U       | Unknown command                |
|      B       | Error in input                 |