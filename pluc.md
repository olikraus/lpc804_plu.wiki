
# PLU Synthesis Compiler

## Overview

### PLU Microcontroller Subsystem

Some of the NXP ARM microcontroller contain a small 
[FPGA](https://en.wikipedia.org/wiki/Field-programmable_gate_array) subsystem, called PLU.
The PLU can be used to implement 
[combinational logc, Boolean functions ](https://en.wikipedia.org/wiki/Combinational_logic) 
and state machines.
The GPIOs of the ARM controller can be input and/or output for these Boolean circuits.

Advantages of the PLU implemented Boolean circut:
 * Very fast, no software is executed
 * Can implement standard gates. No extra logic chip (such as 
  [74xx](https://en.wikipedia.org/wiki/List_of_7400-series_integrated_circuits)) required.
 * The PLU can combine and extend existing subsystems (timer, spi, ...). 

### PLU Setup

The biggest challenge is to derive the setup code for the PLU from
a Boolean logic or a state machine. This is where "pluc" (PLU compiler)  will help.
"pluc" is a synthesis compiler for Boolean logic:

 1. Read description of boolean logic and/or state machines
 2. Boolean logic syntheses, simplification and mapping on into the PLU subsystem
 3. Write C code with all the required commands to setup the PLU subsystem in an NXP LPC804 microcontroller. 

### pluc Example

This is a simple example for "pluc":

```
./pluc 'PIO0_15 <= PIO0_1 & PIO0_10'
```

The Boolean function (a simple "and" operation in this case) is provided directly as 
part of the "pluc" arguments. "pluc" will output the setup code for the LPC804 PLU
initialization:

```
void plu(void)
{
	*(uint32_t *)0x40048084UL |= (1UL<<5);   /* Enable PLU Clock */
	*(uint32_t *)0x4004808CUL &= ~(1UL<<5);   /* Reset PLU */
	*(uint32_t *)0x4004808CUL |= (1UL<<5);   /* Clear Reset PLU */
	*(uint32_t *)0x40048080UL |= (1UL<<6);   /* Enable GPIO0 Clock */
	*(uint32_t *)0x40048080UL |= (1UL<<7);   /* Enable SWM Clock */
	*(uint32_t *)0x40048080UL |= (1UL<<18);   /* Enable IOCON Clock */
	*(uint32_t *)0x4004402cUL &= ~(3UL<<3);    /* PIO0_1 IOCON: Clear mode */
	*(uint32_t *)0x4004402cUL |= (2UL<<3);    /* PIO0_1 IOCON: Enable pull-up */
	*(uint32_t *)0xA0002400UL |= (1UL<<1);    /* PIO0_1 GPIO DIRCLRP: Setup as input */
	*(uint32_t *)0x40044020UL &= ~(3UL<<3);    /* PIO0_10 IOCON: Clear mode */
	*(uint32_t *)0x40044020UL |= (2UL<<3);    /* PIO0_10 IOCON: Enable pull-up */
	*(uint32_t *)0xA0002400UL |= (1UL<<10);    /* PIO0_10 GPIO DIRCLRP: Setup as input */
	*(uint32_t *)0xA0002380UL |= (1UL<<15);    /* PIO0_15 GPIO DIRSETP: Setup as output */
	*(uint32_t *)0x40044028UL &= ~(3UL<<3);    /* PIO0_15 IOCON: Clear mode, deactivate any pull-up/pulldown */
	/* LUT 4 Config Value */
	/* PIO0_1 PIO0_10|PIO0_15 */
	/* 11|1 */
	*(uint32_t *)0x40028810 = 0x00000008UL; /*PLU*/
	/* PIO0_1 --> PLUINPUT1 */
	*(uint32_t *)0x4000c180 &= ~0x0000000cUL; *(uint32_t *)0x4000c180 |= 0x00000000UL; /*SWM*/
	/* PIO0_10 --> PLUINPUT2 */
	*(uint32_t *)0x4000c180 &= ~0x00000030UL; *(uint32_t *)0x4000c180 |= 0x00000010UL; /*SWM*/
	/* PLUOUT1 --> PIO0_15 */
	*(uint32_t *)0x4000c180 &= ~0x0000c000UL; *(uint32_t *)0x4000c180 |= 0x00004000UL; /*SWM*/
	/* PLUINPUT1 --> LUT4_INP0 */
	*(uint32_t *)0x40028080 = 0x00000001UL; /*PLU*/
	/* PLUINPUT2 --> LUT4_INP1 */
	*(uint32_t *)0x40028084 = 0x00000002UL; /*PLU*/
	/* LUT4 --> PLUOUT1 */
	*(uint32_t *)0x40028c04 = 0x00000004UL; /*PLU*/
}
```

The generated C code includes the following steps:
  
  1. Enable clock for all required LPC subsystems
  2. Optionally perform a reset of these subsystems
  3. Setup all the GPIOs used in the provided Boolean logic
  4. Setup PLU 
  
The C code can be included into any project and the PLU setup is done just by calling the
function `plu()`.

### pluc and the NXP PLU Configuration Tool

There is an excellent [PLU configuration tool](https://community.nxp.com/docs/DOC-341656)
available from NXP. Highlights include:

 * Graphical user interface
 * Interactive generatio of C code
 * Timing analysis
 * Schematic entry for Boolean circuits.

It is not the intention of "pluc" to replace the NXP PLU configuration tool. 
The focus of "pluc" is a little bit different:

 * "pluc" is a pure C program, it runs on Linux and Windows.
 * "pluc" is a commandline tool and can be integrated easily into any build tool chain.
 * Support for state machines, including state minimization and Boolean logic minimization.
 * "pluc" knows the internal signal names for the LPC804 controller and automatically.
 generates code to connect those signals to the PLU subsystem.
 * The generated code will  setup GPIOs of the LPC804 as input and output, depending on the provided Boolean logic.
 
 ## License
 
"pluc" is avialable under [GPL 2.0](https://www.gnu.org/licenses/gpl-2.0.html). 

"pluc" is based on DGC. The original version of [DGC](https://sourceforge.net/projects/dgc/) 
was hosted on sourceforge. An [updated version](https://github.com/olikraus/dgc) is available 
on github.  I have kept all the copyright information in all files as much as possuble,
but added missing copyrights wherever required. To avoid any mixture the complete
"pluc" source code is now available under GPL 2.0.



 