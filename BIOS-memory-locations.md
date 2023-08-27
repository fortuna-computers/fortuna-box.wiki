Location | Contents
---------|---------
`0000`        | (Startup) Set stack and jump to initialization
`0008`        | RST 08h - jump to monitor
`0066 ~ 007F` | NMI interrupt - called by the debugger to get register contents
`0080`        | System call table
`...`         | System calls
`...`         | Initialization code
`...`         | Monitor
`2000-2016`   | RAM - debugger NMI
`2020-20BF`   | RAM - monitor