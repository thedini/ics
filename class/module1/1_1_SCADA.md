---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "25 AUG 2021"
subject: "Intro & SCADA"
subtitle: "Class 1-1"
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


# Lesson 1 -- Intro and SCADA

## Introduction

* What damage can your home computer or a business information system cause?

<!--
Disruptions of information technology in our critical infrastructures such as power generation systems, transportation systems, drinking water and waste treatment systems, and defense systems, to name a few, can cause a serious damage to our economy and well-being. In a recent study [4] conducted by the United States Government Accountability Office (GAO) on critical infrastructure protection, the lessons learned from the first Cyber Storm [3] exercise have yet to be fully addressed. In October, 1997, the report of the President’s Commission on Critical Infrastructure Protection acknowledged that, due to the increasing dependence on information and communication systems, there is a widespread capability for hackers to exploit critical infrastructure vulnerabilities [1]. Further, the report argued the urgent need for federal investment in critical infrastructure protection research and development. In October 2001, the Bush administration created the President’s Critical Infrastructure Protection Board through Executive Order 13231. The purpose of the Board is to coordinate all government activities related to the protection of information systems and networks supporting critical infrastructures. The Board and the Department of Energy have developed the non-prescriptive twenty-one (21) steps to improve cybersecurity of Supervisory Control and Data Acquisition (SCADA) networks [2].

-->

## Cyber Physical Systems

* Where computers meet the real world
* Controlling things in physical space

## What could go wrong?

