## IDE
### asm80.com
-reduce code size  
```
.binfrom 0000h
.binto 0130h
```
### OshonSoft IDE
- trim code length insert 
```
Define RAMEND = 4095
```
compile to .obj (binary) which normaly is the same as .hex file


### EPROM emulation
- instead of burning a ROM, use Bens ROM emulator
- https://github.com/SteveJustin1963/tec-EMU-BG 
- its boots with tec-1 monitor code 
- or your uploaded your own code, runs from 0000
- when you upload it executes it right away, a system reset goes back to the monitor.
- The EMU board plugs into the ROM socket
- code is uploaded via USB cable from your pc.
- When the USB cable end goes into the pc, it will activate PnP and windows shud auto install drivers for the EMU. 
- there maybe extra steps to get it to work in win10, but win7 will work.
- then load your code with Bens .bat file run in a DOS box, it calls a python script to load the code. run C:\cmd from dos.

### Cable
- unless you have a raw serial or com port, use a usb to serial-TTL cable
- it has a TTL to USB bridging chip inside eg FT232R or PL2303TA and also emulates a virtual com port via a PnP driver load. 
- When the USB end goes into pc's USB, it will activate PnP and windows will auto install drivers and creates a virtual com port 
- run C:\mode to check for the com port number. 
- or convert TTL to real RS-232 levels with a converter chip ie MAX232, u can install it to the tecAPUS pcb 
- connect the TTL or rs232 lines of tx, rx, gnd lines to the tec-APUS and other end to usb or db9 or db25 pin port.
- On the USB to TTL cable, the TTL end presents Red=+5V, Black=GND, White=RXD, Green=TXD, but RTS, CTS, DSR are not there on a cheap cables, from the chip inside the lines are not presented and are not needed for the PCB. Some current limit resistors are on the tx and rx lines for protection. You can do loopback test on the cable, so short out TX to RX (white green), typing anything.. It should echo back.


### Terminal
Then run a terminal app to generate ascii text such as
- https://www.putty.org/    
- https://www.chiark.greenend.org.uk/~sgtatham/putty/
- tera term, best

uses https://github.com/OliviliK/STM32F103/wiki/F103CB

## 5 to 12v step up
https://easyeda.com/Little_Arc/MT3608

## code
Grant Searl solution. look at the loader in Searls msbasic rom. It sets up a sort of bios based on the 6850 serial io

## ASM80 Emulators
- Barebone emulator, or “generic emulator”, is a customizable emulator of CPU + memory + serial terminal. You can configure it by simple config file. 
- compiles tp bin as 64K. reduce by using .binfrom and .binto directives. See https://manual.asm80.com/directives.
```
.binfrom addr
.binto addr
```

## ordered a CM603 Gold / Ceramic Pravetz 
ACIA Interface Adapter 1MHz IC MC6850P Motorola. Never Used “Pulls from Unused Military Equipment”. 
US $8.79 / AU $12.36



 
 

### other io
* https://github.com/SteveJustin1963/tec-IO
* https://github.com/SteveJustin1963/tec-RELAY
* https://github.com/SteveJustin1963/tec-DAT
* https://github.com/SteveJustin1963/tec-EMU-BG
* https://github.com/SteveJustin1963/tec-SERIAL-BG
* https://github.com/SteveJustin1963/tec-SIO-BC
* https://github.com/SteveJustin1963/tec-BIT-BANG and the CJ port mod
* https://github.com/SteveJustin1963/tec-SERIAL-LOAD
* serial in https://github.com/SteveJustin1963/tec-Southern-Cross-Computer
* https://www.facebook.com/groups/623556744820045/posts/1139514603224254/



## References
- https://github.com/feilipu/yaz180
- https://en.wikipedia.org/wiki/Instructions_per_second
- https://retrocomputing.stackexchange.com/questions/6835/why-did-ti-8x-calculator-series-use-the-z80-processor
- https://archive.is/2015.07.14-173053/http://sgate.emt.bme.hu/patai/publications/z80guide/part4.html
- http://www.andreadrian.de/oldcpu/Z80_number_cruncher.html
- http://www.cpushack.com/2010/09/23/arithmetic-processors-then-and-now/
- https://sourceforge.net/projects/realterm/files/Realterm/2.0.0.70/
- https://feilipu.me/2017/02/22/characterising-am9511a-1-apu/
- https://github.com/z88dk/z88dk/tree/master/libsrc/_DEVELOPMENT/target/yaz180/device/am9511a
- https://github.com/SteveJustin1963/z88dk/tree/master/libsrc/_DEVELOPMENT/target/yaz180/device/am9511a




