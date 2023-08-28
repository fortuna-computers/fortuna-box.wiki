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
`r 1000`        | Jump to address and run (exit monitor)
`i 5`           | Read from I/O port
`o 5:6a`        | Write to I/O port

### State machine for monitor

```mermaid
stateDiagram-v2
    [*] --> addr : hex
    addr --> PRINT_MEM : enter
    addr --> PRINT_MEM : dot+hex+enter
    addr --> WRITE_MEM : colon+hex+enter
    PRINT_MEM --> [*]
    WRITE_MEM --> [*]
    [*] --> write_values : colon
    write_values --> WRITE_MEM2 : hex
    WRITE_MEM2 --> write_values
    write_values --> [*] : enter
    [*] --> RUN : r+hex+enter
    [*] --> INPUT : r+hex+enter
    [*] --> OUTPUT : r+hex+colon+hex+enter
    RUN --> [*]
    INPUT --> [*]
    OUTPUT --> [*]
```
