You want to use your Leonardo/Micro as ISP as well? Here is a simple fix (not working with HoodLoader2 currently):
Select the Leonardo board and upload the Arduino as ISP sketch from this project to your Leonardo.
Select the board you want to flash and under *Tools->Programmer->Arduino as ISP (Leonardo)*.
Ensure the correct Serial port is selected, wires are also correct and hit burn bootloader.

A fix for the u2 Series is in work. [Optional you could use HoodLoader1 firmware as ISP.](https://github.com/NicoHood/Hoodloader#16u2-as-isp-usage)
https://github.com/NicoHood/HoodLoader2/issues/3

The only thing I changed was the reset pin to pin 10 instead of SS
and the upload protocol from stk500v1 to arduino to avoid any CDC Serial dtr state problems.