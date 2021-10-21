---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "21OCT2021"
subject: "ICS Network Security -- ICS Vulnerability Assessment"
subtitle: "Lab 4"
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

```
cd ~/OpenPLC_v2
node server_win.js
```

On the Raspberry Pi workstations:

1. On the command shell, execute the following commands in sequence:

```
cd ~/OpenPLC_v2
sudo node server_win.js
```

## Test Interface

Open a browser (on each host with OpenPLC installed), with the URL `http://localhost:8080`, on both of the Windows and the Debian Linux workstations. You should see a window similar to the one shown below.

![OpenPLC Homescreen](openPLC_home.png)

## Network Recon

Nessus®, is the vulnerability scanner that will be used to scan the OpenPLC server. Using the steps outlined below, perform a Vulnerability Assessment of the Modbus/TCP ICS machine (Host D) using Nessus® :

    1. Download and install Nessus® on the Attack Server (Host A).
    2. Register your Nessus® client.
    3. Perform a vulnerability scan on the Modbus/TCP ICS machine (Host D).
    4. Document your work and provide a brief analysis of the vulnerability scan output.

## What to Submit

Submit a pdf document containing:

    a. a snapshot of the vulnerability scan workspaces; and
    b. an analysis of the vulnerability scan output.
