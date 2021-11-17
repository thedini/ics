---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "21OCT2021"
<<<<<<< HEAD
subject: "ICS Network Security -- ICS Vulnerability Assessment"
subtitle: "Lab 4"
=======
subject: "Control Logic Software Development -- Ladder Logic Programming with OpenPLC and OpenPLC Editor"
subtitle: "Lab 5"
>>>>>>> 0efbbc3b85570c44a7990c36b9c0aff1aac3d67e
titlepage: true
titlepage-color: "4B5115"
titlepage-text-color: "FFFFFF"
titlepage-rule-color: "FFFFFF"
titlepage-rule-height: 2
book: true
classoption: oneside
code-block-font-size: \scriptsize
top-level-division: chapter
---

<<<<<<< HEAD
# ICS Network Security -- ICS Vulnerability Assessment

Note. This exercise assumes that you are able to install OpenPLC in the Debian Linux environment. Refer to Module 4 (Control Logic Software Development) for the instructions on installing OpenPLC. If you have completed Laboratory Exercise 1, you should have the Debian Linux with OpenPLC already installed.
In this hands-on exercise, you are required to perform a vulnerability assessment of a virtual Industrial Control Systems (ICS) with a device that is running a Modbus/TCP protocol.
Lab Environment: Make sure that the OpenPLC program is installed in the machine running the Debian Linux operating systems. This machine and the Windows machine (the attack server) need to be configured on a private network with address 192.168.10.0/24.  

Lab Files and equipment that are needed:



Note: If you have completed Laboratory Exercise 1, you may skip steps 1-3.

## Network Overview

View the following network map to guide your network configuration.

![Network Topology](lab4_topology.png)

## Requirements

Lab Files and equipment that are needed:

1. A workstation running Windows 8+ (the attack server)
2. A workstation running Debian Linux (the ICS Modbus/TCP device)
3. OpenPLC software
4. Nessus®


## Installing Linux

1. Format and install Rasbian following this guide: [RaspberryPin Install](https://www.raspberrypi.com/documentation/computers/getting-started.html)
2. Boot system and finish install
3. Install the OpenPLC using this guide: [Install OpenPLC on RaspberryPi](https://www.openplcproject.com/runtime/raspberry-pi/)
4. Configure one Raspberry Pi to serve up a Modbus Server per network map
5. Configure one Raspberry Pi to serve up DNP3 Server per network map


## Installing Windows (Cybernet)

1. Install OpenPLC Runtime on CyberNet Machines in this guide: [OpenPLC Window](https://www.openplcproject.com/runtime/windows/)
2. Configure network to allow needed prorts per network map
3. Configure "Attack" machine to have Nmap or ZenMap installed

## Startup OpenPLC

On the Windows workstation:

1. Open Cygwin
2. On the command shell, execute the following commands in sequence:
=======
# Control Logic Software Development -- Ladder Logic Programming with OpenPLC and OpenPLC Editor

## Description

Using the OpenPLC Editor, write Ladder Logic Diagram (LD) and Structured Text (ST) programs that implement the following:

a. Turn on a lamp after a switch has been turned on 3 times
b. Reset the Count Up counter using another switch

## Environment

Make sure that the OpenPLC and OpenPLC Editors programs are installed and running on your computer. If not, use the OpenPLC and the OpenPLC installation instructions found in the lecture slides.

## Sofware Needed

Lab Files that are Needed:
    1. Windows workstation running Windows 8+
    2. OpenPLC software
    3. OpenPLC Editor

## References

* [Intro to Ladder Logic](https://www.openplcproject.com/reference/basics/introduction-to-ladder-logic)
* [Contacts](https://www.openplcproject.com/reference/basics/contact)
* [Coils](https://www.openplcproject.com/reference/basics/coil)
* [First Project](https://www.openplcproject.com/reference/basics/first-project)
* [Further Reading](https://www.openplcproject.com/reference/)

## Lab Exercise/step 1

Open Cygwin -- On the command shell, execute the following commands in sequence:
>>>>>>> 0efbbc3b85570c44a7990c36b9c0aff1aac3d67e

```
cd ~/OpenPLC_v2
node server_win.js
```

<<<<<<< HEAD
On the Raspberry Pi workstations:

1. On the command shell, execute the following commands in sequence:

```
cd ~/OpenPLC_v2
sudo node server_win.js
```

## Test Interface

Open a browser (on each host with OpenPLC installed), with the URL `http://localhost:8080`, on both of the Windows and the Debian Linux workstations. You should see a window similar to the one shown below.

![OpenPLC Homescreen](openPLC_home.png)

## Network Assessment

Nessus®, is the vulnerability scanner that will be used to scan the OpenPLC server. Using the steps outlined below, perform a Vulnerability Assessment of the Modbus/TCP ICS machine (Host D) using Nessus® :

    1. Download and install Nessus® on the Attack Server (Host A).
    2. Register your Nessus® client.
    3. Perform a vulnerability scan on the Modbus/TCP ICS machine (Host D).
    4. Document your work and provide a brief analysis of the vulnerability scan output.

## What to Submit

Submit a pdf document containing:

a. a snapshot of the vulnerability scan workspaces; and
b. an analysis of the vulnerability scan output.
=======
## Lab Exercise/step 2

Open a browser on Windows with the URL http://localhost:8080. You should see a window similar to the one shown below:

![OpenPLC](open_plc.png)

## Lab Exercise/step 3

 Run the OpenPLC Editor on Windows by double clicking the OpenPLC Editor icon. You should see a windows interface similar to the following:

 ![OpenPLC Editor](openplc_editor.png)

## Lab Exercise/step 4

Create the ladder logic and ST programs using the OpenPLC Editor as specified in the Description.  

## What to Submit

Submit the following documents:

1. A PDF document containing a snapshot of the ladder logic program in the OpenPLC Editor and the Structured Test program.
2. The XML file created by the OpenPLC Editor.
3. The Structured Text program generated by the OpenPLC Editor.
>>>>>>> 0efbbc3b85570c44a7990c36b9c0aff1aac3d67e
