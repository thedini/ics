---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "18OCT2021"
subject: "ICS Network Security -- ICS Vulnerability Assessment"
subtitle: "Class 4-2"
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

# ICS Network Security -- ICS Vulnerability Assessment

## Learning Outcomes

Upon completion of this lesson, the student should be able to:

* Describe vulnerability assessment (VA)
* Understand the common ICS vulnerabilities and the various VA techniques
* Perform a vulnerability assessment of an OpenPLC server using Nessus®

## Warm Up

Consider the following questions:

* What is a vulnerability assessment?
* What types of vulnerabilities exist in PLC devices?

## Vulnerability Assessment Techniques

* Network Scanning. The objective of this technique is to identify the network configuration and discover the connected devices in the network.
* Vulnerability Scanning. Performs a vulnerability scan on each of the devices for security weaknesses.
Log Review. An inspection of the system and security logs to uncover vulnerabilities.
* Integrity Checking. A review of system files using checksums and hash signatures to reveal tampered files.

## More Vuln Assessment Techniques

* Physical Access Review. Checking the access policy on the physically secured perimeter.
* System Access and Authorization Review. A review of the access and authorization policy and enforcement mechanism.
* Penetration Testing. Using the results of the other techniques, penetration testing emulates the behavior of the attacker in trying to get an unauthorized access into the system.

## Common ICS Vuln Causes

Common ICS Software/ Product Security Weaknesses. Sources of security issues are the lack of pervasiveness of security culture among developers and the deficiency of secure software design and coding practices.

## ICS Vulnerabilities -- Common

* Improper Input Validation
* Poor Code Quality
* Permissions, Privileges, and Access Controls
* Improper Authentication
* Insufficient Verification of Data Authenticity
* Cryptographic Issues
* Credentials Management
* ICS Software Security Configuration and Maintenance (Development)

## ICS Vulnerabilities -- Configuration

Common ICS Configuration Weaknesses. The category is concerned with the manner in which the ICS equipment are installed, configured, and maintained.

* Permissions, Privileges, and Access Controls
* Improper Authentication
* Credentials Management
* ICS Security Configuration and Maintenance
* Planning/Policy/Procedures
* Audit and Accountability

## ICS Vulnerabilities -- Weakness

Common ICS Network Security Weaknesses. The ICS network architecture, in conjunction with the entire enterprise network, must be securely designed through segmentation and segregation.

## ICS Vulnerabilities -- Weakness

* Common ICS Network Design Weaknesses
  * No security perimeter defined
  * Lack of network segmentation
  * Lack of DMZs
  * Firewalls non-existent or improperly configured
  * Firewalls by-passed
* Weak Firewall Rules
* ICS Network Component Configuration (Implementation)     Vulnerabilities
  * Network devices not securely configured
  * Port security not implemented

## ICS Vulnerabilities -- Weakness

* Audit and Accountability
* Network architecture not well understood
* Weak enforcement of remote login
* Poor monitoring of Intrusion Detection Systems (IDS)

## Vulnerability Assessment using OpenPLC and Nessus

* OpenPLC  is an open source software that is designed and implemented to emulate a physical PLC.
* Nessus is a prominent vulnerability scanners in the security market.

<!--
## Building and Starting an OpenPLC Server

The official OpenPLC setup guide for Linux is located at http://www.openplcproject.com/getting-started-linux.

* Install the OpenPLC dependencies. In the terminal, enter the following commands one line at a time:

```
sudo apt-get update
sudo apt-get install build-essential pkg-config bison flex
sudo apt-get install autoconf automake libtool make nodejs git
```

* Now clone the OpenPLC GitHub repository:
git clone https://github.com/thiagoralves/OpenPLC_v2.git
* After the clone is complete, build the application

```
cd OpenPLC_v2
./build.sh
```

* When the build is finished, the a menu will be displayed. Enter 1 to select the “Blank” driver.


##  Running the OpenPLC Server

* Next, start the server:

`sudo nodejs server.js`

*Open a web browser and navigate to http://localhost:8080.

![Open PLC](open_plc.png)



## Installing Nessus®

Nessus is the vulnerability scanner that will be used to scan the OpenPLC server.

* Register for Nessus Home at https://www.tenable.com/products/nessus-home.
* You will then be provided a link to download and install the Nessus client.
* You should receive an activation code in the email you used to register.
* After Nessus is installed, open a web browser and navigate to https://localhost:8834.
* When prompted, enter the activation code, create a new user account, and wait for the installation to complete.
* Once it is finished, you will see the Nessus Scans dashboard.

-->

## Performing the Vulnerability Scan

* Click on the “New Scan” button. Select “Basic Scan”.
* Enter the required parameters for the new scan.
* Enter that IP address in the “Targets” field. Click “Save” to create the scan. Click the play button to launch the scanner.
* Click on the scan name, then click on the host running OpenPLC.

## Summary of the Vulnerability Scan

* By clicking on a specific vulnerability, a detailed description of that vulnerability will be displayed.
* In summary, an attacker of an ICS (here simulated by an OpenPLC) server could potentially:
  * Read the discrete inputs.
  * Read or write to the coils.
  * Obtain the device’s slave ID.
* All of the above could be accomplished without an attacker providing any form of authentication.
