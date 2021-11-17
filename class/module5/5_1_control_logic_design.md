---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "10NOV2021"
subject: "ICS Control Logic Software Development -- Control Logic Design"
subtitle: "Class 5-1"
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

# ICS Control Logic Software Development -- Control Logic Design

## Learning Outcomes

* Describe the various control design methodologies
* Compare and contrast control design methodologies
* Describe the principles of machine control

## Warm Up

* How do control logic systems designed and implemented?
* What are the basic steps taken by a machine under control logic?
* Is the design and development process in control logic different from those in other systems?

## Background

* Control logic systems manipulate the industrial processes.
* Control logic system must be designed effectively and efficiently.
* There can be several hundreds of devices and thousands of I/O points to consider.
* Control logic design methodologies continue to evolve

<!--

Industrial systems are made up of machines, actuators, sensors, communication devices, human machine interfaces, data historians, and programmable logic controllers. In the midst of all of these is a control logic system that manipulates the industrial processes. It is imperative that this system be designed and implemented most effectively and efficiently.
The task of designing a logic system for a typical industrial system can be daunting undertaking. It involves not only the optimal productivity of processes but also the utmost safety of personnel and assets. In addition, there can be several hundred devices and thousand input/output (I/O) data points that need to be handled, controlled, and managed. To address those issues, logic control design methodologies were developed and continue to evolve. Currently, there are many logic control design methodologies available for logic control development. These include, but are not limited to, Petri nets [4], Signal Interpreted Petri nets, Modular finite state machines, Flow Charts, and the five models adopted in the IEC 61131-3 standard. The following discussions expound on each of these design methodologies.

-->

## Methodoligies

A plethora of control logic methodologies and tools

* Petri Nets
* Signal Interpreted Petri Nets
* Modular Finite State Machines
* Flow Charts
* IEC 61131-3 Standards

## Petri Net

* Developed by Carl Adam Petri in 1962
* Three primary elements
  * Places-also called states and may have zero or more tokens
  * Transitions-indicates actions or firings
  * Arcs-connects places and transitions

