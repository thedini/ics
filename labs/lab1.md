---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "30SEPT2021"
subject: "ICS Networks and Protocol -- Wired Network Protocol"
subtitle: "Lab 1"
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


# Laboratory Exercise 1: ICS Network Traffic Analysis (DNP3)

## Background

DNP3 is a protocol standard that is used to define communications between Remote Terminal Units (RTU), master stations, and Intelligent Electronic Devices (IEDs). It was originally a proprietary model developed by Harris Controls Division and designed for Supervisory Control and Data Acquisition (SCADA) systems. DNP3 is a master/slave control system protocol. DNP3 implements a four-layer subset of the OSI 7 layer model. The layers are the application, data link, physical, and pseudo-transport layers. The pseudo-transport layer includes routing, flow control of data packets, and transport functions such as error-correction and assembly/disassembly of packets. The data link header contains two Start bytes (0x0564) that help the receiver determine where the frame begins. The Length specifies number of octets of the remainder of the frame excluding the Cyclic Redundancy Check (CRC) section. The Data Link Control octet is used for the sending and receiving link layers for coordination. The DNP3 data link frame is depicted in Figure 1.

![DNP3](dnp3_frame.png)

The 2-octet Destination Address specifies which DNP3 device should process the data, and the 2-byte Source Address identifies the DNP3 device sender. With the 2-byte addressing scheme, there are over 65,500 available addresses in which every DNP3 device is required to have a unique address for sending and receiving messages to and from each other. Three destination addresses are reserved by DNP3 as broadcast addresses. The data payload is divided into blocks with each block containing a pair of CRC octets for every 16 data octets except for the last block. The pseudo-transport layer has the responsibility of breaking long application layer messages into smaller packets sized for the link layer to transmit, and, when receiving, to reassemble frames into longer application layer messages. Note that the data link layer can only handle a maximum of 250 data octets.

The Wireshark Network Protocol Analyzer ([www.wireshark.org](www.wireshark.org)) is an open-source packet  capture and analyzer tool that runs on most computing platforms including Windows, macOS, Linux, and UNIX.
This laboratory project assumes that you have downloaded and installed Wireshark including the Windows Packet Capture Library (WinPCap). You will not be capturing but will concentrate on analyzing ICS network packets in this exercise. Captured ICS network packet (pcap) files are provided in a folder labeled “CapturedPacketFiles.”

## Preparation

[DNP3 Deep Dive](https://youtu.be/9opKs1Krh5Y)

## Lab Environment

Make sure that the Wireshark and WinPCap programs have been installed.

## Lab Files and Software that are Needed

1. DNP3 packet (pcap) file
2. Wireshark
3. WinPCap
4. Microsoft Windows

## Lab Exercise

1. Start Wireshark.
2. Open the file named **dnp3_read.pcap**
3. Locate the packet with **DNP 3.0 protocol**
4. Perform a deep packet inspection of the DNP 3.0 packet.

## Submission

1. Submit a document that has snapshot of the Wireshark window interface for each one of the steps above.
2. Submit a document containing an answer to each of the following:
  a) Other than the protocol name, what specific value(s) would identify a packet as a DNP 3.0 protocol?
  b) What are the DNP source and destination addresses?
  c) What function code does the DNP 3 packet payload carry?
  d) What are the two CRC values? What is the purpose of each?
  e) What is the DNP 3 control value? Describe each of those control fields.
3. Develop an algorithm to calculate the CRC. Comment your code and be prepared to explain.
