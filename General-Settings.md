### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/General-Settings#overview)
* [Device Settings](https://github.com/kris701/ArduLED/wiki/General-Settings#device-settings)
* [Startup Settings](https://github.com/kris701/ArduLED/wiki/General-Settings#startup-settings)
* [Other Settings](https://github.com/kris701/ArduLED/wiki/General-Settings#other-settings)

### Overview

**_Up to date as of version 1.6_**

In this section you can change some general settings, that does not really fit under any of the other sections:

![Error Loading Image](https://ir5fuq.db.files.1drv.com/y4msxLOywHmnVUD-fEivlv8Hvu6HG2FJ9tDQ-wqi8uT11Lget_WqHu5xe9qAE-OxaKjPSa85_d8s_FeKeFHFCNyi8a68afKDZrwdKD0szRo3c6J5eSDHMbs_e_By1rKkcSaJ6RvEBlh2GgO4i8XMqs0aMrBOKCijVP2SiUm0tvNaBoXZeWSgMRndvzzWAUq2A9sNaUGrA2cvp0ynsEnkFvUqw?width=355&height=527&cropmode=none)

### Device Settings

The device settings are explained in the First Startup section, however here you can set the COM port and the baud rate.

### Startup Settings

Here is a number of settings, starting with the **Auto send default setup next time**, checking this checkbox will make sure that next time that ArduLED starts, it will connect to the Arduino and send the setup by itself. This requires that there is an autosaved setup file, wich are being made when you manually press the send setup button.
Then there is the **Enable Server at Startup** Checkbox, checking it will automatically start the server next time ArduLED starts, this is usefull if you activly use the app.
The **Start at mode** combobox, sets what section to jump to after ArduLED have send the setup. There is also a **Open menu aswell?** checkbox, wich tells if the visual menu should be opened aswell.
Then there are four checkboxes next, telling if the autoloaded savefiles for Animation and Instruction should be startet automatically and if they should be looped. If you have checked both checkboxes, then ArduLED will prioritise the Instructions and not run the Animations.

### Other Settings

Here you find the RGB Color order, this setting is only usfull for people who have problems with what color there should be shown, and what color is being shown. Normally having it set to RGB should be fine, but some will find the need to set it to RBG, since not all LEDs are designed the same way.