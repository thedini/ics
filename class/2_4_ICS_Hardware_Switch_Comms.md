---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "TBD"
subject: "Industrial Control System Hardware -- Switch and Communications"
subtitle: "Class 2-4"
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

# Industrial Control System Hardware -- Switches and OCmmunication Adapters

## Learning Outcomes

Upon completion of this lesson, students should be able to:

* Describe an industrial managed switch.
* Describe a controller chassis.
* Describe a communication adaptor.


## Warmup

Consider the following questions:

* What is an industrial managed switch?
* How do diverse ICS protocols communicate?

## Industrial Managed Switch

* Helps alleviate the burden of the ever-increasing demand for more connected devices on the Ethernet network infrastructure
* An industrial managed switch facilitates the integration of IT and OT in an enterprise
* Reduces configuration time and cost

<!--

An industrial managed switch helps alleviate the burden of the ever-increasing demand for more connected devices on the Ethernet network infrastructure. An example of these managed switches is the Allen-Bradley® Stratix 5700™.  The switch is a compact, scalable Layer 2 managed switch with embedded Cisco technology for use in applications with small isolated, to complex networks. It is an industrial managed switch that is co-developed by Rockwell Automation and Cisco and facilitates the seamless integration of Operations Technology (OT) with Information Technology (IT) with tools and technology that are common to both. This convenient feature reduces configuration time and cost.


-->

## Industrial Managed Switch

![Managed Switch](images/managed_switch.png)

## Industrial Managed Switch Features

* Provides secure integration with the enterprise network
* Typically a Layer 2 device
* With a Power over Ethernet module, data and power connections are integrated

<!--

A more advanced industrial managed switch, Rockwell Automation Stratix 8000®, is shown on Figure 8. This industrial Ethernet switch built with Cisco technology is a modular managed switch with a powerful feature set that provides secure integration with the enterprise network using tools familiar to IT professionals. It allows easy setup and diagnostics from within the Rockwell Automation Integration Architecture using tools familiar to manufacturing professionals. While the Stratix 8000 is a Layer 2 switch, the next in line switch, the Stratix 8300 is a Layer 3 switch that supports routing between Subnets and VLANs. A Power over Ethernet (PoE) module, which can pass electrical power along with data on Ethernet cabling, can be added to this switch. This allows a single cable to provide both data connection and electrical power to devices such as wireless access points – reducing wiring and improving the ability to turn devices on/off for power savings and added security [4].

-->
## Diverse Communication

* Chassis-based controller system
* Handles multiple communication protocols: Ethernet/IP, DeviceNet, ControlNet, Data Highway Plus
* Layers CIP over standard TCP/IP and UDP/IP

<!--

In order to accommodate diverse communication protocols, a chassis-based controller system is made available by manufacturers of control equipment. A notable chassis-system is the ControlLogix system which is manufactured by Allen-Bradley ™. This system, as shown in Figure 9, has the capability of handling multiple communication protocols such Ethernet/IP, Hart, DeviceNet, ControlNet, Data Highway Plus, Foundation Fieldbus, and Ethernet. Further, it supports programming languages such as Ladder Logic, Structured Text, Function Blocks, and Sequential Functions. The ControlLogix Ethernet/IP network enables a complete suite of control, configuration, and data collection services by layering the Common Industrial Protocol (CIP) over the Transport/Network protocol tandems such as TCP/IP and UDP/IP. In addition, the Ethernet/IP network provides the following features [6]:

-->
## Ethernet/IP Network Features

* HMI interaction and data tagging
* Message encapsulation with TCP/IP or UDP/IP protocol
* Physical network connection with fiber or copper
* Compatibility with industrial managed switches
* Time synchronization
* Media redundancy and
* Application layer compatibility with ControlNet and DeviceNet networks

## Multiplue Device Configuration

![Multiple Device Configuration](images/multiple_device_config.png)

## Multiple Device Schematic

![Multi Device Schematic](images/multi_schematic.png)

<!--

A schematic diagram depicting multiple devices connected on multiple networks is shown in Figure 10. In this sample configuration, the ControlLogix chassis has six control modules:
* DeviceNet module that controls a variable motor PowerFlex drive;
* ControlNet module controlling a FLEX™ Distributed I/O;
* Ethernet module that controls a Distributed Ethernet Ring network;
* Ethernet module that enables HMI via a FactoryTalk® Server;
* HART module that controls flowmeters; and
* ControlLogix Processor (1756-L85E with 32MB User memory)

-->

## Module Controller Adapter

![Modular Controller Adapter](images/modular_controller_adapter.png)

<!--

Another modular adaptor chassis, shown in Figure 11, is the SLC 500 modular controller system. The configured controller system consists of the chassis itself, power supply, a CPU module (SLC 5/03), an input module, an output module, an analog input/output module, and a communication module running Distributed Network Protocol 3 (DNP3). The processor module (SLC 5/03) in this system supports the following instruction set [7]: Bit, Timer, Comparison, Basic Math, Move, Copy, and Bit Shift, Sequencer, Jump and Subroutine, Messaging, Set and Interrupt, FIFO and LIFO, Proportional Integral Derivative, Advanced Math and Trigonometric Functions, Indirect Addressing, and Floating Point Math.

-->

## Reading

G. Kálmán and D. Orfanus, "Measuring latencies over industrial Ethernet switches," 2013 21st Telecommunications Forum Telfor (TELFOR), Belgrade, 2013, pp. 365-368.

L. Qin, C. Qin and F. Jiao, "Research and design of industrial Ethernet switch based on IEEE1588 standard," 2011 International Conference on Advanced Power System Automation and Protection, Beijing, 2011, pp. 1583-1586.

G. Geampalia, F. Hartescu, O. Chenaru and G. Florea, "Communication Technologies for Complex Industrial Systems," 2017 21st International Conference on Control Systems and Computer Science (CSCS), Bucharest, 2017, pp. 401-405.
