Install dependencies:

* Python 3
* [pySerial](https://github.com/andrenho/fortuna-box.git)

Build emulator server:

```sh
cd debugger/emulator
make
```

Running:

* Run emulator server in `debugger/emulator`: `./fortunabox-emulator` (this will print the serial port number)
* Run debugger in `debugger`: `./debugger.py -p SERIAL_PORT SOURCE_CODE`

The emulator was tested in Linux and MacOS - not in Windows.