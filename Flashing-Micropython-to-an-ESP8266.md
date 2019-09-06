1. Connect the board to your computer via USB
2. Find out what the port number is. The procedure varies per operating system.
    * On Windows you can use the Device Manager and look in the Ports tab. It may look like "USB-SERIAL CH340 (COM17)". In this example the COM17 is what you need. But the 17 can be any number.
    * On WSL under Windows you still look up using Device Manger. You will find COMxx. You then need to use /dev/ttySxx. SO perhaps /dev/ttyS17.
    * **TBD - Add other port schemes for Linux generic, Linux RasPi and Mac addressing**
3. Make sure you have python 3 on your computer. Test this with typing "python -V". Is should respond with "Python 3.x.y". If you don't have it, get it installed.
4. Get esptool.py and firmware-combined-<some version>.bin on your computer from github.com/sensemakers/micropython/sma8266a_python 