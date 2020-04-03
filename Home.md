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
Use " hardware arrangement designed by Grant Searle. See the circuit diagram below and note how the 6850 ACIA chip is wired up"  https://github.com/jhlagado/firth for 

Make Schem.. https://easyeda.com/editor#id=6a84959be4ed48d0b693eae5d268a4dd

2. Breadboard
Make prototype, and connect to TEC-1.
 
  * solder control lines to block of 20 above the speed pot, from jumper points over to block of 20. 
  * 1=/INT (white square), which pins is 2? 
  * read https://github.com/KiCad/kicad-library/issues/1451. 
  * found short cct's between pin 1-2, 3-4, etc. cut stupid links. board damaged. repairing.  
  * connect tec-APUS to tec-1. lifted tracks. repairing 
  * i need to plug EMU into the expansion sock and also draw all those pins over to the breadboard, can't do both, need jumper pin rows off top of EMU.

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4209.jpg)

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4213.jpg)

*  I need to run /IORQ into the 6850 inverted, there's no pin on the pcb, has the 4049 or your 4mhz plug in got a free inverter. The 6850 takes active high. guessing yes. 

* ques to [BG] [4049 has 2 free, my board, none . solder the 4049 to my board and lift the gates you need. keep all outputs lifted too and all unused either soldered to the board or vcc/gnd. or Its nothing a BC547 and two resistors couldn't handle] now I am worried the clock is too slow for baud rate. 

* ques to [JH]; hi what baud rate is ur test or what clock speed is it based on ? i am pinching an inverter from the 4049 but my clock there is so low. [the code doesn't specify. The receiver is interrupt driven and the output will be as far as possible. Are you using the xtal clock? I think 4 MHz should be able to achieve 56k baud. Check out the Grant Searle page, for example his ms basic rom which has similar code]
  
* powered up from EMU and the 6850 drained all the current and its buzzed the power rail, bad sound in speaker. https://youtu.be/SsekAw4Nzeg   heres a problem, the breadboard rails don't run the length. made in china!

 ![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/IMG_4216.jpg)

* moved wiring around, tec-1 boots nice, no strange sounds, all smooth, breadboard wiring finished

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
[BG - eprom socket is 0000-07FF, RAM is 800-0FFF, expansion socket is 1000-17FF, you need RAM, the eprom emulator only emulates the eprom, if you fit the emulator in the eprom socket, it will place your code from 0000, when you code in the assembler, you'll usually want to tell it where your code is originating, (with john's code) you'll need to get in touch with him, unless you have my serial board? not sure how that circuit works, haven't looked at it or the code, maybe start small to confirm the emulator is all good?]  
* moving to rom socket, loose power means i have to reload the emu again ..yes
* BG [yeah, it'll default to the mon1b/2 roms internally, that is the monitor running. if you have the reset line soldered to my emulator, and you load a rom to it, it'll restart and load the new rom, ok so whatever you pushed to it, is running, 
it'll default to the mon1b/2 roms internally ]
* reboot, load echo, ...good , putty, shows nothing, 
* ask JH, emu code loaded, 6850 all wired in, putty running 9600, nothing echo back, i press a key down there is soft clicking in spk and leds faintly flash. [JH It should print out "Echo 2020" at the start.] run ECHO, load..yes
* check USB-TTL cable to 6850 port tx rx ..yes, putty com 11, nothing echo, hold key down, soft piping on speaker and all leds soft flashing 
* [JH I'm operating in the dark and so are you, So following the Grant Searle circuit and using a xtal clock. Still nothing. I guess we need even simpler software. It sounds like the interrupt is working, And something is moving on the bus that is clicking the speaker, If the output doesn't work then you won't be able to echo the input, So the thing to work on is getting the initial text to print out, ie. Echo 2020.] what's the baud rate? [I don't know. Nothing I've seen mentions the baud rate. In theory handshaking should be handling it. So you've connected to a USB?] yep, usb to ttl cable driver loads as com11, changes but it's ok, loop test end of cable on itself worked. no Resistors in the line, straint onto tx tx of 6850, BG emu loaded ok, maybe async needs baud hard set, autoboarding is fancy code [Basically the circuit is the same as the Grant Searle one used to boot basic, Not sure what the settings are for the coms, number of bits, parity etc but this is Probably not the issue. So check out any debugging 6850 for rc2014. I'm not convinced the ACIA is working yet. Do you have a logic probe Better still an oscilloscope] yes both [You should see bits on the line. You can see the code does the right thing in the emulator. Unfortunately that's a simplified scenario. We could write a much simpler program that just wrote to the output some characters. Classic problem of too many things to go wrong, too many variables. And I guess the 6850 is good. I'll make a program tonight which just outputs a single char over and over. If you can see that then we move on to input. It will be extremely simple so you could modify it] I press reset on the tec-1, nothing ? hung code ? [It should do nothing. It doesn't have a monitor] ok [We can add code to display stuff but the idea is to be really simple. One possible issue is the RAM_SIZE was set too big. Unless you changed it it was set to 64K - ROM_SIZE. It should have been much lower like 2K. This is an issue because the stack pointer is set to the end of ram, i.e that would be a crash. Set it for a 2K ROM and 2K RAM. i.e.  

> ROM_SIZE        equ     $800

> RAM_SIZE        equ     $800      

I would have seen a problem if I had set the emulation file correctly to reflect the memory map of the TEC-1. For emulation in asm.80, the mycomputer.emu file should have the lines 

> memory.rom.from 0x0000

> memory.rom.to 0x7ff

> memory.ram.from 0x800

> memory.ram.to 0x1000

* This may not solve the problem but it's one source of bugs. ALSO I created another file in the same file. It does one thing: prints "Hello World!" over and over. simple.z80
  * left: main.z80
  * right: simple.z80
* btw I changed the name of "simple.z80" to "hello.z80" ]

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

* Ask BG; i dont know why driver for emu wont load, i reload driver, says uptodate, but error says not working, Windows has stopped this device because it has reported problems. (Code 43) [BG What windows version? ] 7 64 bit, worked yeserday and this morning [What's it say in device manager? Did you change the firmware file at all? Yes you changed the firmware?] is that the driver for emu? [The firmware file I uploaded. If you didn't download it then that's not the issue] nope, i didnt, emu boots 0900 and 0800 [Same USB port? Usb2.0? ] yes [And the cable is fine / USB socket not torn off?] still sitting on bench, no mechanical stress [Perhaps unplug it from the pcb? Very unusual. The CPU is running so it must be the USB port or cable] ill unistall and redoit, it just cant see hw. i noticed at some stage it would not reboot, i had to cycle the pc psu
[If it's not in device manager, the software won't talk to it. Try in another PC? You could also probe resistance from the USB cable to the maple board] ok trying [Oh dual power?, Power the emu first] power only coming into emu, try https://freeusbanalyzer.com/ or  http://www.sysnucleus.com/ disconnect usb hub and put emu direct to pc usb, it works! see usb message diver load ok. wtf. put hub back in, and it still works. omg. flaky. skip usb trace, trying hello.z80 again...fail

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/314953.png)

remove hub, same problem, put back in, power up emu, no boot, soft click in speaker, blue light flashthen off on emu, no rom load, all leds off, pull all out, replace emu with standard rom, and standard power, 12v...pass, pull rom, put emu back with no connections, no usb, and standard power, 12v...pass..boots 0800, pull emu out, sit on bench and connect usb to pc, see if driver loads...nope.. not sure this is right.. ignore, put emu back with usb... "usb not recognised"..fail..dont trust anymore..BG to test..send back ? this is the micro controller on the EMU, later hack in to see whats going on..

![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/IMG_4236.jpg)

see https://github.com/OliviliK/STM32F103/wiki/F103CB

pull all out, replace emu with standard rom, and standard power, 12v...fail !!!! omg.. something else, buzz out usb sock...pass, power up 12v, now works. wtf. ic sockets and push in wires fall out, rewire breadboard, at least its spring clamps the wire tip

ask [BG]; i cant get my standard rom to boot, i think ive cooked something. if i pull the rom aram clock runs4mz, put back in clock is 2.00538. do u have a diagnostic i can run on the emu to see if its ok ? if ur willing [do you have an EPROM? Rom should have no affect on clock. How's your 5v looking? ] yes got 5v, changes another rom, ram and z80, all no effect, must of burnt something out. with them clock drops to half weird. [What are you measuring with] the clock ? [Yeah]
oh, right, my cro has clock measure bulit in, set trig so smooth and then it gives value [And you're sure it's halving? Confirmed visually? Via waveform]

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89837910_604757340079419_6422182843006320640_n.png)

[That's my clock board?] pin 6 z80 [But using my oscillator? Or TEC original] ur 4mg xtl [And without the CPU?] pull cpu out ? [Yeah] 3.99977mhz [Very odd! And your TEC is dead?] yep, no go with orig rom an dno go emu [What's on the 7seg?] blank, hit rest, no 0800 or 0900, with cpu in of cors , i thought i cooked the emu, but after try orig rom, weird [Best guess KB IC or address decoder , KB has the clk going to it] which pin ? [ Not sure, in bed. Should be in the schematics? Or maybe not... I remember cap pads for low and high speed clks] pin 5 6 has caps, 7 is bounce mask [Ok It's confusing why the clock is halving, Unless....An address line is shorted. Is the clk still a square wave?] yes with cpu out or in- is square, 5 p-p [Sooooo weird! A xtal doesn't usually just change its freq. Either way, it's not the issue] ok so buzz out the address lines ? ill pull thr ram and rom and put in my NOP chip with the cpu [Sounds like a plan. With NOPs you should see freq /2 4,8 etc, Check RST, NMI, int, halt]

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89913630_1425447987631079_9043715582087659520_n.png)

[Should all be high .Nice!] omg...the clock wire i soldered to the back to take to the 6850; its insulation was impaled by a another pin from the z80, i removed the spike thru and glued the wire not move around, and the clock jumped up to 4mhz!! the nop shows freq doubling. seems good [thumbs up] new day.. mornin, it boots rom from emu but it wont register in device manager. i cycle the connection to the usb [ via a usb extender- i dont touch the emu end] in and out and watch device mgr, it apeared only once in 50 trys and no more. [have you probed continuity between the middle two pins of the usb cable end, and the pins labeled DP and DM? ] not yet, ill try [and have you added any wiring to your tec which could affect the eprom socket?] all wires stripped off, its vanilla [ok] buzz the line in usb... all ok. i elliminted the usb hub so direct usb cable to pc. got this.. 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89789539_1132245403805066_3364674021021974528_n.png) 

then tried upload got this...

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89487915_543395129938896_6445054823757774848_n.png)
 
going to work now so have to leave it here. as always BIG thankyou for ur help!! later....[It's On a usb2 port, not 3?] yes

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/90432001_624784698078698_1472059470442921984_n.png)

no usb 3 in this motherbord [it could  have been damaged, or the usb port is broken, or cable is bad, either way, send it back and I'll take a look, or if you can desolder that mcu board, I can send another programmed board] {thanks} so usb 1.1 no good, must be 2.0 and never 3.0, just now driver selfloaded ok, then i tried send file said ok. JH code took over, then reboot tec-1 by psu cycle, but now cant repeat it, weird, now this

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89837914_637419460374686_4924841966698496000_n.png)

[have you tried another usb cable?] not yet. do that now, just took out external hub [ok] cant find another so instead i uninstall "unkown driver" reinstall per ur .rar, then reboot and look

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89734863_210309730063959_5004646303053905920_n.png)

if i do one upload it will work then kill the dirver off, here goes, nope failed 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89692128_198631294752868_507530491457437696_n.png)

