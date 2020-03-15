Welcome to the 16.3-tecAPUS wiki!
The tecAPUS Arithmetic and UART addon for the TEC-1.
    

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/am9511%20logo.png)
![](https://github.com/SteveJustin1963/16.3-tecAPUS/blob/master/pics/mathsymbols.png)
 
## Abstract
APU, UART, 9511, 6850, Floating-point
 
## Introduction
A PCB add-on for the TEC-1 with Arithmetic Processing Unit using the AM9511 and a 6850 (MC68B50P) Serial I/O Controller (DIP-24) UART.
"The Am9511 Arithmetic Processing Unit (APU) is a monolithic MOS/LSI device that provides high performance fixed and floating point arithmetic and a variety of floating point trigonometric and mathematical operations. It may be used to enhance the computational capability of a wide variety of processor-oriented systems." (data sheet)” . “The best part of this chip is it’s still available and cheap”.

## Observe and Question
Not only do we need a serial port to talk to tecFORTH aka Johns Firth of Forth, assuming that's the easy part (never is), we want to also speed up math functions in forth as we lose some speed running Forth. Did I mention all the code becomes very small and efficient. 

## comparisons of CPU speed (ref1); 
* Z80, 0.580 MIPS at 4.000 MHz
* 6502, 0.430 MIPS at 1.000 MHz, if this was 4 times fast, then is it better than the Z80? well no, Z80 has a better instruction set, maybe..
* 6809, 0.420 MIPS at 1.000 MHz, better instruction set for sure, well look at this in https://github.com/SteveJustin1963/tec-6809
* 8086, 0.330 MIPS at 5.000 MHz, forget it
* 8051, one instruction per clock cycle, at 50 MHz, 50 Mips, impressive but ...


## Theory - testable
* Z80 mips correlate to maths ASM code speed, passing maths code to 9511 will speed up effective mips. Running maths in asm code uses a lot of ram, coding in forth WILL reduce ram a lot and make coding easier!
* Access Floating point and transcendental calls, changes and simplifies algorithms
* Easier to use https://github.com/SteveJustin1963/tec-FORTH-SCIENTIFIC for complex maths

AM9511 features
* 14 floating point instructions, 32 bit double precision
* ADD, SUB, MUL, DIV, SIN, COS, TAN, ASIN, ACOS, ATAN, LOG, LN, EXP, PWR 

 
## Prediction
* Reduced CPU cycles ASM vs Forth + 9511
* Reduced RAM use

 
## Method
1. Use GS design, adapt to TEC-1
* draw in easyEDA, share
2. Breadboard
* wire up
* connect to tec-1
* smoke test

3. Serial test
* compile echo-Z80
* transfer over EMU
* loop test, USB-TTL cable
4. Firth test
* compile Firth
* transfer over EMU
* run Firth commands to terminal
5. 9511 test
* compile 9511 code
* transfer over EMU
* run test
6. logic analyser on pins


## Test Journal
1. Use GS design, adapt to TEC-1
* use GS design per Firth readme.md
* https://easyeda.com/editor#id=6a84959be4ed48d0b693eae5d268a4dd
* check missing lines, done. 

2. Breadboard
* wire up, connect to tec-1. 
  * solder control lines to block of 20 above the speed pot, from jumper points over to block of 20. 
  * 1=/INT (white square), which pins is 2? 
  * read https://github.com/KiCad/kicad-library/issues/1451. 
  * found short cct's between pin 1-2, 3-4, etc. cut stupid links. board damaged. repairing.  
  * connect tec-APUS to tec-1. lifted tracks. repairing 
  * i need to plug EMU into the expansion sock and also draw all those pins over to the breadboard, can't do both, need jumper pin rows off top of EMU.
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4209.jpg)
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4213.jpg)
*  I need to run /IORQ into the 6850 inverted, there's no pin on the pcb, has the 4049 or your 4mhz plug in got a free inverter. The 6850 takes active high. guessing yes. 
* BG; "4049 has 2 free, my board, none . solder the 4049 to my board and lift the gates you need. keep all outputs lifted too and all unused either soldered to the board or vcc/gnd. or Its nothing a BC547 and two resistors couldn't handle."
* now I am worried the clock is too slow for baud rate. ques to JH; hi what baud rate is ur test or what clock speed is it based on ? i am pinching an inverter from the 4049 but my clock there is so low.
* JH; "the code doesn't specify. The receiver is interrupt driven and the output will be as far as possible. Are you using the xtal clock? I think 4 MHz should be able to achieve 56k baud. Check out the Grant Searle page, for example his ms basic rom which has similar code".
  
