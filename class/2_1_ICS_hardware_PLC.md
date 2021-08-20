---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "TBD"
subject: "Industrial Control System Hardware -- PLC"
subtitle: "Class 2-1"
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


# ICS Hardware -- The PLC

## Learning Outcomes

Upon completion of this lesson, students should be able to:

* Describe a PLC.
* Discuss the components of a PLC and their respective functionalities.
* List the guidelines for PLC selection.
* Describe the disadvantages of using a PLC.

## Warm up

Consider the following questions:

* What is a PLC?
* What are the components of a PLC and how they function individually?
* What are the things that need to be considered when procuring a PLC?
* What are the disadvantages of PLCs compared to traditional computers?

## Programmable Loci Controller (PLC)

* A self-contained computing device that is geared mostly for industrial control.
* Introduced by Richard Morley of Bedford Associates in 1968.
* Designed to automate the functions of relay logic systems.
* Developed to address the issue of relay system failure that is frequently caused by overheating physical contacts.

![PLC](../PLC.png)
<!--

A Programmable Logic Controller (PLC) is a self-contained computing device that is geared mostly for industrial control. It is programmed to realize the various functions required by industrial processes such as robot controls, equipment operations, status diagnostics, etc. The PLC instruction set may include logic, timing, counting, communication, math, input/output (I/O) control. An Ethernet-enabled PLC is shown in the figure below.

The first PLC, introduced by Richard Morley of Bedford Associates in 1968, is known as the Modular Digital Controller (Modicon). It is designed to automate the functions of relay logic systems. Previous to its invention, relay systems tended to fail which created a tedious troubleshooting process for technicians to find and fix the problematic relay. In essence, PLCs, which are robust devices and sturdy in a harsh industrial environment, are used to address the issue of relay system failure that is frequently caused by overheating physical contacts. Further, the ease of customizing the functionality of a PLC through programming and its modularity makes it conducive for widespread deployment.

-->

## Disadvantages of PLCs

* Can not handle complex computations.
* Limited processing capability and working memory.
* Requires  a communication module.
* Needs an additional graphical user interface.

<!--
Despite the proven merits of PLCs, they do have disadvantages.
Unlike computers, they cannot handle complex computations due to a limited central processing unit (CPU) and a small working memory. In addition, it requires additional interface modules for communication and graphical display.

-->

## PLC Componenets

![PLC Diagram](images/PLC_diagram.png)

## PLC Selection Considerations

* Cost
* Processor capability
* Storage capacity
* Power requirements
* Connectivity/Protocol
* Input/Output capability and capacity
* Programming
* Compatibility

<!--
Due to the proliferation of PLCs in the market today, choosing a PLC can a be daunting task. Here is a non-exhaustive list of items to be considered when choosing a PLC:

Cost-tradeoff between performance and affordability

Processor capability-refers to the PLC’s ability to deliver expected functions

Storage capacity-the PLC must have adequate storage space in both volatile as well as static memory

Power requirements-power can either be DC or AC with different wattage

Connectivity/Protocol-this varies widely to several protocol choices such as Modbus, Ethernet/IP, Profibus, DNP3, etc.

Input/Output capability and capacity-One must decide on how many I/O interfaces, AC or DC I/O ports, capability of interfaces, etc.

Programming-the ease of programming and application development is paramount in deciding which PLC to use

Compatibility-the compatibility with other PLCs, devices, sensors, actuators, equipment, and working environment must also be considered. Obviously, PLCs operating in very well maintained and conditioned buildings may not work well in very harsh industrial settings.
-->
