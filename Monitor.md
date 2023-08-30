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
`i 5`           | Read from I/O port
`o 5:6a`        | Write to I/O port
`r 1000`        | Jump to address and run (exit monitor)
`x`             | Return from monitor

### State machine for monitor

```mermaid
stateDiagram-v2
    [*] --> addr : hex
    [*] --> mem_write : colon
    addr --> PRINT_MEM : enter
    addr --> mem_read : dot
    addr --> mem_write : colon
    mem_read --> PRINT_MEM : hex+enter
    mem_write --> WRITE_MEM : hex
    WRITE_MEM --> WRITE_MEM : hex
    PRINT_MEM --> [*]
    WRITE_MEM --> [*] : enter
    [*] --> run: r
    run --> RUN : hex+enter
    [*] --> input : i
    input --> INPUT : hex+enter
    [*] --> output : o
    output --> OUTPUT : hex+colon+hex+enter
    RUN --> [*]
    INPUT --> [*]
    OUTPUT --> [*]
    [*] --> EXIT_MONITOR : x+enter
    EXIT_MONITOR --> [*]
```
