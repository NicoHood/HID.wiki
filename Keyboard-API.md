### Standard Keyboard

http://arduino.cc/en/Reference/MouseKeyboard

Added Keycode support.
Added Led support. Led function can be disabled in HID_Project.h

### NKRO Keyboard
Consists of 8 Modifiers + 104 fixed Ascii keys + 1 single custom 1 byte key = 113 key can be pressed at the same time.

NKRO Keyboard also supports the Led functions.

### Teensy Keyboard
Needs to be enabled first:
```arduino
#define USE_TEENSY_KEYBOARD
#include "HID-Project.h"
```

Official documentation: https://www.pjrc.com/teensy/td_keyboard.html

Make sure that TeensyKeyboard.write(KEY_ENTER) does not work. You need to do a press(KEY_ENTER) and release(KEY_ENTER) for this. Explanation can be found in the official documentation [here](https://github.com/NicoHood/HID/issues/22#issuecomment-138356536) and [here](https://github.com/NicoHood/HID/issues/22#issuecomment-138728447).

The TeensyKeyboard supports different Keyboard Layouts. Those can be enabled manually in the HID-Project.h file for now.
