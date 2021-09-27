---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "20SEPT2021"
subject: "Industrial Control System Hardware -- HMI and Historian"
subtitle: "Class 2-3"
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

# Industrial Control Systems Hardware -- Human Machine Interface and Historians

## Learning Outcomes

* Describe an HMI.
* Describe a Data Historian.
* List the applications of a Data Historian.
* List the advantages of a commercial off-the-shelf Data Historian.

## Warm Up

* What is an HMI? What is a Data Historian?
* What are the main applications of a Data Historian?
* What are the advantages of acquiring a commercial off-the-shelf Data Historian over an in-house developed system?

## Human Machine Interface

* An ICS is often furnished with an HMI
* Purpose is to assist an operator to efficiently monitor and control the process activities and equipment
* It provides visual, audio, and text alarms to initiate an alert on the critical status of the system

![HMI](../images/HMI2.jpg)

<!--
Human Machine interface (HMI). An ICS is often furnished with an HMI to assist the operator to efficiently monitor and control the process activities and equipment. To supplement this function, an HMI provides visual, audio, and text alarms to initiate an alert on the critical status of the system
-->

## Data Historian

* A major component of an ICS
* Also known as Process Historian
* A database management system that stores information pertaining to system events, process variables, equipment statuses, environment variables, and other control information

<!--
Data Historian. Another major component of an ICS is the Data Historian. The Data Historian (also known as Process Historian) is a database management system that stores information pertaining to system events, process variables, equipment statuses, environment variables, and other control information.

-->

## Data Historian applications

Prominent usefulness of a Data Historian is found in the following areas:

* Process control
* Production management
* Safety and environment monitor
* System security management
<!--

Where:

* Process control. Controlling and monitoring of process variables such as speed, temperature, pressure, flow, etc.
* Production management. Managing production input and output levels, material and operating costs, equipment capacity and utilization, quality control, and personnel efficiency.
* Safety and environment monitor. Monitoring of safety processes, alarms and critical events, failure rates, incident and response information, and environmental data.
* System security management. Manage system security events, monitor data exfiltration, security data collection and analytics, and monitor communication network performance.

-->

## Data Historian applications

Data Historians are typically found in the following industrial and manufacturing applications:

* Food and beverage industrial plants
* Power and utility generation centers
* Automobile manufacturing plants
* Plant and building energy management
* Batch and continuous manufacturing processes
* Cloud data centers


## Data Historian Build vs Buy

When opting for a Commercial Off The Shelf (COTS) solution you get:

* Data acquisition interfaces
* Robust redundancy
* Efficency and speed
* Compression
* Security
* Standard query

<!--

A Data Historian may either be an in-house designed and implemented database system or a more robust commercial grade database system built on top of enterprise-grade database management systems such as Microsoft™ SQL Server® or Oracle™ Database. A commercial off-the-shelf database server has a definite advantage over an in-house developed system. These include, among others, the following:

* The availability of a data acquisition interface with control system equipment and intelligent electronic devices.
* The robustness features of data redundancy, transaction checkpoints, and other fail-over features.
* The capability of fast data collection and processing.
* The provision for an efficient data storage through compression.
* The built-in data security through encryption and access control mechanisms.
* Effective data query and retrieval.

-->

## Historian

![FactoryTalk® Data Historian Architecture](../images/historian.png)

<!--

The Data Historian configuration shown below depicts a FactoryTalk® Historian SE Architecture with the FactoryTalk® Directory installed on the Historian server computer. The Data Historian server in this configuration has the Asset Framework, Analysis, Directory, and Data Management services in one computer.

-->

## Readings

A. Shahsiah, R. E. Brown and M. Ly, "Reliability and life expectancy of modern SCADA equipment in underground installations: SCADA Equipment in PG&E secondary underground distribution networks," 2017 Resilience Week (RWS), Wilmington, DE, 2017, pp. 198-205.

T. Jankowski, G. Davis, J. Holmes and G. Kemper, "Increasing data historian efficiency," 2011 IEEE-IAS/PCA 53rd Cement Industry Technical Conference, St. Louis, MO, 2011, pp. 1-14.

T. Dang, "Integration of Power Plant information system with Business information system in the open electricity market: challenges and solutions," 2007 5th IEEE International Conference on Industrial Informatics, Vienna, 2007, pp. 1209-1213.
A. Fras and T. Dang, "Improving industrial application's performances with an Historian," Industrial Technology, 2004. IEEE ICIT '04. 2004 IEEE International Conference on, 2004, pp. 718-721 Vol. 2.
