---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "17NOV2021"
subject: "ICS Control Logic Software Development -- Program Instructions"
subtitle: "Class 5-2"
titlepage: true
titlepage-color: "3C9F53"
titlepage-text-color: "FFFFFF"
titlepage-rule-color: "FFFFFF"
titlepage-rule-height: 2
book: true
classoption: oneside
code-block-font-size: \scriptsize
top-level-division: chapter
---

# ICS Control Logic Software Development -- Program Instructions

## Learning Outcomes

* Describe the various PLC components
* Describe the various PLC program instructions
* Understand ladder logic programs

## Warm Up

* What is the function of a PLC?
* What are the main components of a PLC?
* How can an application be developed to implement process automation?

## Programmable Logic Controller

* Self contained computing device
* Consists of a CPU, storage, and I/O circuits
* Used for industrial control

![PLC](PLC_diagram.png)

<!--

A Programmable Logic Controller (PLC), as shown above, consists of a CPU, a storage space, and input/output circuits. It is a self-contained computing device that is geared mostly for industrial control. It is programmed to realize the various functions required by industrial processes such as robot controls, equipment operations, status diagnostics, etc. The PLC instruction set may include logic, timing, counting, communication, math, input/output (I/O) control.

-->

## PLC Components

* Data Storage
* Input Relays
* Internal Utility Relays
* Counters
* Timers
* Output Relays

<!--

PLC Components. To better understand the program control instructions, it is essential to be aware of the main PLC components.

* Data Storage. Compared to traditional computers, data storage is limited. These storage spaces can be volatile (registers) or non-volatile (memory space). The registers are typically used for operations requiring fast access such as those for data calculations and manipulations.
* Input Relays. Often times referred to as input contacts, these circuits provide the input signals coming from external sources such as sensors to the PLC.
* Internal Utility Relays. Often times referred to as utility contacts, these circuits provide specialized functions within the PLC. These do not receive signals from external sources but are activated or triggered by certain internal events such as power on or off.  
* Counters. These logical components are manipulated by hardware and provide both increasing and decreasing counts. The can also be an accumulator or non-accumulator type.
* Timers-These logical components come in variety of types. They can be on-delay, off-delay, retentive, and non-retentive types. Timing can also be of varying granularity from a millisecond to a second.
* Output Relays. Often times referred to as output coils, these circuits provide interfaces to external control devices such as switches, lights, solenoids, etc. Their main function is to send the PLC signal to these external devices.

The IEC 61131-3 [2] standard includes five languages: Ladder Logic Diagram (LLD), Structured Text (ST), Instruction List (IL), Function Block Diagram (FBD), and Sequential Function Chart (SFC).

-->

## Basic Ladder Logic -- XIC

Examine if Closed (XIC)

![XIC](xic.png)

<!--

Basic Ladder Logic Instructions. The following sections provide the basic ladder logic instructions. Ladder logic programming is covered in the next lesson.

Examine If Closed (XIC). This instruction (also called "examine on" or "normally opened"), as shown in Figure 6, functions as an input or storage bit. If the corresponding memory bit is a "1" (on), this instruction will allow continuity to energize the corresponding output coil. This assumes that there are no intermediate instructions in between the input and the output instructions. If the corresponding memory bit is a "0" (off), this instruction will not allow continuity and thereby de-energizing the corresponding output coil. Again, the same assumption that there are no intermediate instructions in between is made.

-->


## Basic Ladder Logic -- XIO

Examin if Opened (XIO)

![XIO](xio.png)

<!--

Examine If Opened (XIO). This instruction (also called "examine off" or "normally closed"), as shown in Figure 7, functions as an input or storage bit. If the corresponding memory bit is a "0" (off), this instruction will allow continuity to energize the corresponding output coil. This assumes that there are no intermediate instructions in between the input and the output instructions. If the corresponding memory bit is a "1" (on), this instruction will not allow continuity and thereby de-energizing the corresponding output coil. Again, the same assumption that there are no intermediate instructions in between is made.

-->

## Basic Ladder Logic -- Output Coil

Output Coil

![Output Coil](output_coil.png)

<!--

