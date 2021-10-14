---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "14OCT2021"
subject: "ICS Network Security -- ICS Reconnaissance"
subtitle: "Lab 3"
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

# ICS Network Security -- ICS Reconnaissance


Note. This exercise assumes that you are able to install OpenPLC in both the Windows and Debian Linux environment (RaspberryPi). Refer to documentation online for installing OpenPLC on both platforms.

Your first task will be to build your network and configure your PLC servers, this including configuration of firewalls.

In this hands-on exercise, you are required to perform a reconnaissance of a virtual Industrial Control Systems (ICS) network and discover the devices that are running two protocols that are typical in ICS: Modbus/TCP and DNP3.

Lab Environment: Make sure that the OpenPLC program is installed in machines running the Windows and Debian Linux operating systems. These three machines and a primary Windows machine (the reconnaissance host running Zenmap) need to be configured on a private network with address 192.168.X.0/24.  Where "X" is your router subnet.

## Network Overview

View the following network map to guide your network configuration.

![Network Topology](https://www.openplcproject.com/runtime/windows/)

## Requirements

Lab Files and equipment that are needed:
1. Two workstations running Windows 8+ (Modbus/TCP ICS and Attack Server)
2. Two workstations running Debian Linux (DNP 3 ICS and Modbus/TCP ICS)
3. OpenPLC software (on the ICS machines)
4. Zenmap (on the Attack Server)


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

Open a browser (on each host with OpenPLC installed), with the URL http://localhost:8080, on both of the Windows and the Debian Linux workstations. You should see a window similar to the one shown below.

![OpenPLC Homescreen](openPLC_home.png)

## Network Recon

Open and use the Zenmap or nmap network reconnaissance and mapping tool to determine the following information:

    1. The IP address of each of the ICS hosts.
    2. The MAC address of each of the ICS hosts.
    3. Each of the services and corresponding port that are opened in each hosts.
    4. The operating system that is running in each host.
    5. Any other devices on the network

## What to Submit

    Submit the following documents:

        1. A pdf document containing:

            * a description of the network and its function
            * a snapshot of each of the Zenmap runs with the command and output workspaces; and
            * a complete and detailed network map of the entire system (including your prior devices); and
            * a logical diagram of how data and information flows (ports and functions); and
            * the answer(s) to each of the required information.
