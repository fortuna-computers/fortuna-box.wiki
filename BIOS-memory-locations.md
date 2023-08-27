Location | Contents
---------|---------
`0000`   | (Startup) Set stack and jump to initialization
`0008`   | RST 08h - jump to monitor
`0066`   | NMI interrupt - called by the debugger to get register contents
`00A0`   | System call table
`...`    | System calls
`...`    | Initialization code
`...`    | Monitor