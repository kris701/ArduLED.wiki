### Table of Content

* [Overview](https://github.com/kris701/ArduLED/wiki/The-Visualizer#overview)
* [Selecting basic audio settings](https://github.com/kris701/ArduLED/wiki/The-Visualizer#selecting-basic-audio-settings)
* [Basic trackbar settings](https://github.com/kris701/ArduLED/wiki/The-Visualizer#basic-trackbar-settings)
* [The Beat Zone](https://github.com/kris701/ArduLED/wiki/The-Visualizer#the-beat-zone)
* [Configuring the spectrums](https://github.com/kris701/ArduLED/wiki/The-Visualizer#configuring-the-spectrums)
* [The diffrent Visualization Types](https://github.com/kris701/ArduLED/wiki/The-Visualizer#the-diffrent-visualization-types)
    * [Beat](https://github.com/kris701/ArduLED/wiki/The-Visualizer#beat)
    * [Spectrum Beat](https://github.com/kris701/ArduLED/wiki/The-Visualizer#spectrum-beat)
    * [Spectrum Wave](https://github.com/kris701/ArduLED/wiki/The-Visualizer#spectrum-wave)
    * [Beat Wave](https://github.com/kris701/ArduLED/wiki/The-Visualizer#beat-wave)
    * ["Beat Wave" Beat](https://github.com/kris701/ArduLED/wiki/The-Visualizer#beat-wave-beat)
    * [Full Spectrum](https://github.com/kris701/ArduLED/wiki/The-Visualizer#full-spectrum)

### Overview

The visualizer is by far the most advanced part of this project. However that also means that you can make some fairly advanced stuff with it.

![](https://vnvwqq.db.files.1drv.com/y4mQmYO0a7cclEAZi8fKcrXptNeptwstWldHn-hh1F3bbsUCny3VnPGrGNLGhh_TA1wobBGr2o2jp-63yZ7l87qSljEZxkpBiP8k3oZfLaYrYDqpe_Vg0gby7G5GtOQCtyRsHq0IjSSHonT3a4osBlH1LCpym0ecXufn2KuCJnh7oCMfTKRH0DRLghTqcBgxZyIXV5PYDjkjNmDwSP4pq0VZA/visualizergif.gif?psid=1)

### Selecting basic audio settings

The first thing to do to get the visualizer working, is selecting some basic settings:

![](https://wtvqtg.db.files.1drv.com/y4mjAHujTux0gTZRSvUX5VoR305OYLvpohQdSHQ27VRQjf2iUHUtKHBVyQAwmdioVMReoqzISdF7CG8WU2aQQ5Ii0G-ZcmXSnI_GMpgGWStnBpTfxn2ffi9pEKmvrOuphsxQR37Fz6LKNdznD0KNPRm6z_28pRNercta_gC2nqIHHMsOEntVeu0ig07yEwd4Ssoaj15f9XQ4IejsWfD2_G6mw/visualizerpart1gif.gif?psid=1)

The first combobox **Select Audio Source** is simply a collection of audio output devices in windows. Here you simply select a source. The next one, **Visualization type** is alle the diffrent types of visualization there is available. Currently there are 6 diffrent options:

- Beat
- Spectrum Beat
- Spectrum Wave
- Beat Wave
- "Beat Wave" Beat
- Full Spectrum

The inner functions of these will be explained further down.
Next up is the **Visual Samples** box, where you select how many samples of the audio to take. The default is 128, but it can be everything from 0 to BASS.NET dies. It is basically the resolution of the audio sampling that you are defining here. Then comes **Audio Samples** wich is a value in BASS.NET that can be changed, however the value 16384 is the default, and the one that should be used.

### Basic trackbar settings

Then comes three trackbars, that define the settings sensitivity, smoothness and sample time:

![](https://wtvvtg.db.files.1drv.com/y4mUNKGruTyQg2ZMUp_ni1nASGANlh8n5Vyu9K8WaHqa692TiV7olT_YWt9b0eTZRVsEEzkJLTWe4h-FqC4VMO-TGly_mTQCQ9pYilMHAGw-GBJnwoXbwZwJBAJSJWIRKm09c687mLOL8qu83wRmlg1lcAmwgJ2MCB3NZzDHgnclENuxtWdcQy6A2UpR__9CPzJBFWaf3XCAfcyt9Ng8mI0Lg/visualizerpart2gif.gif?psid=1)

From the top, the **Sensitivity trackbar** defines a value to multiply the audio input samples with. As a default this setting is 3. The function for how the sensitivity works is as follows:

         YValue = (int)(Sqrt(BASSValue) * SensitivityTrackBar.Value * 255 - 4);

Then comes the **Smoothness trackbar**, this trackbar defines how much the values should be smoothed with. As a default this value is set to 1, since that gives a very direct output with most of the visualization types. How it works is as follows, if the trackbar is at, as an example, 5, then the last 5 readings, is added together and devided by 5. 
The time between these samples is defined by the next trackbar, the **Sample Time trackbar**, wich tells how many milliseconds there should be, between each sampling of audio. This value can be set down to about 10 ms without trouble, however if the data comes in too fast, the Arduino cant follow up, and potentially crash. 

### The Beat Zone

This is the part of the visualizer, where you decide wich values to include, and wich to exclude:

![](https://w9vntg.db.files.1drv.com/y4mUp5htYC5gC8dqpEgZXQ5cSFGScLDcCu9ibvKldDQgMU4SWk2R4WOXn3Pc4-TIaYwYD5qF4T69aYxDIzmBYsUvB-4KIS_gdGqz_cuNVS6EWOxDvy3CsUPf90YpFn1vXg9wmgiorpjLBLhhkijQUgMngG3HsLfy3FLxiI1uU94GCtQz0zWapWjSnm00UnplrXyGgAheAox82lefalR_QO6Yg/visualizerpart3gif.gif?psid=1)

The graph shows what the current audio input values are. To the left of the graph, is the trigger level settings. Trigger level is there to tell at wich height in Y values the samples have to get, to be included in an output. This trigger value can be between 0 and 255. The **Trigger Level Trackbar** can be changed manually, or you can check the **Auto Trigger checkbox**, this will then automatically take control of the trigger level. Its maximum and minimum values can be set right next to the Trigger Level trackbar. Right under the Beat Zone graph, you can select what X values to include and exclude, by dragging the **From and To Trackbars**. These tell from what value on the graph, to what value of the graph to take from. In the bottom, theres to more boxes, these decide what values need to be exceded to change the auto trigger level. The value can be seen in the bottom right cornor. The function to determine the current trigger value is as following:

     foreach(Values in Samples)
       if (Value.Y > TriggerTrackBar.Value)
          if (Value.X > FromTrackBar.Value)
            if (Value.X < ToTrackBar.Value)
              Hit++
     TriggerValue = (Hit / (ToTrackBar.Value - FromTrackBar.Value)) * (255 * 3)

If that TriggerValue is then higher or lower than the specified ranges, the trigger level will increse or decrese with it.
Down in the bottom you can also select from wich series ID to what series ID to visualize on. As a default it is set from 0 to -1, where -1 simply indicates all of the series. If the LEDs are excluded, lets say you have 50 LEDs and you wanna visualize from 0 to 25, then the rest of the LEDs will just display the color from before, and not change.

### Configuring the spectrums

There are two modifyable spectrums, one for Spectrum Beat/Wave and one for Wave Beat:
![](https://w9vmtg.db.files.1drv.com/y4mY-FOVzgh1CnOE5hUbMp21Ba1Edrdub3-IksqPEOlzadrkvKjR-Fh0-IbKcAxgA57OE2B54pcAUDHVCKAbqpASw3bDGwvw7EMPizA9hQ8yXAZV-DzfnW5Io35VnF7Lht6MydMZzvobjkFJ8TL6RYrlxQHlFpwwHMGTUnct-U6BVicMYSgR-LCkeuUJijj5ceg_W7oiyK9DKgA15T9_U3sEw/visualizerpart4gif.gif?psid=1)
![](https://w9vltg.db.files.1drv.com/y4mdMtSZLjC1cSAEwNNQT9ZyX2fKEgfEeuawIaiyZwNs1Qz2gHDsJDwtQo0ba6aQT_ZFKA0ZdpCa_qiMk0LulndQaaRWqqNi341xM4L3XXQ7q_vSnreLKqC_SPLRoZcCnoo1xbA8yskxRi4AyLtY4kMcS0m30MX_34BY6Vk64tY3ZR2mRdO-pgx7ajEm0wDhuRRdhHJuhN9LTTBoqM5y8hgyQ/visualizerpart5gif.gif?psid=1)

Here we will only go through how to use the inputs, how they influence the output, comes down in the bottom. However, each chart shows two series, Red, Green and Blue. These three lines have an input each, in these inputs, you can put in diffrent functions, on how you want to show these diffrent colors. It can understand functions that only include ()^*/+-. Any other inputs (such as Cos or Euters) will give an error. You can not only have one function her series, you can also use piecewice. The usage of this is as follows:

        PW[The Function:FromX:ToX]

Using the PW in the input, negates everything else thats not inside a PW. That means that if you wrote:

        PW[x * 2:0:255] + 10 * x

The last part would be ignored, and only the PW function will be shown. You can have multiple PW's. There is no need for a spacer or anything between them, it could be as follows:

        PW[The Function:FromX:ToX]PW[The Function:FromX:ToX]PW[The Function:FromX:ToX]

or

        PW[The Function:FromX:ToX] PW[The Function:FromX:ToX] PW[The Function:FromX:ToX]

![](https://w9vktg.db.files.1drv.com/y4mpuOm-fWO_xyRG-CjJeEU-cZooc1j569Y9eUBSFKQxB5dcYiRQTI_-uGFiqdQ8ukwVV_99kPMWl9-WshXzZ-JS-pUEil39sIRD7UvlK0-s_N5lBaXG5qR0YWK23fJJaV1zMsfelebCuu48I9xGqLcflldJZ2Deyk-Aa4uekG87Uj-y5nkeCWeFrmfQnP-0jj94CBST25OM45IF2o5RH-_OA/PWsample.gif?psid=1)

_This is an example with the input "PW[ x * 1 : 0 : 100 ] PW[ x * 2 - 100 : 100 : 765]"_

Then there is also a checkbox, that says **Auto Scale Values**, what this does, is if a function gets higher than 255 (wich is the maximum in RGB) it will just set that point to be 255. The same goes if the value is less than 0, it would just be set to 0. If you do not use auto scale, then the values higher than 255 and those lower than 0 will be ignored.

With this you can make some fairly interesting functions, that display in its own unique way.

## The diffrent Visualization Types

As said earlier, there are six diffrent visualization types:

- Beat
- Spectrum Beat
- Spectrum Wave
- Beat Wave
- "Beat Wave" Beat
- Full Spectrum

### **Beat**

![Error Loading Image](https://pdbibq.db.files.1drv.com/y4m8B3QP3QSx9FoVFlii9g1eeEutuE_6ga_npCV8IdIz8bhM79pAh8vS9Zw_sl47SCFsHGj69_YCnBe7Ai_vXGkVvBJqEF4nk4flQwPukxnVTkPMGW43iJrxwotcolrnk3Tay2A_SPE06SvFcRq50IQWiOqDHQsmSit1JW8ThmkSPreGz9voqAvKkG4phbqdE_0oUkd8ufEjVrdNmooPgEapg/beat1_optim.gif?psid=1)

![Error Loading Image](https://pdbpbq.db.files.1drv.com/y4mHcRSnU3R-DSMMBA0wC0GBDudCaDZOiQFWAQmEqjqsga_w56q691ykDC7uIR5igaj5UYOh13WlxP9Le4p3Ewk4BE5SNFul5ukdwanTyIfJjwMmnrVAatK8NKHoOVzwin3lOqRwoJEEzSRS_3qJYTQVy3bzhMwiyBTrXVPlJH1cWSvL_tLJ9FB7SE0l1OHWmLlU6hGUi7_fzmW4FS56Gsy0A/beat2_optim.gif?psid=1)

Beat is a the first type. What this does, is taking the previous color value, example from Fade Colors, and light it up, with a procentage of the beat. With that, all the LEDs will have the same color. The function for this, is as follows:

     foreach(Values in Samples)
       if (Value.Y > TriggerTrackBar.Value)
          if (Value.X > FromTrackBar.Value)
            if (Value.X < ToTrackBar.Value)
              Hit++
     OutValuePercantage = Hit / (BeatZoneToTrackBar.Value - BeatZoneFromTrackBar.Value)

Where the Arduino then takes that value, and times it with the LEDs current color.

### **Spectrum Beat**

![Error Loading Image](https://pdbgbq.db.files.1drv.com/y4maxKYqo6eB0T0qaPHKonxQ8THJ9oJK2_tZBMtbCvpATVHuEdPwsj1cfkVlF1uloGPRY5q8T6vOKrRj4F2lcvFBgmMGN-aQGLIOwxRNTYFlYuSVJDfB1C-klCajU73lasI222SDC4Cpyk549-lrOp2lWKdYqN7bDNGZALcyJVlTc7DkNuunKwxtd947-GfnMbWQr1jSiwDR-Cl5QYalb-UYw/spectrumbeat1_optim.gif?psid=1)

Works on the same priciple as Beat, however it now uses a spectrum, defined from before. This type takes the value from each point in the Beat Zone chart, and the procentage of the maximum, is then multiplied with the RGB value in the Spectrum Beat chart. All the values from each point is then added together, and devided by the amount. This can be described as:

     foreach(Values in Samples)
       if (Value.Y > TriggerTrackBar.Value)
          if (Value.X > FromTrackBar.Value)
            if (Value.X < ToTrackBar.Value)
              if (ChartValueRed[Value.X].Y <= 255)
                if (ChartValueRed[Value.X].Y >= 0)
                  TotalRed += ChartValueGRed[Value.X].Y
                  RedCount++;
              if (ChartValueGreen[Value.X].Y <= 255)
                if (ChartValueGreen[Value.X].Y >= 0)
                  TotalGreen += ChartValueGreen[Value.X].Y
                  GreenCount++;
              if (ChartValueBlue[Value.X].Y <= 255)
                if (ChartValueBlue[Value.X].Y >= 0)
                  TotalBlue += ChartValueBlue[Value.X].Y
                  BlueCount++;
     EndRed = TotalRed / RedCount;
     EndGreen = TotalGreen / GreenCount;
     EndBlue = TotalBlue / BlueCount;

Where the EndRed, EndGreen and EndBlue values, are the once thats going to be displayed on all the LEDs.

### **Spectrum Wave**

![Error Loading Image](https://pdbfbq.db.files.1drv.com/y4mZwi_cIuCkGnU4KZYN21KlOsK-ucCnLgoeL3KoqRt4dwXz74NLzjKPOti9Af2kgjLWYGcIxoLg0UlKNAx7CCvvEl9FHhgrCIGuOIgOyG-hk-xohBMEX4WBl4TviiFbQyMDgoNfDd-9KmcSP4f_Rh0NEbcVnPKYbVE205rYa8GV_7KUWIDicopd-qQ6mo35gqJtb2miRoqyQMPnUcDAvA8Fg/spectrumwave1_optim.gif?psid=1)

This uses the same spectrum as the Spectrum Beat, however it displays in a wave. Meaning that the series you gave the LEDs in the start, is now used here. What it does is color the first pixel in the series, with the color given from the computer. At the same time, all the LED's color shift a spot, so all the colors move one pixel. This then gives an impression of a wave, hence the name. This mode, as well as the previous Spectrum mode, allows for very specialized functions, that fit a special song.

### **Beat Wave**

![Error Loading Image](https://ptbibq.db.files.1drv.com/y4mTbcXtlnHtad9OKHPcUx0c8fHtWBCnY2NIP62Rs2SDg9Wxuu4GxPrmbLbjI_VeN2msFz5Oh1cQaOgDi0Ni_Vqv2GqA5RQ2m2tqByJS0mBJeon9ZZCjWYzSQHzMvvYMHgfOShh1ed-Kc2H1bS_HMCuwyKKVzfCdSVXu60oU_oF4yxmshF9b7w6nwtN82C6AO7IioZKeUJRb1BJwWlJZajAhA/beatwave1_optim.gif?psid=1)

This one is probably one of the easiest en prettiest of the types. It works in the same way as Spectum Wave, however it is not dependent to give a color, at at certain point. Instead it takes how many total hits there are, and returns the value from the Beat Wave chart. That means that it works almost the same as the Spectrum once, however the function is a bit simpler:

     foreach(Values in Samples)
       if (Value.Y > TriggerTrackBar.Value)
          if (Value.X > FromTrackBar.Value)
            if (Value.X < ToTrackBar.Value)
              Hit++
     EndValue = (255 * 3) * (Hit / ToTrackBar.Value - FromTrackBar.Value)
     EndRed = ChartValueRed[EndValue].Y
     EndGreen = ChartValueGreen[EndValue].Y
     EndBlue = ChartValueBlue[EndValue].Y
     if (EndRed > 255)
       EndRed = 255
     if (EndRed < 0)
       EndRed = 0
     if (EndGreen > 255)
       EndGreen = 255
     if (EndGreen < 0)
       EndGreen = 0
     if (EndBlue > 255)
       EndBlue = 255
     if (EndBlue < 0)
       EndBlue = 0

An example of this could be as follows:

![](https://w9vqtg.db.files.1drv.com/y4mrbm2vm0fFtXvsWQw4MPRHWtf3g46jNKjMoAgkBEh8LA9NQI-n9G-CxpZQATafFpbZAcu0bYNM_9kzIHR2iWvuWAlhR_XhpHZuLQDQsLZK9Hnr0SYfURG1GTbnSDFPFQpkEHJV6wqF_4B7P8mGAENmCL0WmYxhwUv52pIx--daiol6NPz10OYVNvu9l1grVRv8W4h0yGOpgb6DfpEf8VAGQ/beatwave.PNG?psid=1)

The green bar shows where on the chart we are. So at that point (marked with an orange line) you can see that the color red is at 255 in the top, while green is about 80 and blue is not there. That means that the color 255:80:0 is being send to the first LED in the series.

### **"Beat Wave" Beat**

![Error Loading Image](https://ptbhbq.db.files.1drv.com/y4mn7RSwHL1MCRDMddhgMNmEfCdhPEfr7BQ5UtpzHbkNUXXBCDpdfxONl_w0wHiKlKbLGF8Euyap4Dgg_JTyzQBPkLnpNUpTCw2k81WUyWS6jTWvvH6o4qxhTIKYFnWz37yjNfuC9N8xwFYcFo3psfZklpiShwhzS8bJpd6AeAFDHIGkTLprupep5i8L6_Z0cVFlJ1GgESaPGDTPDORkucBWg/beatwavebeat1_optim.gif?psid=1)

"Beat wave" Beat uses the same values as Beat Wave, however it displays it in a Beat style. So that all the LEDs show the color chossen in the Beat Wave Settings panel.

### **Full Spectrum**

![Error Loading Image](https://ptbgbq.db.files.1drv.com/y4m4J9QMBu9c83BNXCHSa-RqnM9iwZ0WyFDZsZBhtLWUROujeNxICmdfQnAhZWcaoTC_yTc0gBWIodyAxU9n7PWM7YVLI1g8ocxzV3zg9fVo8dVANwmTrfGm7NduKASVUfjOVy23fspTV_80DDDWtHPu_hJHPCiMxpi5CQfMLanCVmlRkVXQ2UXB6ZA1Pcqql1SDdwFIirSmmOoxIO7n4_oNw/fullspectrum1_optim.gif?psid=1)

This last visualization type is kinda special. It requires a special kind of setup do look good. What this does is split the series up, in sections thats as long as defined here:

![](https://w9vrtg.db.files.1drv.com/y4mtIX9bUAo6C3A48A4fmHUCDMspda3VvV12z6fu3aTeWO69kVz1bdLUB70ZA3usOU_1SL9YRagxOoh4fUNA4mKr8omGiKP0cgZ1rK2rtkGoM3EukQ-ZVSP2QjYUtDjMDoKyXw57FPFaJiuUa6BZOrmkU5ft3l5kAxgUdI2saewvVb1ufbzZrTwlESS6uEm8Krz0efB7pVyN0KfxMGX2RgYrw/visualizerpart6gif.gif?psid=1)

The strip is then split into sectrions, that describe a section of the Beat Zone. It would be a good idear not to have the visualizastion samples to 128, since that would be a LOT of sections. These sections then display what the Beat Zone shows. It would work best, if you have a lot of strips thats form a pattern resembling a spectrum. Be carefull with how many visualization samples you have, since it can easily crash the Arduino, if set too high.

This would require a special kind of setup, that could look something like this:
![](https://0qpgtq.db.files.1drv.com/y4mDdHycpSF7l1fD4lRllV5AgJa49ly2tqAfyTo_RmqJLUepP-Y8dWRsEbE8eCLzm4rCpxveS_L_0QW4GYBbqup8tIXTrA4SJhzJX7CY2cTHYU9u8LJGntNBxa-IvQZwZC35LGnlTKU2jkwXmNRupI33-07kbiXtcHswviYRJzeeltPxPAB6OIE2Yjk8VYXfeFrBi08_8lOA9xsVPPVP5Vp1Q/fullspectrumsetupsample.png?psid=1?width=690&height=655&cropmode=none)

Where the spectrum then would be displayed on.