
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

### pluc example



