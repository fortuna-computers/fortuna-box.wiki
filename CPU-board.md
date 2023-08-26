![image](https://github.com/andrenho/fortuna-box/assets/84652/70c8206f-2cdb-424e-a510-47e66811e221)

# Description

This important board contains the Z80 CPU, the reset circuitry (along with a reset button) and the 7.3728 MHz oscillator for the block. A switch determines if the clock signal is comming from the oscillator (normal operation) or from the debugger.

Additionally, an I/O multiplexer distribute I/O activation signals to other boards.

# Schematic

The reset circuit will keep the reset line low (that is, in reset state) on powerup for the necessary number of clock cycles to happen. It is necessary that some cycles happen with the reset line low for the Z80 to initialize correctly. It also provides a button (and an interface to an external button) so that the reset process can also happen manually.

![image](https://github.com/andrenho/fortuna-box/assets/84652/d8abcd23-d153-487e-9a9f-9c4f10e17244)

This is the Z80 CPU, where most lines are connected directly to the bus. A few lines are pulled up.

![image](https://github.com/andrenho/fortuna-box/assets/84652/4fbc1ef4-3032-42b4-98fd-ec175885a96d)

This circuit provides a switch that determines if the clock signal is comming from the oscillator (at 7.3728 MHz) or from the debugger, where the cycles will happen when the user advances the execution.

![image](https://github.com/andrenho/fortuna-box/assets/84652/7df1d3d7-7647-4b29-adb3-d06a9c6e15ce)

This IC will demultiplex I/O signals that are comming from the CPU, based on the first 2 address lines (A0 and A1), plus the WR line. This combination allows connection of 8 devices (4 for write and 4 for read).

![image](https://github.com/andrenho/fortuna-box/assets/84652/463edf7b-3a56-4c04-9e2c-bd8c81a470ad)

# Construction

![image](https://github.com/andrenho/fortuna-box/assets/84652/07d251bf-5803-43cf-813e-6e6b9eae2177)

![image](https://github.com/andrenho/fortuna-box/assets/84652/59bfd400-fbce-4474-a623-faf482cf4bcc)
