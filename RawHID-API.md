Not supported yet. With the new pluggable HID it will be possible soon. ReportIDs dont work with RAW HID under Windows.

Useful links:
* https://www.pjrc.com/teensy/rawhid.html
* https://www.pjrc.com/teensy/hid_listen.html
* http://www.signal11.us/oss/hidapi/
* http://www.signal11.us/oss/hidapi/hidapi/doxygen/html/group__API.html

A patched version of the program linked above can be found inside the extras folder.
Receiving works with up to N bytes, sending just in the USB_EP_SIZE (16 or 64).
Needs further testing. Should work under windows as well, but not tested.

As stated in the links above you need to add a udev rule or need root access to the hid device.

```
  RAWHID_USAGE_PAGE 0xFFC0 // recommended: 0xFF00 to 0xFFFF
  RAWHID_USAGE    0x0C00 // recommended: 0x0100 to 0xFFFF
```