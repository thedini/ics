---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "7OCT2021"
subject: "ICS Networks and Protocol -- Wired Network Protocol -- Modbus"
subtitle: "Lab 2"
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


# Laboratory Exercise 2: ICS Network Traffic Analysis (Modbus)

## Background

Modbus is a proprietary serial communications protocol originally published by Modicon (now Schneider Electric). It is used with programmable logic controllers (PLCs). Modbus, the most widely deployed ICS protocol, is an application layer messaging protocol. Transactions can either be a query/response type, where only a single slave is addressed, or a broadcast/no response type where all slaves are addressed. generic Modbus frame is depicted in Figure 1.

![Modbus Frame](modbus_frame.png)

TThe single octet Address field identifies the controller/device to which the request/response is being directed. The single octet Function Code can be any code from one of these three categories: Public, User-defined, and Reserve function codes. The Data field contains the information that is being requested, the exception code, or the information, such as the addresses and number of registers, which are being passed to the server. The Error-Check field contains the Longitudinal Redundancy Check (LRC) information for the ASCII mode and for the RTU mode, the Cyclic Redundancy Check (CRC) information.

The Modbus organization, Modbus.org, extended the Modbus protocol to work over the Transmission Control Protocol (TCP) by encapsulating the Modbus PDU with the Modbus TCP Application Data Unit. This protocol is registered to utilize port 502 and is realized by augmenting the standard Modbus PDU with a Modbus Application Protocol (MBAP) header as shown in Figure 2.

![Modbus PDU](modbus_pdu.png)

The Wireshark Network Protocol Analyzer (www.wireshark.org) is an open-source packet  capture and analyzer tool that runs on most computing platforms including Windows, macOS, Linux, and UNIX.

This laboratory project assumes that you have downloaded and installed Wireshark including the Windows Packet Capture Library (WinPCap). You will not be capturing but will concentrate on analyzing ICS network packets in this exercise. Captured ICS network packet (pcap or pcapng) files are provided in a folder labeled “CapturedPacketFiles.”


## Preparation

Watch the following vidoes to get an overview on Modbus and Modbus TCP:

* [Modbus Overview](https://youtu.be/txi2p5_OjKU)
* [Modbus Deep Dive](https://youtu.be/-TtGYXf0JVo)
* [Modbus Packet Analysis with Wireshar](https://youtu.be/OAsLdXzKQo8)

## Lab Environment

Make sure that the Wireshark and WinPCap programs have been installed.

## Lab Files and Software that are Needed

1. Modbus packet (pcap) file
2. Wireshark
3. WinPCap
4. Microsoft Windows

## Lab Exercise

1. Start Wireshark.
2. Open the file named **ModbusSmall.pcapng**
3. Locate the packet with **Modbus/TCP protocol**
4. Perform a deep packet inspection of the Modbus packets.

## Submission

1. Submit a document that has snapshot of the Wireshark window interface for each one of the steps above.
2. Submit a document containing an answer to each of the following:
  a) Other than the protocol name, what specific value(s) would identify a packet as a Modbus/TCP protocol?
  b) What are the IP source and destination addresses? What type of device is each of these IP addresses assigned to?
  c) On frame #4 describe the action that the source device is trying to accomplish?
  d) On frame #2 what is the transaction ID? What is the function code for that transaction?
  e) On frame #8 what are the TCP ports and the MAC addresses that are involved in the transaction?
3. Capture an 802.11 wifi packet (unique to each student) from the ICS network you developed.
  a) Break down the packet annotating each part of the packet
  b) Describe the purpose of the packet.
  c) Build a diagram (similar to those found in this document) of the packet to assist in understanding the various parts of the 802.11 protocol.
