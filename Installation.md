#### 1. Grab the newest Arduino release
HID-Project only works with the new [Arduino IDE 1.6 or newer](https://github.com/arduino/Arduino/pull/3697#issuecomment-134308896).

Version 2.4 is now a library again, not a hardware folder!

**For version 2.4 [IDE 1.6.6 with this PR is required.](https://github.com/arduino/Arduino/pull/3697#issuecomment-134308896)
v2.4 is now a library, not a Hardware definition file. V2.4 can be found in the [dev branch](https://github.com/NicoHood/HID/tree/dev_2_4).**

####2. Install the library
Download the zip, extract and remove the "-master" of the folder. You can also use the library manager to install this library. Official instructions on how to install a library can be [found here](http://arduino.cc/en/pmwiki.php?n=Guide/Libraries).

#### 3. Install HoodLoader2 (Arduino Uno/Mega only)
For Arduino Micro/Leonardo ignore this step.

For Arduino Uno/Mega first install [HoodLoader2](https://github.com/NicoHood/HoodLoader2) on your 16u2 + the needed software files.
Make sure your HoodLoader2 software is up to date when you also update the HID-Project files.

[HoodLoader1](https://github.com/NicoHood/HoodLoader) is no longer supported.