#### 1. Grab the latest Arduino release
HID-Project only works with the new [Arduino IDE 1.6.7 or newer](https://www.arduino.cc/en/Main/Software).

#### 2. Install the library
Version 2.4.x is now a library again, not a hardware definition folder!

Official instructions on how to install a library can be [found here](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-installing-a-library). You can also use the library manager (soon) to install this library. You can also manually put the extracted .zip file into your sketchbook/libraries folder. Download the zip, extract it and remove the "-master" of the folder.

#### 3. Install HoodLoader2 (Arduino Uno/Mega only)
For Arduino Micro/Leonardo ignore this step.

For Arduino Uno/Mega first install [HoodLoader2](https://github.com/NicoHood/HoodLoader2) on your 16u2 + the needed software files.
Make sure your HoodLoader2 software is up to date when you also update the HID Project.

[HoodLoader1](https://github.com/NicoHood/HoodLoader) is no longer supported.