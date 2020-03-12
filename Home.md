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
CPU speed (ref1); 
* Z80, 0.580 MIPS at 4.000 MHz
* 6502, 0.430 MIPS at 1.000 MHz
* 6809, 0.420 MIPS at 1.000 MHz
* 8086, 0.330 MIPS at 5.000 MHz
* 8051, one instruction per clock cycle, at 50 MHz, 50 Mips

Z80 mips correlate to maths ASM code speed, passing maths code to 9511 will speed up effective mips. Running maths in asm code uses a lot of ram, coding in forth may reduce ram, coding task is easier.
 
## Theory - testable
* Using forth and 9511 will be more efficient and easie coding. 
* Access Floating point and transcendental calls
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
* https://easyeda.com/editor#id=6a84959be4ed48d0b693eae5d268a4dd|931a6b1ace9941d0b3c049926cddb5ca
* check missing lines, done. 

2. Breadboard
* wire up, connect to tec-1. 
  * solder control lines to block of 20 above speed pot, from jumper points over to block of 20. 
  * 1=/INT (white square), which pins is 2? 
  * read https://github.com/KiCad/kicad-library/issues/1451. 
  * found short cct's between pin 1-2, 3-4, etc. cut stupid links. board damaged. repairing.  
  * connect tec-APUS to tec-1. lifted tracks. repairing 
  * i need to plug EMU into expansion sock and also draw all those pins over to the breadboard, cant do both, need jumper pin rows off top of EMU.
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4209.jpg)
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4213.jpg)
*  i need to run /IORQ into the 6850 inverted, theres no pin on the pcb, has the 4049 or your 4mhz plug in got a free inverter. the 6850 takes active high. guessing yes. 
* BG; "4049 has 2 free, my board, none . solder the 4049 to my board and lift the gates you need. keep all outputs lifted too and all unused either soldered to the board or vcc/gnd. or Its nothing a BC547 and two resistors couldn't handle."
* now am worried the clock is too slow for baud rate. ques to JH; hi what baurd rate is ur test or what clock speed is it based on ? i am pinching an inverter from the 4049 but my clock there is so low.
* JH; "the code doesn't specify. The receiver is interrupt driven and the output will be as far as possible. Are you using the xtal clock? I think 4 MHz should be able to achieve 56k baud. Check out the Grant Searle page, for example his ms basic rom which has similar code".
 ![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4215.jpg)
* powered up from EMU and the 6850 drained all the current and its buzzed the power rail, bad sound in spkr.
* https://youtu.be/SsekAw4Nzeg
* here a problem, the breadboard rails dont run the length. made in china!
 ![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4216.jpg)

* moved wiring around, tec-1 boots nice, no strange sounds, all smooth, 
* breadboard wiring finished

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4217.jpg)
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4218.jpg)

* USB-TTL cable (has FT232R or PL2303TA) from ebay
  * 4 wires, Red=+5V, Black=GND, White=RXD, Green=TXD (ignore RTS, CTS, DSR)
  * current limit resistors ignore
  * PnP loads drivers, verify.. pass
  * message COM10 loaded..pass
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
  * TAP looks like tape file format https://www.worldofspectrum.org/formats.html. 
* made the bin file https://github.com/SteveJustin1963/tec-APUS/blob/master/6850%20test/echo.bin..pass

* transfer over EMU
  * https://github.com/SteveJustin1963/tec-ROM-EM-BG
![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/load-drive.png)
  * load driver and transfer ECHO file..worked..pass
  * placed emu into ram...wrong...needs to go in rom socket
  * "eprom socket is 0000-07FF, RAM is 800-0FFF, expansion socket is 1000-17FF, you need RAM, the eprom emulator only emulates the eprom, if you fit the emulator in the eprom socket, it will place your code from 0000, when you code in the assembler, you'll usually want to tell it where your code is originating, [using johns code], Oh you're trying that code?
You'll need to get in touch with him, unless you have my serial board? [i made grant searl cct per JH info, i ordered a serial but u said tba] ok, not sure how that circuit works, haven't looked at it or the code, maybe start small to confirm the emulator is all good? " (BG) 
* moving to rom socket, loose power means i have to reload the emu again ? yes
* yeah, it'll default to the mon1b/2 roms internally, that is the monitor running .if you have the reset line soldered to my emulator, and you load a rom to it, it'll restart and load the new rom, ok so whatever you pushed to it, is running, 
it'll default to the mon1b/2 roms internally BG
* reboot, load echo, ...good
* putty, shows nothing, ask JH
* sj, emu code loaded, 6850 all wired in, putty running 9600, nothing echo back, i press a key down there is soft clicking in spk and leds faintly flash.
It should print out "Echo 2020" at the start.
* ill swap tx and rx over. 
JH; I'm operating in the dark and so are you, So following the Grant Searle circuit and using a xtal clock. Still nothing. I guess we need even simpler software. It sounds like the interrupt is working, And something is moving on the bus that is clicking the speaker, If the output doesn't work then you won't be able to echo the input, So the thing to work on is getting the initial text to print out, ie. Echo 2020.
* whats baud rate?
* JH I don't know. Nothing I've seen mentions the baud rate. In theory handshaking should be handling it. So you've connected to a USB?
* sj yep, usb to ttl cable driver loads as com11, chnages but its ok, loop test wrked. no R, straint onto tx tx of 6850, ben emu loaded, async need baud hard set, autoboarding is fancy code
* jh Basically the circuit is the same as the Grant Searle one used to boot basic, Not sure what the settings are for the coms, number of bits, parity etc but this is Probably not the issue.


* run ECHO 
  * loop test from terminal to tec 6850 port via USB-TTL cable.
  * run putty com 11, nothing echo


xxxxxxxxx last entry bar xxxxxxxxxxxxxxxxxxxxxx

 v


4. Firth test
* compile Firth
* transfer over EMU
* run Firth commands to terminal

5. 9511 test
* compile 9511 code, https://github.com/SteveJustin1963/tec-APUS/blob/master/9511.asm.
* transfer over EMU
* run test

6. logic analyser on pins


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



