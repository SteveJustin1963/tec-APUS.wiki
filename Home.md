Welcome to the 16.3-tecAPUS wiki!

![](https://github.com/SteveJustin1963/16.3-tecAPUS/blob/master/am9511%20logo.png)
![](https://github.com/SteveJustin1963/16.3-tecAPUS/blob/master/mathsymbols.png)

## Title
The tecAPUS is a TEC-1 add for Arithmetic Processing and Async IO using the AM9511 and MC68B50P chip set.

## Abstract
TEC1, PC,
AM9511-A (4Mhz),
MC68B50P UART,
Floating-point code


## Introduction 

A PCB add-on for the TEC-1 with Arithmetic Processing Unit using the AM9511 and a 6850 (MC68B50P) Serial I/O Controller (DIP-24) UART.


## Observe and Question 
"The Am9511 Arithmetic Processing Unit (APU) is a monolithic MOS/LSI device that provides high performance fixed and floating point arithmetic and a variety of floating point trigonometric and mathematical operations. It may be used to enhance the computational capability of a wide variety of processor-oriented systems."
Will it;
* be come make forth engineering and scientific coding better, faster? 
* reduce long code iterations such as floating point and transcendental subroutines?
* save CPU time and RAM space? 
* can it integrate with Scientific-Forth libraries?


Is there a cheap and easy option available from the Z80 era? 

Well the “successful and famous Arithmetic Processing Unit the AM9511 from 1977 was. 
It has 14 floating point  instructions in hardware on a single chip.... 
Its a scientific calculator … 
32 bit double precision math (via 16 bit stack/registers) supports… 
ADD, SUB, MUL, DIV, SIN, COS, TAN, ASIN, ACOS, ATAN, LOG, LN, EXP, and PWR.  
Speeds run up to 4-MHz on -A version… 
it can interface with any cpu or mcu… 
designed as a peripheral 
so the cpu assigns a task 
while the AM9511 crunches the maths 
then returns via an interrupt or dma”. 

It’s a no boner for the AM9511 to outperform the Z80 running raw subroutines codes. 
After making the addon APU board, 
a side by test will show by how much its faster. 
The best part this chip is it’s still available and cheap. 
We will also build in a UART 
for dedicated serial to offload the bit banging overhead. 

Cct, use apple II design
Proto
Smoke test
Code it
Run
Code subs

## Theory - testable

## Prediction

## Method 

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


