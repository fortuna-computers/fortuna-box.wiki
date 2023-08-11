![image](https://github.com/andrenho/fortuna-box/assets/84652/a5cc761e-7eb3-48c2-977a-fc875326a133)

# Description

This board provides a maximum of 392 kB of usable RAM, plus an additional 8 kB of ROM. The ROM is not writable from the Z80, but it can be written with the debugger (by using the `~ROM_WE` line).

The memory is distributed in the following map: 

![image](https://github.com/andrenho/fortuna-box/assets/84652/0fc506a3-d736-4df5-9dd0-e5222e320564)

  * The **BIOS** is contained between `0x0000` and `0x1fff`.
  * The **shared memory** (between `0x2000` and `0x3fff`) is accessible from any bank. This can be used for storing variables when an application spans more than one memory bank.
  * The **upper memory** (between `0x4000` and `0xffff`) can be bankswitched in 8 different memory banks.
  * If the register **RAMONLY** is active, then the whole 64kB of memory can be accessed as a single RAM. This is meant primarily to be used by CP/M, but can be used for other pourposes as well. If this mode is activated, backswitching will not work.

Switching between memory banks can be done through an I/O write to port `0x00`. The first 3 bytes set the bank. For example, the following code changes to bank 5:

```nasm
    ld   a, 0x5
    out  (0x0), a
```

To activate the **RAMONLY** mode, bit 4 of port `0x00` can be written to (1 - activate, 0 - deactivate). For example, this will activate the 64kB or RAM:

```nasm
    ld   a, 0b1000
    out  (0x0), a
```

# Schematic

The **AS6C4008-55PCN** IC will provide 512 kB of RAM, being that 392 kB of these are usable. **AT28C256** provides 32 kB or ROM, of which 8 kB are being used (a AT28C64 could be used in its place, but I didn't had one handy).

![image](https://github.com/andrenho/fortuna-box/assets/84652/2b068215-5a4a-4913-a2f7-b988957caed7)

This is a 4-in-1 flip-flop that will keep the current bank (first 3 flip-flops) and the RAMONLY status (last flip-flop).

![image](https://github.com/andrenho/fortuna-box/assets/84652/ca6a7be3-8b16-4f79-8272-142abb1f062c)

This is the logic that controls which location in which memory chip should be accessed, depending on the current bank and the RAMONLY status.

![image](https://github.com/andrenho/fortuna-box/assets/84652/39fa91ba-31a2-4ea4-a14b-68021b76f6bc)

# Construction

Top view:

![image](https://github.com/andrenho/fortuna-box/assets/84652/f46c44a2-a123-43ed-9f1d-f373e318c668)

Bottom view:

![image](https://github.com/andrenho/fortuna-box/assets/84652/e7710892-bc5c-408d-8bc4-ad530ba4f409)


