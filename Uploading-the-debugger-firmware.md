* Connect the USB cable from the computer to the debugger board
* Check the USB port initialized in the computer. It should be something like `/dev/ttyUSB0` on Linux, or `COM7` on Windows.
* Go to `firmware/debugger` and type `make test-connection` to make sure that the connection is working.
* `make upload` will compile the firmware and upload it to the board.