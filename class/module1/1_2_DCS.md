---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "19JAN2021"
subject: "Distributed Control Systems"
subtitle: "Class 1-2"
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

# Distributed Control Systems

## Leaning Outcomes

* Describe a DCS.
* Enumerate the basic components of Automated processes are needed to efficiently implement these safety instrumented functions. In order to accomplish that goal, application software need to be designed and developed. The application software safety requirements should include the following functions [10]:  a DCS.
* Compare and contrast a SCADA system and a DCS.

## Quick Review

* SCADA
* HMI
* PLC

## Ice Breaker

* What was the most interesting ICS Attack from the INL document?

## Leaning Focus

* What is the difference between SCADA and DCS?
* What are the overlapping functions?Automated processes are needed to efficiently implement these safety instrumented functions. In order to accomplish that goal, application software need to be designed and developed. The application software safety requirements should include the following functions [10]:

## Distributed Control Systems (DCS)

* What is a DCS?
  * “… control achieved by intelligence that is distributed about the process to be controlled, rather than by a centrally located single unit.”-Automation Systems and Instrumentation Dictionary
  * “… are integrated as a control architecture containing a supervisory level of control overseeing multiple, integrated sub-systems that are responsible for controlling the details of a localized process.” - National Institute of Standards and Technology (NIST)

<!--

The Automation, Systems and Instrumentation Dictionary [7] defines DCS as the “control achieved by intelligence that is distributed about the process to be controlled, rather than by a centrally located single unit.”
NIST SP 800-82r2 [6] states that DCS “are integrated as a control architecture containing a supervisory level of control overseeing multiple, integrated sub-systems that are responsible for controlling the details of a localized process.”
An example DCS implementation is depicted in Figure 7. This multi-level DCS includes components from the field level all the way up to the enterprise level. Similar to a SCADA system, the main subsystem at theAutomated processes are needed to efficiently implement these safety instrumented functions. In order to accomplish that goal, application software need to be designed and developed. The application software safety requirements should include the following functions [10]:  supervisory level includes, among others, the control server, the HMI and Historian, that facilitates management, monitoring, data gathering, and control capability for the system. The control server communicates data set points to and from the distributed field controllers, which control their process actuators based on control server commands and sensor feedback from process sensors [6].
In Figure 7, the field control devices include a PLC, a process controller, a single loop controller, and a machine controller. These field control devices enable the closed-loop process control techniques. The fieldbus networks are used as communication channels to connect the field devices.

-->
## DCS Implementation

![DCS Diagram](DCS.png)


## SCADA vs DCS -- Similarities

* SCADA and DCS are very similar
* The similarities between a SCADA system and a DCS are mostly found in the components that they employ and the functionality of each of those devices.

<!--

SCADA systems and DCS, at first glance, appear to be very similar. Although there are very striking similarities between the two systems, there are also prominent features that distinguish one from the other. The following discussions compare and contrast these two types of control systems.  

**Similarities**Automated processes are needed to efficiently implement these safety instrumented functions. In order to accomplish that goal, application software need to be designed and developed. The application software safety requirements should include the following functions [10]:

The similarities between a SCADA system and a DCS are mostly found in the components that they employ and the functionality of each of those devices. These components include, among others, the HMI, the Historian, the PLCs, and the Control Server.

-->
## SCADA vs DCS -- Differences

The main differences between a SCADA system and a DCS are in their respective operational focus and scope.
* **Operational thrust** -- SCADA system iAutomated processes are needed to efficiently implement these safety instrumented functions. In order to accomplish that goal, application software need to be designed and developed. The application software safety requirements should include the following functions [10]: s event and data driven; DCS is process driven.
* **Operational scope** -- SCADA system is more dispersed; DCS is mostly limited to local scope
* **Operational control** -- SCADA system has limited process control capability; DCS has the capacity to implement advanced process control techniques.

<!--
**Differences**
 The main differences between a SCADA system and a DCS are in their respective operational focus and scope.
* Operational thrust. SCADA system is event and data driven; DCS is process driven.
* Operational scope. SCADA system is more dispersed spanning multiple geographical locations; DCS is mostly limited to local environment such as a factory or manufacturing floor.
* Operational control. SCADA system, which is designed primarily for system monitoring and data collection, has limited process control capability; DCS, with its multiple controllers, has the capacity to implement advanced process control techniques.

-->

## DCS Implementations

* In some implementations, such as those in the electric power generation facilities, the DCS works in conjunction with SCADA systems.
* DCS can be regarded as an integrated control system that manages multiple control sub-systems.
* Control is usually achieved by deploying feedback or feedforward control loops to maintain desired set points.
* With an ever-increasing demand for immediate access to operational information, DCS and SCADA systems are becoming more integrated in the corporate network

<!--

In some implementations, such as those in the electric power generation facilities, the DCS works in conjunction with SCADA systems. The DCS controls the operation while sending information to the SCADA system to control production output based on transmission and distribution demands. Thus, one can perceive DCS as an integrated control system that manages multiple control sub-systems that are responsible for the operation of local processes. The control is usually achieved by deploying feedback or feedforward control loops to automatically maintain desired set points [6]. With an ever-increasing demand for immediate access to operational information for just-in-time decision making, DCS and SCADA systems are becoming more integrated in the corporate network. Thus, the complexity of integrating Information Technology (IT) with Operational Technology (OT) becomes an additional issue in the information security landscape.
-->

## Active Learning

Read [NIST 800-82](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r2.pdf) Section 2.3.3: Distributed Control Systems

## Additional Reading

* S. A. Dadenkov, A. N. Kamenskikh and E. L. Kon, "Algorithm for design fieldbus infrastructure of DCS design of fieldbus-network," 2017 XX IEEE International Conference on Soft Computing and Measurements (SCM), St. Petersburg, 2017, pp. 213-216.
* G. Kolmare, P. Bhase and A. Deshpande, "Development of control system for an acid solution formation plant using DCS," 2016 International Conference on Computing, Communication and Automation (ICCCA), Noida, 2016, pp. 977-981.

## Creative Commons

![Creative Commons](cc.png)

Originally by: Eman El-sheikh via Clark.center
Adapted for use at the US Coast Guard Academy