[I'd suggest swap cables as a good first step, data cable, not charge cable! no data lines on a charge cable] ok.. all 4 pins active. found one in junk box, near new. trying...look mum

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89789089_143927083603501_6027488954960314368_n.png)

[happy face, throw that other one away!] acid test see if repeatable, ok, 5 times both usb ports on pc. 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89721962_219255152463685_5231738086035030016_n.png)

[back on track!] finally lol, thanks for ur help. ques, any ideas to check if 6850 chip i got is real or fake ? thats the other issue working up to testing then wasting time on a fake [clean it with acetone / nail polish remover, if it all comes off, then its fake, or at least re-branded] ok [is your xtal a baud freq?] not sure, clock4mhx goes into 6850 direct, JH said his code not dependant on clock, i ques that as weird. putty set to 9600, so maybe his code autobauds, no idea [that chip im 99% sure needs a baud z80 clk, ill look, his design must use the baud xtal...first hit was how to implement it in fpga, clock must be 1,16 or 64 times the baud freq, so 4mhz will not work, or at least the freq will be so far out of whack the pc wont know whats going on] 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89767375_482465632631749_5902936123147026432_n.png)

[yup, thats a baud xtal, 11.059mhz, 1.384mhz, my serial board comes with a 1.384mhz xtal for that exact reason, ] wht sud i do consider tec1 runs 4mhz [johns stuff works on a simulator because its simulated, use my serial board 🙂, or drop in a baud xtal] well i order and paid for one, send when u can. ok ill drop one in. but GS desin freq is 7.3728, faster than tec1 4m, is that ok ? [hmmmm. yes and no, it depends on what chips you have fitted, for example, if your z80 is a 6PEC it won't run reliably past 6mhz , likewise for your eprom/sram/logic decoding] 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/90470483_3003618259658629_4999888711945551872_n.png)

all other chips need to match ? [if thats genuine, that'll be fine, eeprom emu is fast enough for 50mhz] i have a ram in ther as well [sram should be fine i think] 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89374721_196179325152221_1237691110919241728_n.png) 

[70ns should be ok, ~15mhz] so keep the 4mhz main clock and feed baud clk to 6850 indepdntly? [you can't with that chip, the entire system must run at the same frequency, which is why i prefer a cpld implementation, there is no way for you to run slower clock speeds without breaking serial comms] can u make me a upgraded xtl drop in for that baud freq ? [I have 14.7456mhz xtals here i could pop on a board, which would double the baud of whatever the code you're running is supposed to output] the tec1 will die at high rate ? [ill try one here see if the tec boots, it won't die, it just wont boot if there's an issue, i'll pop in a 10pec, and test it, Success, 10pec CPU, 70ns sram, emulator board..(works)] 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89693502_188955612528196_3403526402555772928_n.jpg)

[now we know!] where did u plug thaty xtl in ? 

![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/89666142_206106090626606_4776108666577223680_n.jpg)

JH advocates S 7.3728 , shud i stick to that ? or just assum 2x baud [what is his baud?] dont knw [on the serial port? the code? doesn't specify? as long as 2x the baud is a real baud, then it's fine. and the extra cpu speed is always welcome
115k] url? [http://searle.x10host.com/cpm/index.html ,230k is valid on most sserial ports, I wonder if they're using the /64 divisor in the code, Yeah they are, you can also use a 1.8432 mhz using the /16 divisor in software for 115k or existing code and it'll be 28800bps] thanks, ok, so what do i do next? [up to you really, if you're set on using that chip
you can either grab a 7.3xxxxmhz xtal or i can provide the 14mhz or a 1.8mhz one or both! if you're set on the 7.xxx I can order one from RS] so weight this up, 1.8 is going backwards so not that, 14 depends on chp compatablity, 7xx is mid way, ok can i order both 14 and 7xx ? [let me see if RS stocks them ic] got the can type with me, too big, u like smd [yeah, 
nothing on RS, not the right size anyway, element14 has them https://au.element14.com/w/c/crystals-oscillators/oscillators/prl/results?oscillator-case=smd-3.2mm-x-2.5mm&st=7.3728 6.14$ a piece plus postage] ok can i order then xtal drop in with that freq ? worry 14m later [yeah, you're ok with smd? ] nope. i meant make a whole xtl pcb dropin lke u sent me last time. have a mini reflow heatgun but i know ill bugger it. or ill post my xtl pcb back [ok well let me know if you need me to install it or anything ] have u sold out all ur xtl boards ? [no, 2 bare left, the rest are all 4mhz] ill order chip from E14 and post to u then u can send me back a made up one, is that ok ? [yeah thats fine] case size = case=smd-3.2mm-x-2.5mm ?? order 2 and post to u [yes, ok]

put emu in rom socket, boot. load code, so it loads at 0000. monitor is knocked out. what if code calls monitor ? ask ben.... ur notes say it loads code at 0000, uploading code will start there, and this means the monitor stop being there ?
[Yes] oh, ok, how to write code that calls the monitor ? [Use the EPROM emu in a different socket, with monitor in EPROM socket] 

ask jh if echo uses monitor calls...hi John, hope ur well. its tough times... ques, bens emu loads at 0000 so in rom socket once code loads it replaces monitor.. my ques is..does echo-Z80 make any monitor calls? [Hi there. Yeah weird times we're living right now. Echo is a replacement for the monitor and starts at zero. It has no dependencies on anything else.
Whether it works is the problem to work out. It does in emulation but that's all I know so far. this book looks interesting. i hadn't read it before. It's from 1981 
https://ia800109.us.archive.org/4/items/BuildYourOwnZ80ComputerSteveCiarcia/mVQnFgWzX0AC_text.pdf  

It has an interest circuit in chapter 4 for single stepping the Z80. you wont be able to see the internal registers but it might help trace the program as it goes through the steps of setting up the 6850 ] i tried clocking the tec-1 below 19k and it crashes the spec for z80 says shud handle down to dc steps, but not sure what my issues was. [Interesting. yeah i think you should be able to single step it. I think I did this way back in those days but I cant remember. Another possibility is to use JMON and I could change echo to run in RAM. I think it has single stepping] i didnt think of that. in this idea of single stepping, also add light up the add and data bus with leds, that book is like a digital school. [I am pretty certain I did some single stepping on my code, pre the TEC-1, older prototypes]



xxxxxxxxx last entry  xxxxxxxxxxxxxxxxxxxxxx
* next; replace expansion port with  4 x 6 Pin 11mm Stackable Header Socket [Altronics - P5380] 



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




