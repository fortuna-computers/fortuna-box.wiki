![image](https://github.com/andrenho/fortuna-box/assets/84652/e7edd3b7-72f9-4b9e-a79d-8074fcb156df)

# Description

The serial board provides a UART (serial) interface, which can be connected to an external computer or terminal. This board provides low level access to the serial interface IC MC68B50. Understanding of the commands for this IC in the datasheet is fundamental to be able to interact with it.

This board provide raw serial lines (RX and TX), and it can communicate with a computer by using a 5V FTDI cable [like this](https://www.sparkfun.com/products/9718). The pins in the back provide an interface that matches the FTDI cable pinout. The computer can also be powered by the FTDI pins (VCC & GND), as long as the current does not exceed 350 mA.

The serial communication uses the 8N1 format, at 115200 baud.

Two LEDs show the communication state of both the RX and TX lines.

This board uses the following I/O ports:

Port | Direction | Description
-----|-----------|------------
`0x1`| Write     | Write to the config register in 68B50
`0x1`| Read      | Read from the state register in 68B50
`0x5`| Write     | Write to the serial line (TX)
`0x5`| Read      | Read from the serial line (RX)

# Schematic

The serial IC is connected to the bus and to the FTDI pins. It'll fire a CPU interrupt when a byte is received.

![image](https://github.com/andrenho/fortuna-box/assets/84652/297b326b-8751-4d8f-a936-8c56ee69ca52)

The LEDs light up when communication is taking place - one LED for TX and the other for RX.

![image](https://github.com/andrenho/fortuna-box/assets/84652/e4219b96-0b9a-4ca8-9e2a-c9bffbd4ec0c)

# Construction

![image](https://github.com/andrenho/fortuna-box/assets/84652/f76f8772-6858-4c24-8255-5a88c5fd9de8)

![image](https://github.com/andrenho/fortuna-box/assets/84652/2f4dc247-59d7-4dbb-b826-78a4cd669640)
