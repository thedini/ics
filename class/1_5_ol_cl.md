---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "8FEB2021"
subject: "Open Loop vs Closed Loop Systems"
subtitle: "Class 1-5"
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

## Learning Outcomes

* Compare and contrast open-loop and closed-loop systems.
* List the main functions of open-loop and closed-loop systems.
* List the components of open-loop and closed-loop systems.

## Quick Review

* What are the main differences between IT and OT Systems?
* Why would we connect an OT system to an IT System?
* What models are put in provide best security practice when connecting IT and OT systems?

## Open-loop vs Closed-loop Systems

* Industrial control systems are classified by the way they control process variables such as flow rates, fluid levels, temperatures, pressures, motor speeds, material properties, robotic maneuvers, etc.
* The classification can either be open-loop (for manual control) or closed-loop (for automated control)

## Open-loop Systems

Control is usually manual with little or no provision for handling external disturbances

![Open-loop](open_loop.png)

<!--

The open-loop system is the simplest control system. The feed-forward process continues until a steady-state (balanced) condition is reached. The control is usually manual and with little or no provision for handling external disturbances which can eventually lead to an unstable condition. The figure above depicts an open-loop production mixing system. An operator periodically checks the quality of the mixture on the output. The system may initially be in steady-state condition but some external disturbance may have been introduced that affected the output. The operator recognizes this problem and manually adjusts either or both of the input controls.

-->

## Closed-loop Systems

Feedback control systems that monitors the output and sends back information to the input in order to obtain the desired output.

![Closed-loop](closed_loop.png)

<!--

These are feedback control systems that monitor the output and send back information to the input in order to obtain the desired output. We present the same product mixing system as that is used in the open-loop system. The major differences are the two feedback lines that automatically send signals to the controllers. This closed-loop system is shown in Figure 8. The sensor on the output monitors the mixture composition and sends a signal to either or both of the controls on the input to make the necessary adjustments in order to get the desired mixture property. The following enumerates the main functions of closed-loop systems [13]:

-->


## Functions of CLosed-loop Systems

* Reduce error by automatically adjusting the system input;
* Improve the stability of a system;
* Automatically adjust the system sensitivity;
* Enhance robustness against external disturbances;
* Produce a reliable and repeatable performance.

## Principal Components of Loop Systems

* Process variable
* Measured variable
* Manipulated variable
* Measurement device
* Feedback signal
* Controller
* Actuator
* Disturbance

<!--

* Process variable. This is the variable that is maintained and controlled in the manufacturing or industrial process. Also called the controlled variable.
* Measured variable. This is the controlled variable at the point when it is actually measured.
* Manipulated variable. A variable that can be changed by an actuator or controller based on certain parameters. For example, in the product mixer above, the output mixture property is the manipulated variable and the flow rates of input_1 and input_2 are the controlled variables.
* Measurement device. The device that performs the measurement of the controlled variable and communicates it to a controller. This device can be a simple thermocouple or a sophisticated sensor.
* Feedback signal. This is the output of the measurement device.
* Controller. This device receives the feedback signal from the measurement device and performs a control function to manipulate the controlled variable. The control implementation may be performed by a PLC.
* Actuator. This is the device the performs the actual manipulation of the controlled variables. For example, the actual control of the amount of input_1 and input_2 in the mixer system is put into effect by the gradual opening and closing of the intake valves (actuators).
* Disturbance. This is can be a physical or logical factor that affects the stability of the control system. It could be a sudden change in pressure, a malfunctioning sensor, a failing actuator, a non-standard process material, etc.

-->

## References

[12] Bartelt, Terry, Industrial Automated Systems Instrumentation and Motion Control, Delmar, Cengage Learning, Clifton Park, NY 2011.

[13] AspenCore, “Closed-loop Systems.” Website:   http://www.electronics-tutorials.ws/systems/closed-loop-system.html. 2017.

## Creative Commons

![Creative Commons](cc.png)

Originally by: Eman El-sheikh via Clark.center
Adapted for use at the US Coast Guard Academy
