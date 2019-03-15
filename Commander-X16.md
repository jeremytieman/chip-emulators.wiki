Description
***
The Commander X16 (prototype) is an 8-bit computer designed to learn low-level computer hardware and software. It is being designed and developed by The 8-bit Guy (David Miller) and his selected group of engineers.

Design
***
The main processor is the [Western Design Center 65c816](http://65c816.com/wdc/) ([Wikipedia](https://en.wikipedia.org/wiki/WDC_65816/65802)). The main sound chip will be two [General Instrument AY-3-8910](https://en.wikipedia.org/wiki/General_Instrument_AY-3-8910). For video output, the computer will use the Gameduino 1, with SPI as the communication protocol between the main processor and the Gameduino. For keyboard and mouse connections the system will use PS/2 ports. There will also be an open RS-232 DB-9 port. For game controllers, the system will use SNES ports.

Memory Map
***
There will be multiple banks of memory, each bank being 64 KB in size, with a total of 1 MB of memory. Bank zero will contain RAM from $0000 - $07FF for use by direct page, KERNEL, and BASIC. From $0800 - $0FFF will be the I/O device mapping. General RAM will exist from $1000 - $7FFF, with $7000 - $7FFF specifically set aside for the stack. Finally, $8000 - $FFFF will be the KERNEL area. This will either be ROM or RAM. At startup, the default action will be for the ROM to copy itself to RAM then disable itself to enable full speed.

Bank one has two parts. The first 32 KB will be RAM or one of up to 16 ROM slots which can be flashed with various utilities or programs. Even when is it RAM it can be write-protected to act as ROM. The upper 32 KB will be mapped to the Gameduino.

All remaining banks are RAM. All addressable space above 1 MB is treated as bus expansion. It operates at reduced speed and supports DMA.