* powered up from EMU and the 6850 drained all the current and its buzzed the power rail, bad sound in speaker.
* https://youtu.be/SsekAw4Nzeg
* here a problem, the breadboard rails don't run the length. made in china!
 ![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4216.jpg)

* moved wiring around, tec-1 boots nice, no strange sounds, all smooth, 
* breadboard wiring finished

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4217.jpg)
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4218.jpg)

* USB-TTL cable (has FT232R or PL2303TA) from ebay
  * 4 wires, Red=+5V, Black=GND, White=RXD, Green=TXD (ignore RTS, CTS, DSR)
  * current limit resistors ignore
  * PnP loads drivers, verify.. pass
  * message COM10 appears..good
  * or see device manager or >cmd >mode ..pass
  * Loopback test, load putty, link TX-RX (white green) cable, typing ..echo to screen..pass !
  * connect cable TX, RX,5v,gnd on 6850. powered up, oops powered up from USB. disconnect usb.


3. Serial test
* compiled echo-Z80 https://github.com/jhlagado/echo-Z80   with    SERIALMODE      equ 6850
* compile creates .lst, .hex. file is intel hex files
* http://www.keil.com/support/docs/1584/ 
* need .bin file. 
* white list the site asm80.com
* select "Download BIN", then main.z80.bin downloaded to pc. 
* also "Download SNA" and "Download TAP" appear there, 
* SNA looks like https://www.reviversoft.com/file-extensions/sna 
* TAP looks like a tape file format https://www.worldofspectrum.org/formats.html. 
* made the bin file https://github.com/SteveJustin1963/tec-APUS/blob/master/6850%20test/echo.bin..pass
* transfer over EMU
* https://github.com/SteveJustin1963/tec-ROM-EM-BG
![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/load-drive.png)

* load driver and transfer ECHO file..worked..pass
* placed emu into ram...wrong...needs to go in rom socket
* BG; 
  * eprom socket is 0000-07FF, 
  * RAM is 800-0FFF, 
  * expansion socket is 1000-17FF, 
