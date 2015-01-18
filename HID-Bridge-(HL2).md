If you want to control your USB device from the main MCU you have to somehow transmit this data to the USB MCU (16u2). Therefore you'd have to create something like a Serial protocol to send the data.

**A protocol is in work and will be published sooner or later.**

Upload the Receiver sketch to the 16u2 and the Transmitter sketch to the main MCU. Here you have to select Arduino Uno/Mega HID-Project.

![Board Selection Picture](pictures/board.png)