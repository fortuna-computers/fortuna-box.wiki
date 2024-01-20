* [Installing and running the emulator](https://github.com/andrenho/fortuna-box/wiki/Installing-and-running-the-emulator)

## Boards

* [CPU board](https://github.com/andrenho/fortuna-box/wiki/CPU-board)
* [Memory board](https://github.com/andrenho/fortuna-box/wiki/Memory-board)
* [Serial board](https://github.com/andrenho/fortuna-box/wiki/Serial-board)
* [Storage board](https://github.com/andrenho/fortuna-box/wiki/Storage-board)
* [Video board](https://github.com/andrenho/fortuna-box/wiki/Video-board)
* [Debugger board](https://github.com/andrenho/fortuna-box/wiki/Debugger-board)

## BIOS

* [Monitor](https://github.com/andrenho/fortuna-box/wiki/Monitor)
* [System calls](https://github.com/andrenho/fortuna-box/wiki/BIOS-system-calls)

## Hardware Specification

### CPU

* Upon initialization, the CPU will start running the BIOS code at address `0x0`.

### Memory

* The memory map is as follows:

![image](https://github.com/andrenho/fortuna-box/assets/84652/0fc506a3-d736-4df5-9dd0-e5222e320564)

  * The **BIOS** is contained between `0x0000` and `0x1fff`.
  * The **shared memory** (between `0x2000` and `0x3fff`) is accessible from any bank. This can be used for storing variables when an application spans more than one memory bank. Positions between `0x2000` and `0x23ff` are reserved for the BIOS.
  * The **upper memory** (between `0x4000` and `0xffff`) can be bankswitched in 8 different memory banks.
  * If the register **RAMONLY** is active, then the whole 64kB of memory can be accessed as a single RAM. This is meant primarily to be used by CP/M, but can be used for other pourposes as well. If this mode is activated, backswitching will not work.

### I/O

The I/O ports are as follows:

 Port   | Direction | Description 
--------|-----------|-------------
 `0x00` | Output    | Configure memory manager (bits 0~2: memory bank, bit 3: RAMONLY)
 `0x01` | Output    | Write to the config register in 68B50
 `0x01` | Input     | Read from the state register in 68B50
 `0x02` | Output    | Transfer byte to SDCard
 `0x02` | Input     | Read last byte sent by the SDCard
 `0x05` | Output    | Write to the serial line (TX)
 `0x05` | Input     | Read from the serial line (RX)

## Bus

This is the pinout of the bus:

![image](https://github.com/andrenho/fortuna-box/assets/84652/40eb9bf3-0548-4f1d-bac3-b5c36b1ca882)

CPU, memory and debugger use all ports of the bus. Other peripherals (such as serial and storage) use only ports A, B, C and G.

## Advanced

* [Communication protocol](https://github.com/andrenho/fortuna-box/wiki/Communication-Protocol) between the PC debugger client and server, and the debugger board
* [Uploading the debugger firmware](https://github.com/andrenho/fortuna-box/wiki/Uploading-the-debugger-firmware)
* [BIOS memory locations](https://github.com/andrenho/fortuna-box/wiki/BIOS-memory-locations)