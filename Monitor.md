The monitor provides a way for users to interact with the internals of the computer.

To enter the monitor, just call:

```
    rst 0x8
```

Once inside the monitor, the following commands can be issued:

Example command | Action
----------------|-------
`4f`            | Show data in memory location
`4f.5a`         | Show data between memory locations
`30:a0`         | Write data to memory location
`:a1 a2 a3`     | Continue writing multiple bytes to memory location
`1000 r`        | Jump to address and run (exit monitor)
`5 i`           | Read from I/O port
`5:6a i`        | Write to I/O port

### State machine for monitor

```mermaid
stateDiagram-v2
    [*] --> addr : hex
    [*] --> wait_for_values : colon
    addr --> PRINT_RAM : enter
    addr --> wait_for_end_addr : dot
    wait_for_end_addr --> print_ram : hex
    print_ram --> PRINT_RAM : enter
    PRINT_RAM --> [*]
    addr --> wait_for_values : colon
    wait_for_values --> WRITE_TO_RAM : hex
    WRITE_TO_RAM --> WRITE_TO_RAM : hex
    WRITE_TO_RAM --> [*] : enter
    addr --> wait_for_jmp : r
    JUMP --> [*]
    wait_for_jmp --> JUMP : enter
    addr --> wait_for_io : i
    wait_for_io --> INPUT : enter
    INPUT --> [*]
```