Output Coil. This instruction (also called "output energize”), as shown in Figure 8, turns to a “1” (on) when energized, i.e. when continuity of path going to it is enabled. This instruction is similar to a normally open output. This instruction can be used for internal coils and external outputs.

-->

## Boolean Logic Implementations

![Boolean Logic](boolean_logic.png)

<!--

A combination of these relay logic instructions in ladder logic can be used to implement a Boolean expression.  A collection of basic Boolean expressions that are implemented in ladder logic instructions is depicted in Figure 9. Notice that the serial construct implies an “AND” Boolean operator and a parallel construct implies an “OR” Boolean operator.

-->

## Timer

* Timer on Delay (TON)
* Timer off Delay (TOF)
* Retentive Timer On (RTO)

![Timer](timer.png)

<!--

Timer. PLC timers provide the same functions as on-delay and off-delay electronic and mechanical timing relays [10]. Most common among these timers are the Timer On Delay (TON), the Timer Off Delay (TOF), and the Retentive Timer On (RTO). The TON timer starts timing when it is energized; the TOF timer starts timing when it is de-energized; and the RTO timer works the same way as the TON but retains its Accumulator value. Each one of these timers basically works with three words of memory.

-->

## Timer Memory

Timer 16-bit Words in memory:

* Word 0: Timer Timing, Timer Done, Timer Enabled bits
* Word 1: Preset value
* Word 2: Accumulator value

<!--

These three 16-bit words are the following:

* Word 0 contains the Timer Timing bit, the Timer Done bit, the Timer Enabled bit, and the other 13 bits for internal use. The Timer Timing bit is on when timer is currently timing. The Timer Done bit is on only when the timer reaches its final time (Preset value). The Timer Enabled bit is on to indicate that the Timer is enabled, i.e. energized.
* Word 1 contains the Preset value. The Preset value is the target amount of time that the timer is timing to.  
* Word 2 contains the Accumulator value. The Accumulator value indicates the elapsed time since the Timer started timing. The Timer Done bit turns on when the Accumulator reaches the Preset value. With the TON and the TOF timers, this value resets to zero when the timer stops timing; it retains its value with the RTO timer.


Another important piece of information is the Time Base by which the timer is timing.  There are three options here, 0.001 seconds (1 msec), 0.01 seconds (10 msec), and 1 second. The actual preset time interval is the Preset value multiplied by the Time Base value.

-->

## Timer Address

Each timer has an address that looks like : `T4:3`

* T for timer
* 4 for file number
* 3 for number of timer

## Timer Access

* Timer Enable – T4:3/EN or T4:3/15 (15th bit)
* Timer Timing – T4:3/TT or T4:3/14 (14th bit)
* Timer Done – T4:3/DN or T4:3/13 (13th bit)
* Timer Preset – T4:3.PRE or T4:3.1 (2nd word)
* Timer Accumulator – T4:3.ACC or T4:3.2 (3rd word)

## Counter

* Up Counter (CTU)
* Down Counter (CTD)

![Counter](counter.png)

<!--

Counter. PLC Counters are similar to timers but instead of timing the passage of time they count events from external or program sources. Most common among these counters are the Up Counter (CTU) and the Down Counter (CTD). While the CTU counts up by 1 from 0 to some preset value, the CTD counts down by 1 from some preset value to 0. Each one of these timers basically works with three words of memory.

-->

## Counter Memory

Counter 16-bit Words in memory:

* Word 0: Count Up, Count Down, Done, Overflow, Underflow bits
* Word 1: Preset value
* Word 2: Accumulator value

<!--

These three 16-bit words are the following:

* Word 0 contains the Count Up (CTU) bit, the Count Down (CTD) bit, the Done (DN) bit, the Overflow (OV) bit, the Underflow (UN) bit, and the remaining 11 bits are for internal use. If the CU bit is on, the counter counts up. If the CD bit is on, the counter counts down. The DN bit turns on only when the counter reaches its Preset value. The OV bit turns when Accumulator has exceeded its maximum value (215-1). The UN bit turns on when the Accumulator goes below the minimum value (-215 ).
* Word 1 contains the Preset value. The Preset value is the target value that the counter is counting to.
* Word 2 contains the Accumulator value. The Accumulator value indicates the current count since the Counter started counting. The Done bit turns on when the Accumulator reaches the Preset value.

-->

## Counter Address

Each counter has an address that looks like : C5:3

* C for counter
* 5 for file number
* 3 for number of counter

## Counter Access:

Count Up (CU) – C5:3/CU or C5:3/15 (15th bit)
Count Down (CD) – C5:3/CD or C5:3/14 (14th bit)
Done (DN) – C5:3/DN or C5:3/13 (13th bit)
Overflow (OV) – C5:3/OV or C5:3/12 (12th bit)
Underflow (UN) – C5:3/UN or C5:3/11 (11th bit)
Preset – C5:3.PRE or C5:3.1 (2nd word)
Accumulator – C5:3.ACC or C5:3.2  (3rd bit)

## Additional Ladder Logic Instructions

* Program Control. JMP (Jump to Label), LBL (label), JSR (Jump to Subroutine), RET (Return), SBR (Subroutine), TND (Temporary End), MCR (Master Control Reset), and SUS (Suspend).
* Data Manipulation. MOV (Move), MVM (Masked Move), AND (And), OR (Or), XOR (Exclusive Or), NOT (Not), CLR (Clear).
* Math Operation. ADD (Add), SUB (Subtract), MUL (Multiply), DIV (Divide), SQR (Square root), NEG (Negate), TOD (To BCD), FRD (From BCD), CPT (Compute an expression).

## PLC Application 1: Bottle Filling System

![Bottle Filling Station](bottle_filling.png)

<!--
PLC Programming with Ladder Logic. The following are illustrated examples on how to apply some of the ladder logic instructions that were previously discussed.

PLC Application 1. A bottle filling station conveyor system requires a PLC program that will detect and discard a bottle that is not filled to certain minimum level. There are two proximity sensors: X0 and X1. X0 detects the presence of a bottle and X1 detects the liquid level of the bottle. X0 turns on when a bottle is detected. X1 turns on when the minimum liquid level is met. A push rod is activated by output Y0 only when there is a bottle that is not filled to the minimum level. The ladder logic implementation for this application is shown in the above figure.

When a bottle gets in-sight of the bottle-detecting sensor, X0 turns on. At the same time, another sensor checks the liquid level. If the liquid level satisfies the minimum level requirement, the sensor turns on X1. Because X1 is normally closed, Y0 is not energized even though X0 is on. If the minimum liquid level is not reached, X1 remains closed and thereby energizing Y0. This will, in turn, activate the pusher rod and discard the defective product.  
-->

## PLC Application 1: Bottle Filling System

* A bottle filling station conveyor system detects and discard a bottle that is not filled to certain minimum level.
* There are two proximity sensors: X0 and X1. X0 detects the presence of a bottle and X1 detects the liquid level of the bottle.
* A push rod is activated by output Y0 only when there is a bottle that is not filled to the minimum level.

## PLC Application 2: Light Switching System

The PLC application requires a switch to be turned on at least 3 times to energize a lamp.

![Light Switch](light_switch.png)

<!--

PLC Application 2. The PLC application requires a switch to be turned on at least 3 times to energize a lamp. The ladder logic implementation for this application is shown in the above figure.

.When X0 is turned on and then off, the up-counter is enabled and the Accumulator is incremented by 1. This is repeated 2 more times which will turn on the “Done” bit because the “Preset” value is reached. This will, in turn, energize the “Lamp.”

-->

## Active Learning

Active Learning Activity:
Read and repond on the following:

Chapter 3 (The Current Logic Design Process) of Lucas, Morrison R. (2003). Understanding and Assessing Logic Design Methodologies. Ph.D. Dissertation. Mechanical Engineering, University of Michigan.  

## Recommended Readings:

S. Valentine and C. Farkas, "Software security: Application-level vulnerabilities in SCADA systems," 2011 IEEE International Conference on Information Reuse & Integration, Las Vegas, NV, 2011, pp. 498-499.

S. S., K. R. Rekha. and K. R. Nataraj, "Arithmetic and Comparison Operations for Ladder Diagram Based Programmable Controller," 2017 International Conference on Recent Advances in Electronics and Communication Technology (ICRAECT), Bangalore, 2017, pp. 315-317.

G. D. Orio, J. Barata, C. Sousa and L. Flores, "Control System Software Design Methodology for Automotive Industry," 2013 IEEE International Conference on Systems, Man, and Cybernetics, Manchester, 2013, pp. 3848-3853.
