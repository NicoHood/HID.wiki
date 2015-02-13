If you want to control your USB device from the main MCU you have to somehow transmit this data to the USB MCU (16u2). Therefore you'd have to create something like a Serial protocol to send the data.

**A protocol is in work and will be published sooner or later.**

Upload the Receiver sketch to the 16u2 and the Transmitter sketch to the main MCU. Here you have to select Arduino Uno/Mega HID-Project.

![Board Selection Picture](pictures/board.png)


###How it works
The HID bridge is communication via Serial between the 16u2 USB MCU and the 328/2560 I/O MCU. The connection is already on the PCB so no need to wire anything. On the 16u2 you have to use Serial1 which stands for the Hardware Serial, because Serial (0) is the CDC USB Serial. The connection runs at fast 2M baud rate because we are working with an acknowledge/request system here, so no buffer overflows.

#####The USB report generation
The I/O MCU includes the HID APIs from the new HID USB-Core. Meaning the user has full access to all easy to use libraries as Keyboard or Gamepad. The SendHIDReport() function is implemented weak, so the HIDBridge library can overwrite it. Instead of sending data to the USB port (because the I/O MCU has no USB port) it send the data to the Serial with a special packed protocol.

#####The Serial Protocol
For the Serial communication I used my own [NHP (NicoHoodProtocol)](https://github.com/NicoHood/NicoHoodProtocol)
which I developed some month ago. I could use it really good in some situation, also here.
Read the official documentation of you want to know how it works exactly.
The protocol is capable of sending up to 4 bytes at 0-63 different addresses or 0-15 short commands. The data is compressed, smaller numbers are sent faster.

#####Sending an HID report
HID reports are send like this:
* Command (number of HID report (1-x)
* Data packets with address of the report ID
* Command 0 (determine end of transfer)

If the report length is not decidable by 4, the other bytes are filled with random numbers from SRAM.
The receiver ignores this additional data.

#####Acknowledge/Request
To ensure that no data is lost, if the USB Host PC receives the data too slow (like a raspberry pi), we are using an acknowledge signal to tell the I/O MCU that the report has flushed to the USB Host.
This acknowledge is sent at address 0 with data set to <not sure yet, TODO>.

Meaning before every sending the