* you need RAM, the eprom emulator only emulates the eprom, 
* if you fit the emulator in the eprom socket, it will place your code from 0000, 
* when you code in the assembler, you'll usually want to tell it where your code is originating, 
* [with john's code] You'll need to get in touch with him, unless you have my serial board? not sure how that circuit works, haven't looked at it or the code, maybe start small to confirm the emulator is all good?  
*
* moving to rom socket, loose power means i have to reload the emu again ..yes
* BG yeah, it'll default to the mon1b/2 roms internally, that is the monitor running. if you have the reset line soldered to my emulator, and you load a rom to it, it'll restart and load the new rom, ok so whatever you pushed to it, is running, 
it'll default to the mon1b/2 roms internally 
* reboot, load echo, ...good
* putty, shows nothing, 
* ask JH, emu code loaded, 6850 all wired in, putty running 9600, nothing echo back, i press a key down there is soft clicking in spk and leds faintly flash.
* JH It should print out "Echo 2020" at the start.
* run ECHO, load..yes
* check USB-TTL cable to 6850 port tx rx ..yes
* putty com 11, nothing echo, hold key down, soft piping on speaker and all leds soft flashing 
* JH I'm operating in the dark and so are you, So following the Grant Searle circuit and using a xtal clock. Still nothing. I guess we need even simpler software. It sounds like the interrupt is working, And something is moving on the bus that is clicking the speaker, If the output doesn't work then you won't be able to echo the input, So the thing to work on is getting the initial text to print out, ie. Echo 2020.
* what's the baud rate?
* JH I don't know. Nothing I've seen mentions the baud rate. In theory handshaking should be handling it. So you've connected to a USB?
* yep, usb to ttl cable driver loads as com11, changes but it's ok, loop test end of cable on itself worked. no Resistors in the line, straint onto tx tx of 6850, BG emu loaded ok, maybe async needs baud hard set, autoboarding is fancy code
* JH Basically the circuit is the same as the Grant Searle one used to boot basic, Not sure what the settings are for the coms, number of bits, parity etc but this is Probably not the issue. 
* JH So check out any debugging 6850 for rc2014. I'm not convinced the ACIA is working yet. Do you have a logic probe Better still an oscilloscope. [yes both] You should see bits on the line. You can see the code does the right thing in the emulator. Unfortunately that's a simplified scenario. We could write a much simpler program that just wrote to the output some characters. Classic problem of too many things to go wrong, too many variables. And I guess the 6850 is good.
I'll make a program tonight which just outputs a single char over and over. If you can see that then we move on to input. 
It will be extremely simple so you could modify it. [I press reset on the tec-1, nothing ? hung code ?] It should do nothing. It doesn't have a monitor. [ok] We can add code to display stuff but the idea is to be really simple.
* JH One possible issue is the RAM_SIZE was set too big. Unless you changed it it was set to 64K - ROM_SIZE. It should have been much lower like 2K. This is an issue because the stack pointer is set to the end of ram, i.e that would be a crash. Set it for a 2K ROM and 2K RAM. i.e.  

> ROM_SIZE        equ     $800

> RAM_SIZE        equ     $800

* I would have seen a problem if I had set the emulation file correctly to reflect the memory map of the TEC-1. For emulation in asm.80, the mycomputer.emu file should have the lines 

> memory.rom.from 0x0000

> memory.rom.to 0x7ff

> memory.ram.from 0x800

> memory.ram.to 0x1000

* This may not solve the problem but it's one source of bugs. ALSO I created another file in the same file. It does one thing: prints "Hello World!" over and over. simple.z80
  * left: main.z80
  * right: simple.z80
* btw I changed the name of "simple.z80" to "hello.z80"

## reflect on last steps
* is the breadboard reliable? it has loose connections, inserting wires disturbes previous connecitons, pin ends if different splay clamp to different width, causeing thinner pins to intermitant
* making veroboard version

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4233.jpg)
 
* change to 4049 16pin, not 7404 14 pin, cct updated
* GS design CTS is GND, am not using max232 but direct usb-ttl cable, output from 6850 RTS is floating. need to pull? read http://www.summitdata.com/blog/uart-flow-control-rtscts-necessary-proper-operation-wireless-modules/
* says; "throughput that is lower than the throughput of the UART (baud rate, parity, and stop bits) setting or the risk of potential data loss or module reset is accepted by the developer, then the CTS input line can be pulled to 0v/Gnd [GS design] and RTS output line allowed to float ".. ok leave float
* retest same code, same result

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/143650.png)
* trying hello.z80
* C:\Users\steve>"C:\Users\steve\Documents\Talking Electronics\tec-EMU-BG\rar-file
s\z80upload.exe" "C:\Users\steve\Documents\Talking Electronics\tec-APUS\echo\hel
lo.z80.bin"
USB Hardware not found

