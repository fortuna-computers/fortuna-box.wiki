System call | Parameters | Description
------------|------------|-------------
`SYS_PUTC`    | A - character | Print character on string
`SYS_GETC`    |            | Input serial char, and place in A
`SYS_GETCW`   |            | Wait until a serial char is available, and place it in A
`SYS_PRINT`   | HL - string | Print a null-terminated string
`SYS_INPUT`   | A - max string size, HL - buffer pointer | Read an input from the user
`SYS_HEXTOINT`| HL - buffer | Read an hex from a string and place the result in DE. HL receives the new buffer.
`SYS_PRINTHEX` | A - number of digits, DE - value | Print the value in hexadecimal format