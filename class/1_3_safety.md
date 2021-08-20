---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "25JAN2021"
subject: "Safety Systems"
subtitle: "Class 1-3"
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

# Safety Systems


## Learning Outcomes

Upon completion of this lesson, students should be able to:

* Describe a Safety system.
* Identify safety system tools.
* Describe basic safety system functions.

## Quick Review

* SCADA vs DCS
* Stuxnet

## Ice Breaker

Consider the following questions:

* What is the purpose of safety systems?
* What is the relationship of safety systems and security?
* What are the tools and products that are needed to implement safety systems?

## Safety Systems

* “Safety is the state of being relatively free from harm, danger, injury, or damage.” -American Society of Safety Engineers (ASEE)
* A compliance-dependent approach to safety is not an optimum methodology.
* Adopting a proactive system safety approach, risks and hazards can be identified early and control mechanisms can be put in place.
* System safety effort is constrained by operational effectiveness, time, and resources.

<!--

The American Society of Safety Engineers [8] defined safety as “the state of being relatively free from harm, danger, injury or damage.”
A compliance-dependent approach to safety, relying on codes, standards, and regulations and on one or two engineers, is not an optimum methodology. As pointed out by Stephenson [9], standards and regulations tend to lag behind rapidly changing technology which could, possibly, prevent the achievement of optimum safety. By adopting the proactive system safety approach, risks and hazards can be identified early and control mechanisms can be put in place to mitigate or prevent those from happening.

-->

## Safety vs Security

* Difference between safety and security is not well defined
* The two terms are used interchangeably
* A quick distinction:
  * Safety as the state of being free from harm
  * Security as the assurance that safety remains constant
* People working in an industrial setting should recognize safety and security are complementary and should be treated as such

<!--

The difference between safety and security is not well defined. At times, the two terms are used interchangeably. One way to look at it is to think of safety, as defined above, as the state of being relatively free from harm and security as the assurance that safety remains constant. At the very least, people working in an industrial setting should recognize safety and security are complementary and should be treated as such.

-->


## Safety System Products

<!--

System safety effort, whose primary objectives are to identify, analyze, and control hazards, is constrained by operational effectiveness, time, and resources [9]. In order to facilitate this effort, systems safety products are developed and applied. These products include, but are not limited to, the following:
-->

* **System Safety Program Plan** The purpose of this plan is to identify the specific system safety requirements for the entity/product/environment that is of interest.
* **Preliminary Hazard List** This document embodies the initial assessment of hazards identified early in the life cycle of the entity/product/environment that is of interest.
* **Preliminary Hazard Analysis** This is an extension of the Preliminary Hazard List. It contains additional hazards, the hazard analysis, recommended controls and the level of residual risk after the controls have been applied.
* **Hazard Tracker** This is a living document in a way that it keeps a historical record of all hazards encountered, the corrective actions, and the controls that are in place to mitigate or prevent those hazards from becoming realizations.

## More Safety System Products

* **Subsystem Hazard Analysis** This document provides a detailed analysis of each hazard associated with a specific subsystem.
* **Operating Hazard Analysis**  This document provides a detailed analysis of hazards that pertain to the operations and maintenance of the system. These include human factors such as procedures, training, and machine interfaces.
* **Change Analysis Report** This report contains the safety analyses associated with system changes or patches.
* **Accident Analysis Report** This report contains an analysis of each accident, the cause, the controls in place, and the mitigating or preventive actions taken.

<!--

For a detailed description of each of the above, the astute reader is referred to Stephenson’s work [9

-->

## Safety Instrumented Systems

* **Safety Instrumented Systems (SIS)** are installed to protect humans, physical assets, and the manufacturing environment from hazardous conditions.
* Two SIS Functions:
  * Continuous functions--safety instrumented control functions.
  * On-demand functions--safety instrumented protection functions.

<!--

With the advancements of automation, safety systems are designed to be heavily instrumented and interconnected. Thus, the advent of Safety Instrumented Systems (SIS). SIS are installed to protect humans, physical assets, and the manufacturing environment from hazardous conditions. More specifically, SIS are instrumented systems used to implement one or more safety instrumented functions [10].
As described in IEC 61511-1 Mod [10], there are two basic Safety Instrumented Functions: continuous or on-demand. The continuous functions are referred to as safety instrumented control functions while the on-demand functions are the safety instrumented protection functions.

-->

## Application Software Safety Requirements
<!--

Automated processes are needed to efficiently implement these safety instrumented functions. In order to accomplish that goal, application software need to be designed and developed. The application software safety requirements should include the following functions [10]:

-->
* Enable the process to remain in a safe state;
* Monitor and manage system faults;
* Provide an online testing of safety instrumented functions;
* Provide an offline testing of safety instrumented functions;
* Facilitate the safe modification of the SIS;
* Provide an interface with other non-safety related functions.

## Active Learning

Read [NIST 800-82](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r2.pdf) Section 3.3.1: Safety


## Supplementary Readings:

E. Jharko and E. Sakrutina, "On creating safety control systems for high operation risk plants," 2016 International Siberian Conference on Control and Communications (SIBCON), Moscow, 2016, pp. 1-6.

P. D. Lalwani, P. Dutta, H. K. Patel, N. Rastogi and K. K. Gotewal, "Advanced safety control system for industrial articulated robots," 2017 International conference of Electronics, Communication and Aerospace Technology (ICECA), COIMBATORE, India, 2017, pp. 241-245.

## Creative Commons

![Creative Commons](cc.png)

Originally by: Eman El-sheikh via Clark.center
Adapted for use at the US Coast Guard Academy
