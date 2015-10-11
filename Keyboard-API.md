### Improved Keyboard

http://arduino.cc/en/Reference/MouseKeyboard

Added Keycode support.

UK Layout can be activated via HID-Project.h file. All other languages are NOT supported and default to US_ENGLISH. Other layouts are not possible because the [API does not support ALT+GR combined ascii lookup tables](https://github.com/NicoHood/HID/issues/22). Please use the TeensyKeyboard API if you need to use a different layout.

**Supported Layouts:**
* US_ENGLISH
* UNITED_KINGDOM

### Boot Keyboard
Works similar as the improved keyboard. This uses a **single report**.

* Works with BIOS
* 8 Leds (Shift, Caps Lock, etc.)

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

TeensyKeyboard is capable of different keyboard layouts. To enable them you need to edit the HID-Project.h file.

**Supported Layouts:**
* US_ENGLISH
* CANADIAN_FRENCH
* CANADIAN_MULTILINGUAL
* DANISH
* FINNISH
* FRENCH
* FRENCH_BELGIAN
* FRENCH_SWISS
* GERMAN
* GERMAN_MAC
* GERMAN_SWISS
* ICELANDIC
* IRISH
* ITALIAN
* NORWEGIAN
* PORTUGUESE
* PORTUGUESE_BRAZILIAN
* SPANISH
* SPANISH_LATIN_AMERICA
* SWEDISH
* TURKISH
* UNITED_KINGDOM
* US_INTERNATIONAL