[Petri Net](https://www.regulationsbiologie.ovgu.de/Forschung/Projekte/Petri+Nets.html)
<!--

Petri Net. The Petri net model was developed by Carl Adam Petri and is described in his dissertation in 1962. Since then, the model has been adopted in numerous application areas such as network protocols, performance evaluation, operation research, defense systems, work-flows, manufacturing, biological systems, embedded systems, and real-time systems [1]. The model consists of three primary elements: Places, Transitions, and Arcs. The arcs go from places to transitions or vice-versa. When a place is the source of an arc that is directed to a transition, it is called an Input Place. A place that is the destination of an arc emanating from a Transition is called an Output Place. Places may contain zero or more tokens indicating resource availability or a fulfillment of a condition. Actions (or transfer of tokens) are indicated by transitions (or firings). In the Petri net shown on Figure 1, the two input places have 2 tokens and 1 token, respectively. The tokens are moved from the input places to the output places when the transition is enabled (fired). The number of tokens that are moved from input to output will depend on the capacity of each arc which is indicated as weight.

-->


## Signal Interpreted Petri Nets (SIPN)

* Special kind of Petri Net with binary markings.
* Extends Petri Net by labeling each transition with its firing condition and each place with its output.
* Places are interpreted as situations.
* Situation (active/inactive) is a local state of the controller.
* Place label specifies under what circumstances a situation ends and a new situation gets active.
* Firing condition of the transition label specifies when the change of situations is allowed to happen

<!--

Signal Interpreted Petri Nets (SIPN).  A SIPN is a special kind of Petri net with binary markings. Similar to a Petri Net, places, transitions, and tokens of a SIPN are graphically represented by circles, bars, and dots,respectively, and the flow relations are represented by arcs. SIPN extends Petri Net by labeling each transition with its firing condition and each place with its output [5]. The places in a SIPN are interpreted as situations. A situation is a local state of the controller which can either be active or inactive. While active it can influence the controller's environment, i.e. setting actuator signals in the process or input signal in another process with a corresponding output. The state of a SIPN is given by the marking, i.e. the combination of active situations. The place label specifies under what circumstances a situation ends and a new situation gets active. The firing condition of the transition label specifies when the change of situations is allowed to happen. In general, every place is associated with a Boolean function of output signals and every transition is associated with a Boolean function of input signals, i.e. the firing condition [6].

-->

## Modular Finite State Machies (MFSMs)

![MFSMs](https://www.researchgate.net/profile/Nadeem-Javaid/publication/330982390/figure/fig5/AS:724280186769409@1549693261402/Finite-State-Machine-FSM-for-smart-appliances.png)


<!--

Modular Finite State Machines (MFSMs). MFSMs, an extension of Finite State Machines (FSMs), are a type of Discrete Event System (DES) that react to and generate events for logic control applications. This model fits into the broad category of reactive systems wherein external events produce transitions that can cause state changes in modules and generate responses back to the environment [7]. Modular verification is highly possible with this model. However, each module may have a high degree of complexity even with a minimal number of control components to model. This shortcoming is a major hurdle to its widespread adoption in control logic design.

-->

## Flow Charts

Basic Components

* Action Block
* Conditional Block
* Continuation Block
* Link

![Flow Chart](flow_chart.png)

<!--

Flow Charts. The Flow Chart model utilizes flowcharting to design the control logic sequence. A standard flow chart is made up of the following basic components:

* Action Block—a rectangle with a list of command instructions. Instructions may include calculations, events, actions, triggers, etc.
* Conditional Block—a diamond shaped enclosure with conditions that must be satisfied to direct the logic flow. Such conditions must yield one of the binary values: True or False.
* Continuation Block—an oval that facilitates the movement to any Action or Conditional block. It contains the name of the destination block. Another of its purpose is to prevent too many links crisscrossing the chart.
* Link—a line indicating the logic flow sequence from one block to another.

A sample control logic program, depicted in Figure 2, is implemented in both ladder logic and flow chart. The control logic implements a system requirement of flipping the switch on 10 times before the lamp turns on. A counter with an accumulator keeps track of the number of times the switch is turned on. When the accumulator reaches 10, the bit value of the coil that is labeled “Done” is set. This enables the normally opened input control and energizes the lamp.  

-->

## IEC 61131-3 Standard Design Methods

* Five Methods Specified in IEC 61131-3
  * Function Block Diagram
  * Sequential Function Charts
  * Structured Text
  * Instruction List
  * Ladder Logic Diagrams


## Function Block Diagram

* Graphical language for control logic design
* Instructions that process input values and produce one or more output values.

![Function Block](function_block.png)

<!--

Function Block Diagram (FBD). A FBD, a graphical language for control logic design, describes the set of instructions that processes the input values and produces one or more output values. FBDs can be cascaded, i.e. the output of one block can be connected as input to another block. A simple implementation of a seal-in motor control logic system is shown both as ladder logic diagram and FBD in Figure 3. Note that the blocks labeled with “>=1” and “&” are the FBD implementations of the logical “OR” and “AND” Boolean gates, respectively. A complete set of FBD implementation of Boolean logic gates is found in [8].

-->

## Sequential Function Chart

* Graphical language for control logic design.
* Breaks a sequential task into States, Transitions and Actions  to describe a sequence of interactions.

![Sequential Function Chart](function_chart.png)

<!--

Sequential Function Charts (SFC). SFC is another graphical tool for control logic design. It breaks a sequential task down into States, Transitions and Actions that are graphically depicted to describe a sequence of interactions [9]. This sequence of interactions, as shown in Figure 4, flows from top to bottom.

-->
## Structured Text

* Consists of a series of instructions to implement a control logic specification.
* Instructions are very similar to those found in structured programming languages.

A sample ST program snippet is shown in the following:

```
IF COUNT < 10 THEN
  WHILE COUNT < 10 DO
    COUNT:= COUNT +1;
  END_WHILE;
END_IF;
```

## Instruction List

* Consists of a series of instructions similar to assembly language.
* Each line of instruction consists of an **optional label**, an **operator** and one or more **operand**.

A sample IL program snippet is shown in the following:

```
LD Counter
GE 10
JMPC End
Loop:
LD Counter
```

## Ladder Logic Diagrams

* Another visual or graphical programming tool for creating control logic programs.
* Consists of rungs, input/output (I/O) relays, and functional blocks.

![Ladder Logic](ladder_logic.png)

## Distinct Category of Activities for Industrial Logic Generation

* Project Coordination and Documentation
* File Creation and Management
* Memory Management
* Copying and Modification
* New Logic Development
* Debugging

<!--

In [1], Lucas noted the following six distinct categories of activity that are needed to successfully generate industrial logic:

* Project Coordination and Documentation. This describes a range of activities for the coordination of project personnel and the documentation of the project activities and output. These activities consume most of the development effort.
* File Creation and Management. This category includes activities such as file creation, version control, and management. Due to the availability of automated tools, this category takes very little time.  
* Memory Management. Due to limited storage space, this category is a very important part of the logic design process. Logic designers maintain a memory map to account for all storage spaces down to the bit level.
* Copying and Modification. This is the process of entering logic which has already been designed and is usually done by copying from either a previous project or a previously written portion of the same project. In ladder logic, logic generation follows the following sequence of steps [1]: 1) create a blank rung, 2) add contacts on that rung, 3) add a coil on the rung, and 4) enter the correct bit name for each contact or coil.
* New Logic Development. In some instances, such as the need to implement new control functions, an additional rung of logic must be developed. After the creation of the new rung, contacts, and coil, logic verification and memory map checking follow.  
* Debugging. The debugging activity is second only to project coordination and documentation in time consumption during the entire industrial logic development. The purpose of this activity is to make sure that each of the control logic implementation performs as expected.

