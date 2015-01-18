#### 1. Select the new board via *Tools->Board->Arduino Leonardo HID-Project* for example.
For HoodLoader2 select the 16u2 MCU, for Leonardo/Micro the specific entry.
Ensure HoodLoader2 board definition files are up to date and installed.
The Uno and Mega entry is just for advanced users who want to use the HID-APIs but normally you'd
need the new HoodLoader2 (16u2) board definition files.

![Board Selection Picture](pictures/board.png)

#### 2. Select the USB-Core you want to use. You have 5 options here:
* Extended (Keyboard+Leds, Mouse+Absolute, Consumer, System)
* Gamepad (Keyboard+Leds, Mouse, Gamepad)
* Custom (Your custom configuration, see below)
* Default Core (Standard Arduino Core)
* No USB Core (No USB functions available, saves ram + flash)

![USB-Core Selection Picture](pictures/usb-core.png)

To create a **custom HID report descriptor** you can edit the file in *avr/variants/leonardo_custom/pins_arduino.h*.
Same for Micro and HoodLoader2. Not all HID reports are playing well together on all OS so I made these pre selections.
With the custom report you can try it out yourself. Everything you need should be in the pins_arduino.h file.

#### 3. Try the Basic HID examples for each HID device.

![example Picture](pictures/example.png)

You may want to start with the HelloWorld and HID_Basic examples. They are pretty much self explaining.
Ensure that always the correct HID-Core is selected.

See *Project/USB-Serial* for a fully usable USB-Serial bridge and how to use the new Serial functions.
In the CDC.h you can also see the new Control Line functions for advanced users.
Keep in mind that the USB_ENDPOINTs for the u2 Series are set to 16 bytes, so the Serial buffer is also smaller (normally 64b).

#### 4. Deactivate USB-Core to save flash and ram (optional)
If you don't want to use the USB-Core you can also choose under *Tools/USB Core* "No USB functions" to get rid of the USB stuff
and save the ram for other stuff if you don't need it. You also don't need the HID Project essentially if you don't want to use the USB functions.

Due to a bad Leonardo/Micro bootloader you need to add an add an ISR into every sketch as workaround.
**This is not needed for HoodLoader2 devices**, since the bootloader does a true watchdog reset on reprogramming and not a simple application jump
(the usb clock is then still on and breaks any delay functions).
Checkout the 'Leonardo_Micro_NoUSB_Blink' example.

```cpp
// workaround for undefined USBCON has to be placed in every sketch
// otherwise the timings wont work correctly
ISR(USB_GEN_vect)
{
  UDINT = 0;
}
```