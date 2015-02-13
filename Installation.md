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
If you want to update to a newer HID-Project version please read the documentation carefully again since the installation method might have changed (like from 1.8 to 2.0 to 2.1).

If you want to upgrade from 2.1 to 2.2 just replace the sketchbook folder with the newer version. You need to install new HL2.0.4 drivers if you are using it.

If you are using any dev version of the HID Project you might want to check for any updated if anything isn't working as excepted since the dev branch is frequently updated. Also make sure to download the latest HoodLoader2 board definition files if you also update the HID Project.