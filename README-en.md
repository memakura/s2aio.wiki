[(Japanese)](./)

# s2aio Installer
Control Arduino from Scratch 2 offline editor

![s2aio](https://github.com/memakura/s2aio/blob/msi_installer/icons/ScratchArduino.png)
- Use MrYsLab s2aio
- Python is not required

## Installation
1. Install FirmataPlus: Download libraries.zip from https://github.com/MrYsLab/pymata-aio/tree/master/FirmataPlus, and extract it under your Arduino library folder (e.g., c:\users\<username>\Documents\Arduino)
1. Install s2aio using msi installer [(Download)](https://github.com/memakura/s2aio/wiki/s2aio-1.12-amd64.msi)
1. Set COM port number
    1. Check your COM port for Arduino using Arduino IDE or Device Manager (assume the port is COM7 in what follows)
    1. Set "Target" of the property of "s2aio" shortcut on the desktop to `"C:\Program Files\s2aio\s2aio.exe" -p COM7` (default is COM5)

## How to use
1. Arduino Setting
    - Open StandardFirmataPlus and write it to Arduino
1. Scratch2 Setting
    1. Start Scratch2 offline editor
    1. Click "File" by pressing "Shift" key, and select HTTP extension
    1. Select "C:\Program Files\s2aio\00scratch\s2aio_EN.s2e"
1. Start s2aio by clicking the shortcut on the desktop

## Troubleshooting
- In case the window closes suddenly
    - Check if other s2aio window is still open.
    - If the problem cannot be solved, change the "Target" of the shortcut to `cmd /k "C:\Program Files\s2aio\s2aio.exe" -p COM7` and check the message. 

## License and copyright
- GPL3.0
- Original s2aio: copyright (c) Alan Yorinks
