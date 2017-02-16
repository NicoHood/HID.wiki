### Improved Keyboard

http://arduino.cc/en/Reference/MouseKeyboard

The improved keyboard has all of the features the normal Arduino keyboard also has.
This means your sketches are almost 100% compatible. Its adds the following features:

* Improved API
* Added raw keycode support
* More keys are available (like volume control)
* Added consumer keys (linux)

The [original key definitions](https://www.arduino.cc/en/Reference/KeyboardModifiers) still work, just make sure you use the name, not the number. `Keyboard.write(0xB0);` will not work, use `Keyboard.write(KEY_RETURN);` instead.

The Improved Keyboard API is available as single (**BootKeyboard**) and multi report (**Keyboard**). BootKeyboard adds some more functions such as Led and BIOS support.

Some newer UEFI PCs might support this keyboard as well. BIOS PCs and some other UEFI PCs dont. Please refer to the [BootKeyboard](https://github.com/NicoHood/HID/wiki/Keyboard-API#boot-keyboard) then.

All other languages than US are NOT supported. Other layouts are not possible because the [API does not support ALT+GR combined ascii lookup tables](https://github.com/NicoHood/HID/issues/22). Please use the TeensyKeyboard API if you need to use a different layout.

**Supported Layouts:**
* US_ENGLISH

### Boot Keyboard
Inherits all features from the improved keyboard. This uses a **single report**. You do not essentially need to use this only for BIOS compatibility, this is just and addition to the keyboard. The main differences are:

* Uses a single report
* Works with BIOS (and normal PC mode)
* Could work with smartphones (feedback appreciated)
* 8 Leds (Shift, Caps Lock, etc.)
* Supports [feature reports](https://github.com/NicoHood/HID/wiki/RawHID-API)

### NKRO Keyboard
Consists of 8 Modifiers + 104 fixed Ascii keys + 1 single custom 1 byte key = 113 key can be pressed at the same time.

NKRO Keyboard also supports the Led functions.