**Make sure to not use too many HID devices at once.** This can cause trouble with some OS.
Some experiments showed that:

* Changing the devices causes driver problems under Windows
* Mouse + Keyboard + System + Consumer works fine
* Mouse and Absolute Mouse together dont work fine
* Mouse and Gamepad together causes problems
* Using Gamepad with any other HID device causes trouble

More specific key definitions for the HID devices can be found here:
* https://github.com/NicoHood/HID/blob/master/avr/cores/hid/USB-Core/HIDTables.h
* http://www.usb.org/developers/hidpage/Hut1_12v2.pdf
* http://www.usb.org/developers/hidpage/HID1_11.pdf