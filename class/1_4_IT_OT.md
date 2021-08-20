---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "1FEB2021"
subject: "IT vs OT"
subtitle: "Class 1-4"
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

# Information Technology (IT) vs Operational Technology (OT)


## Learning Outcomes

* Compare and contrast IT and OT.
* Identify the implication of merging of IT and OT to security.

## Quick Review

* What is the difference between safety and security?
* What caused the BPT Attack?
* What case study do you want?

## Ice Breaker

* What differentiates IT from OT?
* What is the purpose of having IT systems connected to OT systems?
* Can IT and OT coexist without seriously weakening security?

## Information Technology (IT) vs Operational Technology (OT)

* Computers for people (and computers)
* Computers for machines

![Networks](https://images.squarespace-cdn.com/content/v1/55b5f693e4b0cb0617cd9116/1560533353316-35AF82RANSHR80LRL7EN/ke17ZwdGBToddI8pDm48kBF30jSm9YwW1CSK7dksfIR7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0luUmcNM2NMBIHLdYyXL-Jx26OsUsdtRqeCAL0cq5lxSysSIUmqCzEbBa3cJWj2FRg/Canva+-+Information+Technology+Computer+Network%2C+Telecommunication+Ethernet+Cables+Connected+to+Switch..jpg)

<!--
An Informational Technology (IT) system consists of the computing, networking, and software components that facilitate the processing of information to support the business objectives of an enterprise. Operational Technology (OT) system pertains to the computing, control, and communication devices and software that are used to monitor and control processes and information in an industrial or manufacturing environment. One can view the IT system as a support for the business activities of the enterprise while the OT system provides support for the operating processes.

-->
## OT Control Room

![Control Room](https://www.arcweb.com/sites/default/files/Images/blog-images-3/Grid%20Control%20Room.JPG)

## IT and OT Convergence

* IT and OT had separated
* Then we got "efficient" converging the platforms
* This convergence introduced security issues.

<!--

Traditionally, IT and OT systems are completely segregated but the newly found convenience of connectivity and the demand by stakeholders for immediate access to field or operating information somehow enforced the co-mingling of Information Technology (IT) systems with Operational Technology (OT) systems. While this scheme presents some advantages, it enables security issues that can have a major impact on the OT systems.

-->

## IT and OT Comparison

|              | Information Technology                      | Operational Technology |
|--------------|---------------------------------------------|------------------------|
| Purpose      | Information Processing | Monitoring and Control |
| Architecture | Enterprise-wide PC and Server               | Real-Time embedded     |

<!--
### Purpose

The principal purpose of IT is to provide for the information processing requirements of the enterprise. These nuggets of information are critical to the decision making and the management of business operations.  On the other hand, the primary purpose of the OT system is to provide for the effective and efficient monitoring and control of manufacturing and/or industrial processes and equipment. In essence, OT is responsible for the product to be delivered by the business enterprise that is supported by IT.

### Architecture

While an IT system consists of all the enterprise-wide computing and communication systems to support the entire business operation such as those involving human resources, procurement, accounting, sales, etc., an OT system is built around embedded systems, sensors, and other equipment that comprise an industrial automation system.

-->
## IT and OT Comparison

|                 | Information Technology              | Operational Technology                             |
|-----------------|-------------------------------------|----------------------------------------------------|
| Interface       | GUI PC, Terminal                    | HMI, sensors, actuators, electromechanical devices |
| Data Repository | Database System                     | Data Historian                                     |
| Owners          | Corporate, private, public entities | Corporate, utility, cooperative                    |


<!--

### Interfaces

An IT system typically provides Graphical User Interfaces (GUI) and web browsers to facilitate business operations and transactions. An OT system enables the effective monitoring and control of processes and floor operations through Human Machine Interfaces (HMI) and electromechanical controls. Much of the physical interfacing activities are enabled through sensors and actuators which, in turn, triggers the control systems. An example of this is the level sensor of a chemical tank which sends the information to the controllers to start or stop the chemical pumps.

### Data Repository

Information within the enterprise is typically managed the IT’s database system. In the OT system, data and logging information are usually stored in the historian. The historian is similar to a database system in IT. However, due to the control system requirement for real-time operations, the historian provides a much faster read/write capability than a typical database system. Another feature that is found on historians but not on database systems is the more powerful compression capability. This feature is necessary due to the huge amount of data that is stored in it. Just imagine the amount data collected is when the historian is set to collect the information in several sensors every 10 seconds every hour of every day for several years.

### Ownership

The ownership of an IT system belongs to the enterprise. However, one may think of ownership as the entity managing the system. In this regard, the ownership of the IT system is the IT system manager and the staff which will include the database system administrator, the network administrator and technicians, the system programmers, and application developers. On an OT system, the real owner is the utility company or operator, the manufacturing or the industrial company. Again, looking as the aspect of managing the OT system, the ownership really belongs to the operators, the engineers, and the system managers.

-->

## IT and OT Comparison

|                         | Information Technology      | Operational Technology                   |
|-------------------------|-----------------------------|------------------------------------------|
| Processing Requirements | Near real-time or batch     | Real-time                                |
| Connectivity            | IP Networks                 | Serial, proprietary, industrial networks |
| Roles                   | business or private support | Control of process and equipment         |


<!--

### Processing Requirement

Most IT system activities require non-real time processing. Emails and file transfers are typical application examples that are not urgent and can wait. Corporate video conferencing is an activity that may require an enhance quality of service but is not as critical as those found in OT systems. The real-time processing requirement that is imposed on OT systems is due to the criticality of the operation. This can range from shutting down pumps, enabling outlet valves, dispensing liquids, increasing the speed of motors, etc. These are operations that need real-time responses and should be handled accordingly.

### Connectivity

The typical IT system connectivity is enabled by the de-factor network standard: Transmission Control Protocol/ Internet Protocol (TCP/IP). On the OT system, there exists a plethora of proprietary and non-proprietary protocols that enables the connectivity of devices, controllers, sensors, actuators, and equipment. These protocols include, among others, Modbus, Ethernet/IP, Fieldbus, Distributed Network Protocol 3 (DNP3), Common Industrial Protocol (CIP), and Modbus/TCP.

### Role

The principal role of an IT system is to support the people running the business operations of an enterprise. The OT system provides support for the controllers that enable process automation.

-->

## Active Learning

Read [NIST 800-82](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r2.pdf) Section 2.4: Comparing IT and OT Systems

## Creative Commons

![Creative Commons](cc.png)

Originally by: Eman El-sheikh via Clark.center
Adapted for use at the US Coast Guard Academy