In the design and implementation of industrial control, a good understanding of the principles of machine control is paramount. The principles of machines control, in the context of ladder logic, are presented in the next section.

-->

## Operating Cycle of Logic Controllers

* Input Scan
* Program Scan
* Output Scan
* Service Communication
* Housekeeping and Overhead

<!--

Principles of Machine Control. The ladder logic program is loaded into the controller through a control logic development software. In ladder logic, the logic program is based on electrical relay diagrams.
After the ladder logic program is loaded into the controller, placing the controller in the Run mode initiates an operating cycle. The operating cycle consists of the following series of operations performed sequentially and repeatedly, unless altered by the presence of sub-routines in the ladder logic program and system interrupts [3]:

1. Input scan - The time required for the controller to scan and read all input data.
2. Program scan - The time required for the processor to execute the instruction in the program. The execution time varies depending on the type of instruction and its status in the CPU and working memory.
3. Output scan - The time required for the controller to scan and write all output data.
4. Service communication - The part of the operating cycle in which communication takes place with other devices such as sensors, actuators, etc.
5. Housekeeping and overhead - The time spent on memory and latency overhead.

-->

## Active Learning

Active Learning Activity:
Read and write a response on the following:

Chapter 2 (Background) of
Lucas, Morrison R. (2003). Understanding and Assessing Logic Design Methodologies. Ph.D. Dissertation. Mechanical Engineering, University of Michigan.  

Note: A PDF copy of the Lucas’ Ph.D. dissertation is found in the dropbox.

## Recommended Readings

* B. Genge, P. Haller and I. Kiss, "Cyber-Security-Aware Network Design of Industrial Control Systems," in IEEE Systems Journal, vol. 11, no. 3, pp. 1373-1384, Sept. 2017.
* Georg Frey, "Hierarchical Design of Logic Controllers Using Signal Interpreted Petri Nets." Proceedings of the IFAC AHDS, Saint-Malo, France, pp. 401-406, June 2003.
* X. Koutsoukos et al., "Performance evaluation of secure industrial control system design: A railway control system case study," 2016 Resilience Week (RWS), Chicago, IL, 2016, pp. 101-108.
* M. Marcos and E. Estevez, "Model-driven design of Industrial Control Systems," 2008 IEEE International Conference on Computer-Aided Control Systems, San Antonio, TX, 2008, pp. 1253-1258.
* R. W. Lewis, “Modeling control systems using IEC 61499.” The Institution of Electrical Engineers, London, 2001.
