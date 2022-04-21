## Ver 7

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/x1.jpg)

- https://easyeda.com/editor#id=8384393150b147a79c794b78886917d1|c5e3f76b1960488e92af095fc1e68dca
- 2 errors on 6850 cct now corrected 
- pcb files updated for fix

- last batch of pcbs had this error; easy to fix
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/errata-1.png)

## Ver 6
## Ver 5
## Ver 4
## Ver 3
## Ver 2
## Ver 1




## ASM80 
- http://asm80.com runs generic but is a customizable emulator for CPU + memory + serial terminal. see config file. 
- https://manual.asm80.com/directives. 
- default compiles to bin to 64K size. 
- Reduce by using 
```
.binfrom 0000h
.binto 0130h
```

## OshonSoft IDE
- to trim code length insert this
```
Define RAMEND = 4095
```
compile to .obj (binary) which (normally) is the same as .hex file


## EPROM emulator 
- you can use an EEPROM, fast to erase and reprogram but you can use a EMU form Ben
- https://github.com/SteveJustin1963/tec-EMU-BG 
- a https://github.com/OliviliK/STM32F103/wiki/F103CB piggy backs onto the EMU
- its default boots to tec-1 monitor or your uploaded your own code from pc then runs from 0000.
- when you upload your code it executes it right away, a system reset goes back to the monitor.
- The EMU board plugs into the ROM socket
- code is uploaded via USB cable from your pc. when inserted it will activate PnP and auto install drivers for the EMU. 
- there maybe extra steps to get it to work in win10, but win7 will work first go. 
- USB connections and ports must be healthy
- the micro usb connector on the EMU is VERY easy to break off, do not stress the joint.
- open a DOS box (C:\cmd) then load your code with Bens .bat file run. The bat file calls a python script to load all the code. 

## Cable
- the tec-APUS uses TTL serial not RS-232, use a usb to serial-TTL cable
- it has a TTL to USB bridging chip inside eg FT232R or PL2303TA and also emulates a virtual com port via a PnP driver load. 
- When the USB end goes into pc's USB, it will activate PnP and windows will auto install drivers and creates a virtual com port 
- run C:\mode to check for the com port number. 
- or convert TTL to real RS-232 levels with a converter chip ie MAX232, u can install it to the tecAPUS pcb 
- connect the TTL or rs232 lines of tx, rx, gnd lines to the tec-APUS and other end to usb or db9 or db25 pin port.
- On the USB to TTL cable, the TTL end presents 
```
Red=+5V
Black=GND
White=RXD
Green=TXD
```
- but RTS, CTS, DSR are not there on a cheap cables, from the chip inside the lines are not presented and are not needed for this project. 
- Some current limit resistors are a good idea on tx and rx lines but not needed. 
- do loopback test on the cable, short TX to RX (white-green), typing anything.. It should echo back at any baud speed.


## Terminal
Then run a terminal app to generate ascii text such as
- https://www.putty.org/    
- https://www.chiark.greenend.org.uk/~sgtatham/putty/
- tera term, best

## code ideas
- Grant Searl solution. look at the loader in Searls msbasic rom. It sets up a sort of bios based on the 6850 serial io


## alternative older parts
- CM603 Gold / Ceramic Pravetz ACIA Interface Adapter 1MHz IC MC6850P Motorola. about $12
 
 

## other io ports for the tec-1
- https://github.com/SteveJustin1963/tec-IO
- https://github.com/SteveJustin1963/tec-RELAY
- https://github.com/SteveJustin1963/tec-DAT
- https://github.com/SteveJustin1963/tec-EMU-BG
- https://github.com/SteveJustin1963/tec-SERIAL-BG
- https://github.com/SteveJustin1963/tec-SIO-BC
- https://github.com/SteveJustin1963/tec-BIT-BANG and the CJ port mod
- https://github.com/SteveJustin1963/tec-SERIAL-LOAD
- serial in https://github.com/SteveJustin1963/tec-Southern-Cross-Computer
- https://www.facebook.com/groups/623556744820045/posts/1139514603224254/




## Ref
- https://github.com/SteveJustin1963/tec-MINT
- https://github.com/jhlagado/firth
- https://github.com/yesco/ALForth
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




