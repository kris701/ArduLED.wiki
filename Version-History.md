# Versions from 1.5.8 and up

### 1.5.8: Make Ambilight Great Again

_(Updates will now be shown in this way, instread of the simple one liner)_

This update adds some new features, as well as some internal restructuring and bug fixes.

 - **New Feature:** Assume value and autoset boxsized in ambilight. Assume value looks at the current collected color data pr block, and checks if it varies within the Max Variation value, if it does, we assume that the rest of the colors in the box are the same aswell.
 - **New Feature:** There is now a button to automatically set the sizes of the Blocks, from the amount of LEDs there is between the From and To series ID values.
 - **Optimization:** The first new feature can improve the performance of the ambilight, as an example i get ~3-5 FPS more from having the Assume % to 50% and Max Variation to 100.
 - **Internal Restructuring:** Some minor restructuring have been made internally, to make the code easyer to understand.

# Versions from 1.0 and up to 1.5.7

- **1.0 Other:** Now keeping track of versions, and restructured file tree
   - **1.1 New feature:** New update notification system made!
      - **1.1.1 Bug fix:** The block sample split is now visable when pressing Show/Hide blocks
   - **1.2 Optimization:** Ambilight can now run at even higher LED resolutions
      - **1.2.2 Optimization:** Optimized ambilight
      - **1.2.5 Other:** Compression mode is now mandatory
      - **1.2.7 Optimization:** Made some optimizations on the Ambilight section.
   - **1.3 New feature:** Introducing a local server API, to control ArduLED from your own program
      - **1.3.1 Optimization:** Did some internal optimization
      - **1.3.2 Bug fixes / Optimization:** Internal bug fixes and optimization
      - **1.3.3 Bug fixes:** Fixed an issue with Wave type of visualization
      - **1.3.4 Bug fixes:** Fixed an issue with the Arduino side (Sometimes, a "box" from configure setup would just be ignored)
      - **1.3.5 Optimization:** Made some serius optimization of the Ambilight
      - **1.3.6 Optimization:** Added a new compression method for the Ambilight
      - **1.3.7 Bug fixes:** Arduino IDE could not compile, all of a sudden missing declarations
   - **1.4 Optimization / Bug fixes:** Serious internal optimization. Added wait until in instructions mode, made the server more stable
      - **1.4.1 Bug fixes:** Fixed some issues with ambilight
      - **1.4.4 New feature:** New mode! Introducing Animations mode, updating the wiki now
   - **1.5 New Feature / Bug fixes:** Big update! A new app added! as well as multiple fixes here and there.
      - **1.5.1 Bug fixes / optimizations:** Updates to the app, bug fixes and some optimizations
      - **1.5.2 Bug fixes:** Somehow i have missed the incorrect icon for this long, now shows AL and not AB
      - **1.5.3 Bug fixes:** Minor bug fixes
      - **1.5.4 Bug fixes:** Minor bug fixes
      - **1.5.5 Bug fixes:** Forgot some stuff in the previous bug fixing
      - **1.5.6 Bug fixes:** Fixed an issue with Ambilight
      - **1.5.7 Bug fixes:** Small bugfixes to Ambilight regarding the bottom line