* [INL Report on History of ICS Incidents](https://www.osti.gov/servlets/purl/1505628)


## Supervisory Control & Data Acquisition

* Supervisory Control and Data Acquisition (SCADA) systems are made up of instruments, computers, and applications that provide controls and data acquisitions
* Obviously they play a major role in our critical infrastructure and require a high level of protection from threats.

<!--
Supervisory Control and Data Acquisition (SCADA) systems are made up of instruments, computers, and applications that provide controls and data acquisitions for essential commodities and services for our daily sustenance and activities. It is obvious that they play a major role in our critical infrastructure and require a high level of protection from threats propagated through physical or electronic media. The interdependence of critical infrastructures has been investigated extensively and an article in the December 2001 IEEE Control Systems Magazine identifies SCADA communications as a common link between these systems. SCADA systems collect data and perform centralized monitoring and control. The data is collected from distributed controllers, sensors, and communication devices that may be scattered over a wide geographical area.
-->


## SCADA -- HMI

![A Human Machine Interface](HMI.png)

<!--
Human Machine interface (HMI). An HMI is the interface between the operator and the SCADA system. It provides graphical and textual displays that facilitates the control and the operation of the system. Further the HMI provides the operator critical alerts and insights depicting the status of the system. An example HMI is shown in Figure 1.
-->

## SCADA -- Data Historian


<!--
Data Historian. A Data Historian is simply a database of events and information on devices and processes in the SCADA system. It may either be an in-house designed and implemented database system or a more robust commercial grade database system such as Microsoft™ SQL Server® or Oracle™ Database.

-->

## SCADA -- Master Terminal Unit

![A Master Terminal Unit](MTU.png)

<!--

Master Terminal Unit (MTU). An MTU is the main controller of the system. It facilitates a two-way data communication and control of field devices such as sensors, Remote Terminal Units (RTUs), Programmable Logic Controllers (PLCs), Intelligent Electronic Devices (IEDs), and Programmable Automation Controllers (PACs). An example MTU is shown in Figure 2.

-->

## SCADA -- Remote Terminal Unit

![A Remote Terminal Unit](RTU.png)

<!--
Remote Terminal Unit (RTU). An RTU acts as the interface between the MTU and the other field devices such as the IEDs, PACs, PLCs and sensors. Typically, the RTU gathers information from field devices and stores them until such time when the MTU requires those data. An example RTU controlled by a cellular broadband modem by the MTU is shown in Figure 3.
-->

## SCADA -- Programmable Logic Controller

![A Programmable Logic Controller](PLC.png)

<!--

Programmable Logic Controller (PLC). A PLC is a self-contained computing device that is geared mostly for industrial control. It is programmed to realize the various functions required by industrial processes such as robot controls, equipment operations, status diagnostics, etc. The PLC instruction set may include logic, timing, counting, communication, math, input/output (I/O) control, etc. An Ethernet-enabled PLC is shown in Figure 4.

-->


## SCADA -- Programmable Automation Controller

![Programmable Automatino Controller](https://3l4sbp4ao2771ln0f54chhvm-wpengine.netdna-ssl.com/wp-content/uploads/2018/04/PAC-Applications-Opto22-768x717.jpg)

<!--

Programmable Automation Controller (PAC). A PAC is very similar to the PLC but contains more elaborate functionalities such as faster processors, advanced communication capability, database integration, and advanced adaptability.

-->

## SCADA -- Intelligent Electronic Device

![An Intelligent Electronic Device](IED.png)

<!--

Intelligent Electronic Device (IED). An IED facilitates the communication between the MTU or RTU with polling field devices such as actuators and sensors. In some instances, an IED may contain analog input sensors, analog output, communication system, and program storage. An example IED that collects data from multiple sensors is shown in Figure 5.

-->

## System Layout

![An Example System Layout](layout.png)

<!--

An example SCADA System layout depicted in Figure 6 shows the components and general configuration of a SCADA system. The control center, which collects and manages field data, includes the network routers, the HMI, engineering workstations, and the data historian. The field sites may include the PLCs, the IEDs, the actuators, and the data gathering sensors. The communication between the field devices and the control center is facilitated by a Wide Area Network (WAN) comprising of devices operating on various communication channels such radio, satellite, broadband, wifi, optical fiber, cable, or telephone lines.

-->


## ISA95

![The ISA95 Layers of an SCADA System](ISA95.png)

* Production and Control Processes
* Supervision and Monitoring
* Operation Management
* Operation Business Management

<!--

In contrast to the above, the International Society of Automation’s (ISA) ISA95 standard delineates the SCADA architecture into four levels: production and control process, supervision and monitoring, operation management and business operation management [15]. The four operating levels are depicted in Figure 7 and are detailed in what follows.

-->

## ISA95 -- Production and Control Processes

<!--

Production and Control Processes. This level includes the control and manipulation of physical processes and consists mostly of PLCs or RTUs. Although the activities within this level do not directly interact with production processes, they can have a direct impact on the status, efficiency, and/or organization or processes [16]. For instance, the measured value by a sensor may not directly feed into the production process but can have a major effect on controlling the efficiency of the process.

-->

## ISA95 -- Supervision and Monitoring

<!--

Supervision and Monitoring. This level includes the supervision and monitoring activities as a result of control and production processes. At this level, software and hardware systems such as HMI and switches/gateways are provided to enable monitoring, control, and supervision capabilities [16].

-->

## ISA95 -- Operation Management

<!--

Operation Management. This level includes the systems that are tasked to carry out the manufacturing processes and operations management. At this level, the Data Historian, the communication network controllers, the business operation servers, and the security appliances such as firewalls and Intrusion Detection Systems (IDS)/Intrusion Prevention Systems (IPS) are located.

-->

## ISA95 -- Operation Business Management


* Business Managment Framework
* Centered around planning and resource management
<!--

Operation Business Management. All business-related activities and solutions, such as Enterprise Resource Planning (ERP) systems and Business Intelligence (BI) systems, are found at this level. Primarily, the software and hardware systems at this level aStouffer, K. V. Pilitteri, S. Lightman, M. Abrams, and A. Hahn, “Guide to Industrial Control Systems (ICS) Security.” NIST Special Publication 800-82rev2. National Institute of Standards and Technology, U.S. Department of Commerce. Website: http://dx.doi.org/10.6028/NIST.SP.800-82r2. May, 2015.

Note: Copy of the document is found in the resources folder.re installed to provide support for the overall management of business activities. These systems are also the main interface to the Internet and, as such, should be well protected. Further, the hardware and software systems at this level make the bulk of the entire Information Technology (IT) component of the enterprise while those found at the lower levels constitute the Operational Technology (OT) component.

-->

## Perdue Model

![Purdue Model](purdue.jpg)

## Supplemental Reading

* “Section 2.3.2: SCADA Systems” --Stouffer, K. V. Pilitteri, S. Lightman, M. Abrams, and A. Hahn, “Guide to Industrial Control Systems (ICS) Security.” NIST Special Publication 800-82rev2. National Institute of Standards and Technology, U.S. Department of Commerce. Website: http://dx.doi.org/10.6028/NIST.SP.800-82r2. May, 2015.
* R. Ejesh and Z. Zhonglin, "Safety of the SCADA Systems in Power Systems by Using Industry Protocols Data Communication," 2017 4th International Conference on Information Science and Control Engineering (ICISCE), Changsha, 2017, pp. 1705-1708.
* Y. Maccarana, A. Cologni and F. Previdi, "Design of a HTML5 SCADA system," 2016 IEEE 2nd International Forum on Research and Technologies for Society and Industry Leveraging a better tomorrow (RTSI), Bologna, 2016, pp. 1-5.
* B. Atlagić, M. Čokić and M. Šagi, "Concept of a SCADA system designed for education and research," 2014 22nd Telecommunications Forum Telfor (TELFOR), Belgrade, 2014, pp. 1047-1050.


<!--

## References

* [1] President’s Commission on Critical Infrastructure Protection. “Critical Foundations-Protecting America’s Infrastructures.” Website: http://www.fas.org/sgp/library/pccip.pdf.
* [2] President’s Critical Infrastructure Protection Board and the Department of Energy “21 Steps to Improve Cyber Security of SCADA Networks.” Website:   http://www.oe.netl.doe.gov/docs/prepare/21stepsbooklet.pdf
* [3] United States Department of Homeland Security. “Cyber Storm Exercise Report,” September 12, 2006. Website: http://www.dhs.gov/xlibrary/assets/prep_cyberstormreport_sep06.pdf.
* [4] United States Government Accountability Office (GAO), “Critical Infrastructure Protection DHS Needs to Fully Address Lessons Learned from Its First Cyber Storm Exercise.” Report GAO-08-825, September 2008.
* [5] Krutz, Ronald, Industrial Automation and Control System Security Principles Protecting the Critical Infrastructure, 2nd Edition. International Society of Automation (ISA). Research Triangle Park, NC. 2017.
* [6] Stouffer, K. V. Pilitteri, S. Lightman, M. Abrams, and A. Hahn, “Guide to Industrial Control Systems (ICS) Security.” NIST Special Publication 800-82rev2. National Institute of Standards and Technology, U.S. Department of Commerce. Website: http://dx.doi.org/10.6028/NIST.SP.800-82r2. May, 2015.
-->

## Creative Commons

![Creative Commons](cc.png)

Originally by: Eman El-sheikh via Clark.center
Adapted for use at the US Coast Guard Academy