C:\Users\steve>
* Ask BG; 
* i dont know why driver for emu wont load, i reload driver, says uptodate, but error says not working, Windows has stopped this device because it has reported problems. (Code 43)
* BG What windows version?
* 7 64 bit, worked yeserday and this morning
* BG What's it say in device manager? Did you change the firmware file at all? Yes you changed the firmware? 
* is that the driver for emu?
* BG The firmware file I uploaded. If you didn't download it then that's not the issue
* nope, i didnt, emu boots 0900 and 0800
* BG Same USB port? Usb2.0?
* yes
* BG And the cable is fine / USB socket not torn off?
* still sitting on bench, no mechanical stress
* BG Perhaps unplug it from the pcb? Very unusual. The CPU is running so it must be the USB port or cable
* ill unistall and redoit, it just cant see hw. i noticed at some stage it would not reboot, i had to cycle the pc psu
* BG If it's not in device manager, the software won't talk to it. Try in another PC? You could also probe resistance from the USB cable to the maple board
* ok trying
* BG Oh dual power?, Power the emu first
* power only coming into emu
* use USB trace tool [not wireshark lol],  try https://freeusbanalyzer.com/ , [or  http://www.sysnucleus.com/]
* disconnect usb hub and put emu direct to pc usb, it works! see usb message diver load ok. wtf. put hub back in, and it still works. omg. flaky.
* skip usb trace
* trying hello.z80 again...fail
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/314953.png)

* remove hub, same problem, put back in
* power up emu, no boot, soft click in speaker, blue light flashthen off on emu, no rom load, all leds off
* pull all out, replace emu with standard rom, and standard power, 12v...pass
* pull rom, put emu back with no connections, no usb, and standard power, 12v...pass..boots 0800
* pull emu out, sit on bench and connect usb to pc, see if driver loads...nope.. not sure this is right.. ignore
* put emu back with usb... "usb not recognised"..fail..dont trust anymore..BG to test..send back ? 
  * this is the micro controller on the EMU, later hack in to see whats going on..
![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/IMG_4236.jpg)
see https://github.com/OliviliK/STM32F103/wiki/F103CB

* pull all out, replace emu with standard rom, and standard power, 12v...fail !!!! omg.. something else
* buzz out usb sock...pass, power up 12v, now works. wtf.
* ic sockets and push in wires fall out, rewire breadboard, at least its spring clamps the wire tip

* ask BG;
  * i cant get my standard rom to boot, i think ive cooked something. if i pull the rom aram clock runs4mz, put back in clock is 2.00538. do u have a diagnostic i can run on the emu to see if its ok ?

* next; replace expansion port with  4 x 6 Pin 11mm Stackable Header Socket [Altronics - P5380] 
xxxxxxxxx last entry  xxxxxxxxxxxxxxxxxxxxxx
* connect breadboard cct to tec1
* hand enter hello.z80 hex into tec-1




4. Firth test
* compile Firth, back .bin
* transfer over EMU
* run Firth commands in terminal

5. 9511 test
* compile test 9511 code, make .bin  
  * https://github.com/SteveJustin1963/tec-APUS/blob/master/9511.asm.
* transfer over EMU
* run tests

 


## Report, figures, tables
* Speed test
  * ASM code
  * Forth code
  * 9511 code
 
## Results
* Speed test
  * ASM code
  * Forth code
  * 9511 code
 
## Discuss objectively, scientific significance
 
## Conclusion
 
## Acknowledgements
 
## References
ref1 https://en.wikipedia.org/wiki/Instructions_per_second

ref2 https://retrocomputing.stackexchange.com/questions/6835/why-did-ti-8x-calculator-series-use-the-z80-processor

ref3 https://archive.is/2015.07.14-173053/http://sgate.emt.bme.hu/patai/publications/z80guide/part4.html

http://www.andreadrian.de/oldcpu/Z80_number_cruncher.html

http://www.cpushack.com/2010/09/23/arithmetic-processors-then-and-now/

https://sourceforge.net/projects/realterm/files/Realterm/2.0.0.70/

## Iterate, new hypotheses or predictions
other chips to try ?


 
# Software
https://gist.github.com/jhlagado/1e13592eb960ebf51b1f03d92b513d65?fbclid=IwAR3TMQrLdt7XEVX5LBaR_A39m542dwm0wIp5AXCRv4Ern9mq87VFVXVwxx0

## Chat
https://docs.google.com/spreadsheets/d/196W4LSZB3WT3BBj0CI_23vvdlKwxeybq7q1GpcKLlhA/edit#gid=286958434




