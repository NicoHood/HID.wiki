#### 1. Grab the newest Arduino release
HID-Project only works with the new Arduino IDE 1.5.8 or newer.
You can get the new [IDE 1.6 here](http://arduino.cc/en/Main/Software).

#### 2. Install HoodLoader2 (Arduino Uno/Mega only)
For Arduino Uno/Mega first install [HoodLoader2](https://github.com/NicoHood/HoodLoader2) on your 16u2 + the needed software files.
Make sure your HoodLoader2 software is up to date when you also update the HID-Project files.
[HoodLoader1](https://github.com/NicoHood/HoodLoader) is only supported for legacy but will get a new use soon!
For Arduino Micro/Leonardo ignore this step.

#### 3. Install the HID core files
Installation has changed over the time. You don't have to modify the original core any more.

Ensure that under 'File->Preferences' the correct **sketchbook folder** is selected.

![preferences](pictures/preferences.png)

Put all files into *sketchbook/hardware/HID/*. **You have to rename the folder HID-master to HID.**
Do not install the files as library since it's a hardware definition, not a library.

**Your sketchbook folder should look like this:**

![Installation Picture](pictures/installation.png)

**Restart the IDE and read the how to use section.**

#### 4. Add the keyword.txt for highlights (optional)
If you like to, you can add the keywords.txt to your Arduino IDE so that words like 'Gamepad' are highlighted.
Replace the file in *arduino-1.6.0/lib/keywords.txt* with the *keywords.txt* provided in this project.

#### 5. Updating to a newer HID-Project version
See [this](https://github.com/NicoHood/HID/wiki/Updating).