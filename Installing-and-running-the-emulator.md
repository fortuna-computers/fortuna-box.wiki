Install dependencies:

* Python 3
* [pySerial](https://github.com/andrenho/fortuna-box.git)

Build emulator server:

```sh
cd debugger/emulator
make
```

Running:

* Run emulator server in `debugger/emulator`:
```sh
./fortunabox-emulator    # this will print the serial port number
```

* Run debugger in `debugger`: 
```sh
./debugger.py -p SERIAL_PORT ../bios/bios.z80
```

* Access the emulator on the browser: http://localhost:8000

The emulator was tested in Linux and MacOS - not in Windows.