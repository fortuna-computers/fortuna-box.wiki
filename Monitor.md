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
stateDiagram;
    [*] --> Still
```