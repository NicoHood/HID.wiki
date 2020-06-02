#### Any random weird problem
is mostly solved by a pc reboot or a port switching. Try another (USB2.0) port if you have any problems with your device.
You might also try it on another pc to see if your OS mixes up drivers. Once I had a problem with my USB-Hub, so ensure to connect it directly.
You could also try a different/shorter USB cable.

#### Switching the HID-Core
might confuse the OS since the USB device changes completely from one second to the other.
**This Problem should not appear anymore with HL2.0.4 and the newer drivers but still for Leonardo/Micro.**
Therefore go to Printers and Devices on Windows and select remove. Reconnect your Arduino and maybe remove it again if its not working properly.
Alternatively you can also restart your PC or use another USB PID (in the boards.txt) to see if its a Windows problem or not.
If you change the USB PID the CDC Driver wont be loaded but you can always reupload a sketch in bootloader mode.

![remove usb device](pictures/remove-device.png)

#### Windows 'lost' the drivers
This happened to me on a specific windows installation after each reboot.
Go to 'This Pc -> Manage -> Device Manager -> Other devices -> HoodLoader2', right click and hit 'Update Driver Software... -> Search automatically [...]'.

#### Gamepads
had several problems over the time. The first thing I'd like to mention is that the calibration windows only updates if you focus it.
Windows only supports gamepads with up to 7 axis and 32 buttons and has problems with more than one Gamepad in a multireport.
Linux has problems when gamepads are in multi reports with a system device for example. It may occur that it display immense axis/buttons or none at all.
The current gamepad setting was tested under windows and ubuntu and seems to work. Feel free to extend the gamepad report at your own risk.

![gamepad](pictures/gamepad.png)

**If you have any other problem, open an issue on github or contact me on my blog.**

#### Change the PID/VID
Simply edit those two lines for your board (might not be Leonardo, so edit the correct file)
to your desired VID/PID. **Restart the IDE.**

* https://github.com/arduino/Arduino/blob/master/hardware/arduino/avr/boards.txt#L290-L291

#### Custom Firmwares
Some devices like Android phones don't recognize the Arduino IDEs USB-Core correct. Thats because it acts as Virtual Serial Comport (CDC) and HID device at the same time. For those of you who want to use the 16u2 as Keyboard only without this CDC device you have to use custom firmwares to do so.

These firmwares respond to a special serial protocol sent and controlled by the main MCU (328/2560). The protocol is the same as the [HID Bridge](https://github.com/NicoHood/HID/wiki/HID-Bridge-%28HL2%29) and is controlled the same way. They are coded with Lufa and not the Arduino IDE. This USB API allows more flexibility and more stable USB devices. You have to flash the firmwares with avrdude if HL2 is installed on your 16u2. If you still have the DFU bootloader on your 16u2 you may use Flip for Windows as well.

**These firmwares are under construction and will be added sooner or later**