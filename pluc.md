
[tocstart]: # (toc start)

  * [PLU Synthesis Compiler](#plu-synthesis-compiler)
    * [Overview](#overview)
    * [Usage](#usage)
    * [Supported File Formats](#supported-file-formats)
  * [this is a comment](#this-is-a-comment)

[tocend]: # (toc end)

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
 3. Generate C code with all the required commands to setup the PLU subsystem in an NXP LPC804 microcontroller. 

### pluc Example

This is a simple example for "pluc":

```
./pluc 'PIO0_15 <= PIO0_1 & PIO0_10'
```

The Boolean function (a simple "and" operation in this case) is provided directly as 
part of the "pluc" commandline arguments. "pluc" will output the setup code for the LPC804 PLU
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
  2. Optionally perform a reset of these subsystems (see `-xrst` commandline option)
  3. Setup all the GPIOs used in the provided Boolean logic
  4. Setup PLU 
  5. Configure PLU clock if required (`-clkdiv` and `-lposc` options)
  
The C code can be included into any project and the PLU setup is done just by calling the
generated function `plu()` (see also `-fn` option).

### State Machines

"pluc" supports the synthesis of [finite state machines](https://en.wikipedia.org/wiki/Finite-state_machine).

A state machine is a Boolean circuit with memory elements. The memory stores the
current state of the Boolean circuit. 

A often used example is a traffic light. It is always in a cirtain state (red or green) and
may change the state due to time (change from red to green after some delay) 
or event (change from red to green if a car approaches).

"pluc" accepts a state machine specification in `.kiss` and `.bms` format (see below).


### PLUC and the NXP PLU Configuration Tool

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
 * Support for state machines, including state minimization (`-mis` option) and Boolean logic minimization.
 * "pluc" knows the internal signal names for the LPC804 controller and automatically.
 generates code to connect those signals to the PLU subsystem.
 * The generated code will  setup GPIOs of the LPC804 as input and output, depending on the provided Boolean logic.
 
 ## License
 
"pluc" is avialable under [GPL 2.0](https://www.gnu.org/licenses/gpl-2.0.html). 

"pluc" is based on DGC. The original version of [DGC](https://sourceforge.net/projects/dgc/) 
was hosted on sourceforge. An [updated version](https://github.com/olikraus/dgc) is available 
on github.  I have kept all the copyright information in all files as much as possible in their
original state,
but I added missing copyrights wherever required. To avoid any mixture the complete
"pluc" source code is now available under GPL 2.0.


## Usage

### PLUC input files

"pluc" accepts several commandline options and input files. The following
input file formats are supported and described below:

 * `.bex`: List of Boolean functions, given as usual mathematical expressions.
 * `.pla`: Sum of product description of one or more Boolean functions.
 * `.bms`: Burst Mode Specification, which is a special format for state machines.
 * `.kiss`: State machine description, similar to the `.pla` format.
 
"pluc" will select the  file format import based on the file extension. Other
file extensions may work due to the build-in autodetection, but should be avoided.

One or more files in any combination can be used as arguments to "pluc".

As a special option, the `.bex` syntax is accepted directly as commandline argument:

```
./pluc 'PIO0_15 <= PIO0_1 & PIO0_10'
```



### PLUC options

 * `-oc <outputfile>`: Specifies the filename for the generated C code. The generated code
will be written to `stdout` if this option is not provided.
 * `-fn <c-function-name>`: The setup code is implemented as a C function. The name
of the C functions defaults to "plu" and can be changed with this option. 
 * `-clkdiv <number>`: For state machines "pluc" will also setup the
clock for the flip flops. This option specifies the value for the clock division register. Range is 1 to 255.
 * `-lposc`: Selects the low power oscillator (1 MHz) for a state machine instead of the main system clock (12/15MHz).
 * `-xrst`: By default, the generated code will only reset the PLU subsystem.
This option will generate code to reset all LPC subsystems which are affected by the setup code.  
 * `-mis`: Activates the internal state minization algorithm. The LPC PLU includes 
four flip flops. This means that at only up to 16 states can be used. 
If a `.kiss` or `.bms`  specification contains 17 or more states, then this option
may reduce the number of states so that the design still fits into the PLU.
 * `-listkeywords`: "pluc" knows how to connect the internal LPC804 signals from and to PLU.
For this purpose, the exact signal name needs to be provided. Unfortunately sometimes
different names had been used in the NXP system code and datasheet for the same signal.
This command will list the internal signal names accepted by "pluc". Example: The name
for the analog comparator in "pluc" is "COMP0_OUT". The same name is used in "swm.h" 
but additionally "ACOMP" is introduced. LPC804 user manual calls the
same signal "COMP0_OUT_O" and "ACMP_O".


## Supported File Formats

### BEX

The `.bex` file contains a ";" sparated list of signal assignments. The left side is a signal name,
the right side a Boolean expression how to calculate the signal value.

It may look like this:
```
x <= a & !b;
y <= x | c;
```

The following operators are allowed:

| Operator | Description |
|----------|----------|
| `<=`| Assign an expression to a signal |
| `&` | logical and operation | 
| `\|` | logical or operation | 
| `!` | logical not operation | 

Use the `#` char to introduce a comment until end of the current line (line comment):

```
# this is a comment
x <= a & !b;
```

Parenthesis can be used to group and nest expressions:

```
y <= (a & !b) | c;
```


Signals are automatically created as soon as they appear on the left
or right side of an expression. However as soon as the "pluc" synthesis process
starts only signals available in the NXP LPC microcontroller are allowed.
This means `PIO0_15 <= abc;` is not allowed, because `abc` is an unknown signal,
however `PIO0_15 <= abc; abc <= !PIO0_2;` is valid, because `abc` can be resolved
with a valid expression.

Resolving unknown files will also work across multiple files: Unknown signals can be
interoduced in a `.kiss` file, but are resolved in a `.bex` file (see the 
[step up converter](https://github.com/olikraus/lpc804_plu/tree/master/lpc804/plu_step_up)
as an example).

The `.bex` specification can be used without file directly as command line arguments:

```
./pluc 'PIO0_15 <= abc; abc <= !PIO0_2;'
```

It might depend on the operating system whether to use single or double quotes.

The `.bex` syntax can be used to specify routing between signals:

 1. Internal signal from/to GPIO: `PIO0_15 <= COMP0_OUT;`
 2. GPIO to GPIO: `PIO0_15 <= PIO0_2;`
 3. Between internal signals: `PLU_CLKIN <= CLKOUT;`
 
 The first case will be implemented by using the LPC SWM subsystem.
 
 The second case is more complicated. For any GPIO to GPIO assignment
 (e.g. `PIO0_15 <= PIO0_2;`),
 "pluc" will use a LUT of the PLU to carry out the routing (if possible).

It is also possible to use the LPC level shift function as described [here](https://drolliblog.wordpress.com/2019/10/05/nxp-lpc804-ctimer-and-lvlshft/).
The assignment `PIO0_15 <= PIO0_2;` will then look like this:

```
PIO0_15 <= LVLSHFT_OUT0; LVLSHFT_IN0 <= PIO0_2;
```
 
The third case (routing between internal signals) can only be done in the LPC hardware 
by using an unused GPIO port. If not specified otherwise,
then "pluc" will start with the highest GPIO port 30. This means
 
```
PLU_CLKIN <= CLKOUT;
```

is internally replaced by 

```
PLU_CLKIN <= PIO0_30; PIO0_30 <= CLKOUT;
```

If `PIO0_30` is required for some other purpose, then use any other unused GPIO pin
in the assignment:

```
PLU_CLKIN <= PIO0_2; PIO0_2 <= CLKOUT;
```


### PLA

 * Describes one or more Boolean functions
 * PLA = programmable logic array
 * Also known as ["espresso" file format](http://www.ecs.umass.edu/ece/labs/vlsicad/ece667/links/espresso.5.html)
 * Boolean functions are described as [sum of product/canonical disjunctive normal form](https://en.wikipedia.org/wiki/Canonical_normal_form) expressions.
 * PLA format is difficult to read, better use the `.bex` format (see below)
 
In the `.pla` format each line in the `.pla` file is either
 * a command, intruduced by a `.` (dot),
 * a comment introduced by `#` or
 * contributes to the Boolean functions.

Supported `.pla` commands are:
 * `.i <number>`: Number of input variables. This command is optional: The number
of input varliables is also derived from the list of input signals (`.ilb` command)
 * `.o <number>`: Number of output variables. This command is optional: The number
of output varliables is also derived from the list of output signals (`.ob` command)
 * `.ilb <name1> <name2> ...`: List of space separated input signal names
 * `.ob <name1> <name2> ...`: List of space separated output signal names
 
Note: Each command (e.g. ".ilb") **must** start at the beginning of a line and **must** be followed by a space (ASCII 32).

Each line which does not include a command, will descibe a "minterm" which contributes
to one or more Boolean functions. The line has two parts:
 * The first part descibes a minterm (logical "and" connection of input signals),
 * the second part (separated by a space or pipe symbol) assignes the minterm to one ore more functions.
 
A minterm is written as a sequence of `0`, `1` or `-` chars. Each char corresponds
to a signal name of the `.ilb` command. 
 * `0`: Signal has to be inverted.
 * `1`: Signal  is just used.
 * `-`: Signal is not used in the minterm.

Example:
```
.ilb a b c
.ob x y

01-  10
```

The sequence `01-` describes the expression: `!a & b` ('!' means logical "not" and
`&` means logical "and"). 

A minterm is assigned to an ouput function if there is a `1` for the corresponding
output signal. In the above example output signal `x` is `!a & b` and output signal `y`
is not specified.

More complex example:
```
.ilb a b c
.ob x y

01-  10
1-1  11
```

Translated into `.bex` syntax this is the same as this assignment:

```
x <= (!a & b) | (a & c)
y <= a & c
```

More examples are available [here](https://github.com/olikraus/dgc/blob/master/examples/example.pla).

### BMS


The `.bms` state machine description is a way to describe state machines.
The `.bms` will focus on events, this means a `.bms` state machine will only change
a state if there is a change on an input signal. It will stay in a state, if nothing changes. 
The Boolean condition for staying in
a state are generated automatically. The user does not need to take care on this
(this is a difference to the `.kiss` specification).

`.bms` (Burst Mode Specification) is described [here](http://www.cs.columbia.edu/~nowick/minimalist/node4.html).

A `.bms` has two parts: A header and a list of transitions.

The header are one or more lines with one of the following keywords:
 * `name <state machine name>`
 * `input <signal name> <default value>`
 * `output <signal name> <default value>`

`<state machine name>` can be provided, but is ignored by "pluc".

`<signal name>` is a valid signal name, which will later appear in the list of transitions.
The `<default value>` is either `0` or `1`.

The reset state (the state where the state machine starts to work) will be derived
based on the input and output default values.

After the header, all possible transitions are listed, one per line.
One transition has four parts:
```
<source state> <destination state> <condition> | <output change>
```

 * `<source state>`: The name of the source state.
 * `<destination state>`: The name of the destination state.
 * `<condition>`: One or more events. Events are either falling or rising edges on
 input signals written as `signal_name+` or `signal_name-`. If multiple
 events are provided, than all these events must happen.
 * `<output change>`: Specifies whether the output should be high (`signal_name+`) or
  low (`signal_name-`).

A simple `.bms` file will look like this:
```
input x 0
input y 0
output z 0

state_z0 state_z1 x+ y+ | z+
state_z1 state_z0 x- y- | z-
```

See also: [https://drolliblog.wordpress.com/2019/10/12/state-machine-implementation-for-the-lpc804-plu/](https://drolliblog.wordpress.com/2019/10/12/state-machine-implementation-for-the-lpc804-plu/)

### KISS

The `.kiss` state machine description specifies a state machines.
`.kiss` can describe any state machine. The author is resposible to ensure that all
transitions are applied. From this perspective, `.kiss` is more flexible than `.bms`
but requires more attention.

"KISS" file format descriptions can be found here:
[http://www.ecs.umass.edu/ece/labs/vlsicad/ece667/links/espresso.5.html](http://www.ecs.umass.edu/ece/labs/vlsicad/ece667/links/espresso.5.html)

An example project with a brief description of the KISS specification is here:
[https://drolliblog.wordpress.com/2019/10/31/nxp-lpc804-plu-step-up-converter/](https://drolliblog.wordpress.com/2019/10/31/nxp-lpc804-plu-step-up-converter/)

A `.kiss` file looks like this:
```
.ilb acomp
.ob mosfet
.r idle
0 idle high 1
0 high low 0
0 low high 1
1 high idle 0
1 low idle 0
1 idle idle 0
```
The header part of the `.kiss` file includes commands which start with a ".":
 * “.ilb” command: Space separated list of input signals for the state machne
 * “.ob” command: Space separated list of output signals
 * “.r” command: The name of the inital state (reset state)

Each line contains from left to right:
  * Input codition in `.pla` format (see above)
  * Source state
  * Destinatio state
  * Output values (also `.pla` format )
  