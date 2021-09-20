---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "7SEP2021"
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

<!--

• Derivative. This control mode is used to address the issue of a sudden change or deviation of the controlled variable value from the set-point value. This rate of change can be regarded as the error rate. The rate of response is proportional to the error rate in the controlled variable value. When the error rate is positive (increasing), the response rate increases as well to neutralize the increase in error rate. As the error rate starts to become stable up to the maximum level, the response rate slows down.    
• Integral. This control mode is used to address the issue of the constant difference between the set-point value and the controlled variable value. This constant difference, also referred to as the offset, often occurs when the proportional mode (described below) is applied. The system applies an integral function to continuously add or subtract to the controller output until the offset cease to exist.
• On-Off. This control mode is used for processes wherein the controlled variable value changes at a very slow pace. This condition appears mostly in processes where temperature and/or pressure values are controlled. This control mode works on binary condition: fully-on or fully-off. As the controlled variable value reaches the upper set-point value, the controller is turn on or off accordingly; likewise, when it reaches the lower set-point value, the controller is turn on or off in response to the set condition.
• Proportional. The proportional mode of control is used to respond to a controlled variable value that has deviated from the set-point value. The magnitude of response is in direct proportion to the difference between the controlled variable value and the set-point value (also called the error value).


-->

<!--

## References

References:
[1] President’s Commission on Critical Infrastructure Protection. “Critical Foundations-Protecting America’s Infrastructures.” Website: http://www.fas.org/sgp/library/pccip.pdf.

[2] President’s Critical Infrastructure Protection Board and the Department of Energy “21 Steps to Improve Cyber Security of SCADA Networks.” Website:   http://www.oe.netl.doe.gov/docs/prepare/21stepsbooklet.pdf

[3] United States Department of Homeland Security. “Cyber Storm Exercise Report,” September 12, 2006. Website: http://www.dhs.gov/xlibrary/assets/prep_cyberstormreport_sep06.pdf.

[4] United States Government Accountability Office (GAO), “Critical Infrastructure Protection DHS Needs to Fully Address Lessons Learned from Its First Cyber Storm Exercise.” Report GAO-08-825, September 2008.

[5] Krutz, Ronald, Industrial Automation and Control System Security Principles Protecting the Critical Infrastructure, 2nd Edition. International Society of Automation (ISA). Research Triangle Park, NC. 2017.

[6] Stouffer, K. V. Pilitteri, S. Lightman, M. Abrams, and A. Hahn, “Guide to Industrial Control Systems (ICS) Security.” NIST Special Publication 800-82rev2. National Institute of Standards and Technology, U.S. Department of Commerce. Website: http://dx.doi.org/10.6028/NIST.SP.800-82r2. May, 2015.
[7] The Automation, Systems, and Instrumentation Dictionary, 4th Edition International Society of Automation (ISA), Research Triangle, NC., 2003
[8] Dictionary of Terms Used in the Safety Profession. American Society of Safety Engineers, Des Plaines, IL, 1981.
[9] Stephenson, Joe, System Safety 2000, A Practical Guide for Planning, Managing, and Conducting System Safety Programs. Van Nostrand Reinhold, NY, 1991.

[10] American National Standard, ANSI/ISA-84.00.01 Part 1 (IEC 61511-1 Mod). Functional Safety: Safety Instrumented Systems for the Process Industry Sector-Part 1: Framework, Definitions, System, Hardware and Software Requirements. International Society of Automation (ISA), Research Triangle, NC. September, 2004.
[11] Chipley, Michael, “Cybersecurity Healthcare Building Control Systems.” Journal of the National Institute of Building Sciences, August, 2016. Pp. 32-35. Washington, DC.
[12] Bartelt, Terry, Industrial Automated Systems Instrumentation and Motion Control, Delmar, Cengage Learning, Clifton Park, NY 2011.

[13] AspenCore, “Closed-loop Systems.” Website:   http://www.electronics-tutorials.ws/systems/closed-loop-system.html. 2017.

[14] GYassineMrabetTalk. [CC BY-SA 3.0 (https://creativecommons.org/licenses/by-sa/3.0) or GFDL (http://www.gnu.org/copyleft/fdl.html)], via Wikimedia Commons. Website: https://commons.wikimedia.org/wiki/File%3AAuxostat_schematic.svg.
[15] ISA-95. “ISA-95.01.  Enterprise-Control Systems Integration,” Website: https://isa-95.com/

[16] ENISA. “Communication network dependencies for ICS/SCADA Systems,” February, 2017. Website: https://www.enisa.europa.eu/publications/ics-scada-dependencies.

-->
