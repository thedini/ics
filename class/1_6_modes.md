---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "TBS"
subject: "Modes and Types of ICS Systems"
subtitle: "Class 1-6"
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

# Open-loop Systems vs Closed-loop Systems

## Leaning Outcomes

* Describe a PLC
* List the different modes of PLC operations

## Warm Up

* What are PCS?
* What are the principal PCS modes of operation?
* What are the security issues confronting PCS?

## Process Control Systems


Process Control Systems (PCS) are primarily used for monitoring  and controlling the manufacturing or industrial processes

![PCS](PCS.png)

Source: GYassineMrabetTalk. [CC BY-SA 3.0 (https://creativecommons.org/licenses/by-sa/3.0) or GFDL (http://www.gnu.org/copyleft/fdl.html)], via Wikimedia Commons.

<!--

Process Control Systems (PCS) are primarily used for electronically monitoring and controlling the manufacturing or industrial processes. In addition, PCSs are also used in conjunction with Safety Systems in detecting unsafe conditions and protecting humans and the environment. The figure below depicts a process control system that monitors and controls the ph-value of a mixture through a sensor, a automatic controller, and a pressure sensitive valve.


-->
## Process Control Systems

* The principal objective of process control is to maintain the controlled variable at a steady state.
* The process control mechanism is triggered by factors such as external disturbances, change in output specification, change in input parameters, and varying process rates.

## PCS Modes

* **Derivative** - This control mode is used to address the issue of a sudden change or deviation of the controlled variable value.    
* **Integral** - This control mode is used to address the issue of the constant difference between the set-point value and the controlled variable value.
* **On-Off** - This control mode is used for processes wherein the controlled variable value changes at a very slow pace.
* **Proportional** - The proportional mode of control is used to respond to a controlled variable value that has deviated from the set-point value. The magnitude of response is in direct proportion to the difference between the controlled variable value and the set-point value.

## PLC Controller
