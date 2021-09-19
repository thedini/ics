---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "15SEPT2021"
subject: "Industrial Control System Hardware -- MTU/RTU"
subtitle: "Class 2-2"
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


# ICS Hardware Master Terminal Units, Remote Terminal Units

## Learning Outcomes

Upon completion of this lesson, students should be able to:

* Describe an MTU and an RTU
* Describe the functions of an MTU and an RTU
* Describe the properties of an RTU


## Warm up

Consider the following questions:

* What is an MTU? What is an RTU?
* What are the components of an MTU? an RTU?
* What are the properties of an RTU?

## Master Terminal Unit

* Primary controller in an ICS
* Facilitates a two-way data communication and control of field devices
* Two basic components: a Human Machine Interface (HMI) and a Communication Controller

![MTU](MTU.png)

<!--

A Master Terminal Unit (MTU) is the primary controller in an industrial control system.

It facilitates a two-way data communication and control of field devices.

An MTU is composed of two basic components: a Human Machine Interface (HMI) and a Communication Controller. The HMI can be as simple as a single engineering workstation or as complex as a sophisticated operations center. A Communication Controller is made up of advanced network equipment, such as routers and gateways, and programmable logic controllers that facilitate the ability to provide real-time processing of information and controls.

The figure below shows a Master Terminal Unit (MTU) for a Water Distribution System.

-->


## Remote Terminal Unit

* A field device that is equipped with wired or wireless radio communication interfaces
* Purpose is to perform data collection and control functions for ICS
* The two figures below are examples of RTU

<!--

A Remote Terminal Unit (RTU) is a field device that is equipped with wired or wireless radio communication interfaces.

Its main purpose is to perform data collection and control functions for DCS and/or SCADA systems.  A PLC in the field that is remotely accessible and manipulated via radio signals is also considered as an RTU. Radio communication protocols may include 802.11 (WiFi), 802.16 (Broadband), 900 MHz radio, etc.

The RTU on the left is controlled via cellular communication;

The RTU on the right is controlled by a 900-Mhz radio transceiver.


-->

## RTU

![RTU](RTU.png)

## RTU Functions

* Actuate
* Measure
* Collect
* Detect
* Communicate

<!--

The basic functions of a typically RTU include the following:

* **Actuate** - The RTU would set into motion the intended action by a field device such as an actuator, a relay, or motor.

* **Measure** - The measurement function may involve process variables such as temperatures, pressure, volume, etc.

* **Collect** - The RTU is used in the collection of data from field devices and equipment.

* **Detect** - The detection function of an RTU may coincide with the measurement function. For instance, in the monitoring of liquid level, the level is constantly measured and monitored which, in turn, triggers the detection of reaching the threshold value. At other instances, it can simply be a triggering mechanism built-in the RTU to detect motion, vibration, smoke or fire.

* **Communicate** - Perhaps the most important function of an RTU is to communicate or transfer information to the MTU. This information may include, among others, measurement data, event logs, and equipment statuses.
-->

## RTU Properties

* Ruggedness
* Flexibility
* Cost Effectiveness
* Secure Transmission
* Sufficient Storage
* Speed and Robustness in Communication
* Low Maintenance
* Data Annotation
* Power Resilience

<!--

An RTU, being predominantly a field device, must be designed and built with the following indispensable properties:

* **Ruggedness** - An RTU must be able to withstand tough conditions and a harsh environment that are induced by man or nature.
* **Flexibility** - An RTU must be flexible enough to adapt to any available communication protocol.
* **Cost Effectiveness** - The cost of an RTU and its associated deployment must be justified by a reasonable Return of Investment (ROI).
Secure Transmission. Data transmitted by the RTU from the field must uphold the three tenets of information security: confidentiality, integrity, and availability.
* **Sufficient Storage** - An RTU must have sufficient storage capacity to be able to store process data in cases of communication downtime and processing delay.
Speed and Robustness in Communication. An RTU must be configured with a robust communication capability. In addition, a high communication speed is desirable for real-time processing.
* **Low Maintenance** - Due to its remote location, an RTU must be built with very little need for periodic maintenance and field inspections.
* **Data Annotation** - An RTU must be capable of data annotation or labeling in order for the Main Terminal Unit (MTU) to properly distinguish each data item.
* **Power Resilience** - An RTU must be supported by backup power to be able to remain in operating mode in cases of primary power failure. This can be accomplished by portable batteries or solar power.

-->

## References

* A. I. Gunawan, P. E. S. Sanjaya, B. Sumantri, C. Wiryono and A. Hendrawan, "PLC-based control system for Lube oil system and gland steam condenser system on steam turbine," 2017 International Electronics Symposium on Engineering Technology and Applications (IES-ETA), Surabaya, Indonesia, 2017, pp. 171-178.

* K. Yau, K. P. Chow, S. M. Yiu and C. F. Chan, "Detecting anomalous behavior of PLC using semi-supervised machine learning," 2017 IEEE Conference on Communications and Network Security (CNS), Las Vegas, NV, USA, 2017, pp. 580-585.

* A. Kaur and D. Bansal, "Monitoring and controlling of continue furnace line using PLC and SCADA," 2016 5th International Conference on Wireless Networks and Embedded Systems (WECON), Rajpura, 2016, pp. 1-5.
