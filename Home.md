Welcome to the 16.3-tecAPUS wiki!
The tecAPUS Arithmetic and UART addon for the TEC-1.
 
![](https://github.com/SteveJustin1963/16.3-tecAPUS/blob/master/am9511%20logo.png)
![](https://github.com/SteveJustin1963/16.3-tecAPUS/blob/master/mathsymbols.png)
 
## Abstract
TEC1, PC, AM9511-A (4Mhz), MC68B50P UART, Floating-point code
 
## Introduction
A PCB add-on for the TEC-1 with Arithmetic Processing Unit using the AM9511 and a 6850 (MC68B50P) Serial I/O Controller (DIP-24) UART.
"The Am9511 Arithmetic Processing Unit (APU) is a monolithic MOS/LSI device that provides high performance fixed and floating point arithmetic and a variety of floating point trigonometric and mathematical operations. It may be used to enhance the computational capability of a wide variety of processor-oriented systems." (data sheet)” . “The best part this chip is it’s still available and cheap”.
## Observe and Question
The TEC-1 is slow, underpowered and lacks memory; it needs to be more efficient. The additions of the following will improve these issues;
* Firth of Forth, easy and efficient coding
* Perform Floating point transcendental code
* Integrate Scientific-Forth libraries
https://github.com/SteveJustin1963/tec-FORTH-SCIENTIFIC
 
## Theory - testable
CPU cycles will reduce, RAM requirements reduced.
 
 
* 14 floating point instructions, 32 bit double precision
* ADD, SUB, MUL, DIV, SIN, COS, TAN, ASIN, ACOS, ATAN, LOG, LN, EXP, PWR 
 
Speed test
* ASM code
* Forth code
* AM9511 calls
 
## Prediction
 
## Method
Install TEC-1 ROM Emulator by Ben Grimmett, https://github.com/SteveJustin1963/tec-ROM-EM-BG

Load and boot Firth of Forth 
"Firth is designed to run using a Motorola 6850 ACIA serial chip mapped to ports $80 and $81 (or 0x80 and 0x81) as per the hardware arrangement designed by Grant Searle." 
https://github.com/jhlagado/firth

Load code https://github.com/SteveJustin1963/tec-APUS/blob/master/9511.asm
Test code

## Test
 
## Report, figures, tables
 
 
## Results
 
## Discuss objectively, scientific significance
 
## Conclusion
 
## Acknowledgements
 
## References
http://www.andreadrian.de/oldcpu/Z80_number_cruncher.html
http://www.cpushack.com/2010/09/23/arithmetic-processors-then-and-now/
 
## Iterate, new hypotheses or predictions
 
 



