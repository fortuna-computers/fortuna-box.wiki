![image](https://github.com/andrenho/fortuna-box/assets/84652/b96243e0-8d8c-41f0-b37a-3b00cd56fd24)

# Description

The debugger board allows for inspecting the Box's current state and controlling it. It can connect to a PC via an USB cable. This allows for the creation of a development and debugging environment on the PC that can upload code, run and debug directly on the Box.

The board itself is very simple, being no more than a Arduino 2560 connected to the whole bus. While the firmware is written using [avr-gcc](https://gcc.gnu.org/wiki/avr-gcc) and [avr-libc](https://www.nongnu.org/avr-libc/user-manual/overview.html), the Arduino bootloader is kept in place to allow for firmware upload via the USB cable. The same cable is connected to the PC and acts as a serial interface for communication during the debugging session.

# Schematic

![image](https://github.com/andrenho/fortuna-box/assets/84652/56384fa6-3664-4f1c-bf7d-49645c0f46f2)

# Construction

Top view:

![image](https://github.com/andrenho/fortuna-box/assets/84652/765bcfd9-b93b-4511-8870-e061b4387d54)

Bottom view:

![image](https://github.com/andrenho/fortuna-box/assets/84652/ef864a8c-741c-495b-aa7e-77dc0285eaa5)
