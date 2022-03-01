## Journal
## EMU board 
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




