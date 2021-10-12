---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "29SEPT2021"
subject: "ICS Networks and Protocol -- Wired Network Protocol"
subtitle: "Class 3-1"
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

# ICS Network Protocol -- Wired Network Protocol

## Learning Outcomes

Upon completion of this lesson, students should be able to:

* Describe the various wired ICS protocols.
* Describe some of the features that distinguishes one protocol from the others.

## Warm up

Consider the following questions:

    • What specific protocol information would uncover a Modbus packet? a DNP3 packet? an Ethernet/IP packet?
    • What protocol(s) are pre-dominantly used in utility distribution?
    • What is a Common Industrial Protocol (CIP)?

<!--

Industrial control system protocols range from wired to wireless. Wired protocols include Ethernet Industrial Protocol (Ethernet/IP), Common Industrial Protocol (CIP), Modbus, Modbus Transmission Control Protocol (Modbus/TCP), Distributed Network Protocol version3 (DNP3), Process Field Bus (Profibus), DeviceNet, Controller Area Network (CAN, 2013), and Ethernet for Control Automation Technology (EtherCAT) [1]. With the ever increasing risk that ICS are being subjected to, it is imperative that cybersecurity professionals gain a good understanding of the communication protocols with which these systems operate and the threats that exist in securing them.

-->
## DNP3

Distributed Network Protocol 3

* Used to define communications between Remote Terminal Units (RTU), master stations, and Intelligent Electronic Devices (IEDs).
* Originally designed for SCADA systems.
* Master/slave control system protocol and is an accepted standard by the electric, oil & gas, waste/water, and security industries.

<!--

Distributed Network Protocol Version 3 (DNP3). DNP3 is a protocol standard that is used to define communications between Remote Terminal Units (RTU), master stations, and Intelligent Electronic Devices (IEDs). It was originally a proprietary model developed by Harris Controls Division and designed for Supervisory Control and Data Acquisition (SCADA) systems.

-->

## DNP3 - Network Config

* There are numerous system architectural configurations for DNP3.
* A typical multi-drop configuration that includes one master station and multiple outstation devices is shown in the figure below.

![Standard DNP3 Layout](dnp3_network.png)

<!--
<!--
DNP3 is a master/slave control system protocol and is an accepted standard by the electric, oil & gas, waste/water, and security industries [7]. There are numerous system architectural configurations for DNP3. A typical multi-drop configuration that includes one master station and multiple outstation devices is shown in Figure 1.

-->

## DNP3 Description

* A four-layer subset of the OSI 7 layer model: Application, Data link, Physical, and Pseudo-transport layers.
* The pseudo-transport layer includes routing, flow control, and transport functions such as error-correction and assembly/disassembly of packets .
* The data link header contains two Start bytes (0x0564) that help the receiver determine where the frame begins.
* The Length specifies number of octets of the remainder of the frame excluding the Cyclic Redundancy Check (CRC) section.
* The Data Link Control octet is used for the sending and receiving link layers for coordination.

<!--

DNP3 is a four-layer subset of the OSI 7 layer model. The layers are the application, data link, physical, and pseudo-transport layers. The pseudo-transport layer includes routing, flow control of data packets, and transport functions such as error-correction and assembly/disassembly of packets [7]. The data link header contains two Start bytes (0x0564) that help the receiver determine where the frame begins. The Length specifies number of octets of the remainder of the frame excluding the Cyclic Redundancy Check (CRC) section. The Data Link Control octet is used for the sending and receiving link layers for coordination [8]. The DNP3 data link frame is depicted in Figure 2.

-->


## DNP3 Frame

* The Data link frame of DNP3 is shown below.
* The 2-octet Destination Address specifies which DNP3 device should process the data, and the 2-byte Source Address identifies the DNP3 device sender.
* The data payload is divided into blocks with each block containing a pair of CRC octets for every 16 data octets except for the last block

![DNP3 Frame](dnp3_frame.png)

<!--

The 2-octet Destination Address specifies which DNP3 device should process the data, and the 2-byte Source Address identifies the DNP3 device sender. With the 2-byte addressing scheme, there are over 65,500 available addresses in which every DNP3 device is required to have a unique address for sending and receiving messages to and from each other. Three destination addresses are reserved by DNP3 as broadcast addresses. The data payload is divided into blocks with each block containing a pair of CRC octets for every 16 data octets except for the last block.  
The pseudo-transport layer has the responsibility of breaking long application layer messages into smaller packets sized for the link layer to transmit, and, when receiving, to reassemble frames into longer application layer messages [8]. Note that the data link layer can only handle a maximum of 250 data octets.
The application layer fragments a message depending on the receiver’s buffer size which ranges between 2048 to 4096 bytes. Consequently, a fragment of size 2048 must be broken into 9 frames by the transport layer before passing on to the data link layer.

-->

## Modbus

* Proprietary serial communications protocol originally published by Modicon.
* Modbus is an application layer messaging protocol.
* Transactions can either be a query/response type or a broadcast/no response type.

<!--

This is a proprietary serial communications protocol originally published by Modicon (now Schneider Electric). It is used with programmable logic controllers (PLCs). Modbus, the most widely deployed ICS protocol, is an application layer messaging protocol. Transactions can either be a query/response type, where only a single slave is addressed, or a broadcast/no response type where all slaves are addressed.

-->

## Modbus Implementations

* Modbus Plus
* Asynchronous serial communication
* Modbus TCP

<!--

The three major implementations of Modbus include:
* Modbus Plus - a high speed token passing network;
* Asynchronous serial communication; and
* Modbus TCP – TCP/IP over Ethernet encapsulation.

The Modbus protocol specifies the Protocol Data Unit (PDU), which is comprised by the function code and the data field, and is independent of the underlying communication layers.

-->


## Modbus Function Codes

| FUNCTION CODE | DESCRIPTION                   |
|---------------|-------------------------------|
| 0x01          | Read Coils                    |
| 0x02          | Read Discrete Inputs          |
| 0x03          | Read Holding Registers        |
| 0x04          | Read Input Registers          |
| 0x05          | Write Single Coil             |
| 0x06          | Write Single Register         |
| 0x07          | Read Exception Status         |
| 0x08          | Diagnostics                   |
| 0x0F          | Write Multiple Coils          |
| 0x10          | Write Multiple Registers      |
| 0x11          | Report Server ID              |
| 0x14          | Read File Record              |
| 0x15          | Write File Record             |
| 0x16          | Mask Write Register           |
| 0x17          | Read/Write Multiple Registers |

<!--

A summary of the most important function codes is shown above. Additional fields such as the address and error-check fields augment the PDU to complete the Application Data Unit (ADU) [10].  
-->

## IEC 60870.5

International Electromechanical Commission (IEC) 60870.5

* Open standard for the transmission of SCADA telemetry control and data.
* IEC 60870-5-104 is a companion standard which defines the transport of controls and data of a SCADA system over TCP/IP networks.

[IEC Breakdown](https://infosys.beckhoff.com/english.php?content=../content/1033/tcplclibiec870_5_104/html/tcplclibiec870_5_104_telegrammstructure.htm&id)


<!--

International Electromechanical Commission (IEC) 60870.5 . The IEC 60870.5 is an open standard for the transmission of SCADA telemetry control and data [7]. Of particular interest in this module is IEC 60870-5-104, a companion standard which defines the transport of controls and data of a SCADA system over TCP/IP networks.

-->

## IEC 60870.5 Videos

* [Video 1](https://www.youtube.com/watch?v=KFIEPXH0XjU)
* [Video 2](https://www.youtube.com/watch?v=PAhiqTv3FPE)
* [Video 3](https://www.youtube.com/watch?v=w1DiVR7SJA4)
* [Video 4](https://www.youtube.com/watch?v=jObhNAQB7k8)
* [Video 5](https://www.youtube.com/watch?v=vyJ8JrNBnwQ)


## IEC Application Protocol Data Unit

Application Protocol Data Unit (APDU)

| Start (0x68) | Length | Control 1 | Control 2 | Control 3 | Control 4 | ASDU |
|--------------|--------|-----------|-----------|-----------|-----------|------|

<!--

A portion of the generic protocol frame structure of the IEC 60870-5-104 companion standard, termed as the Application Protocol Data Unit (APDU), is shown in Figure 3. The Application Protocol Control Information (APCI) is comprised of the first 6 octets and the remainder of the APDU contains the Application Service Data Unit (ASDU). The APCI control field can be either one of the following types: Information, Supervisory, or Unnumbered. These are very similar to the control fields used in High-level Data Link Control (HDLC), a synchronous data link layer protocol developed by the International Organization for Standardization (ISO) [11]. The Control Field structure for the Information type is shown in Figure 4. The two least significant bits indicate the type of APCI control field, i.e. 10 for supervisory, 11 for unnumbered, and 0- for information.

-->


<!--

## IEC Control Field Structure




The ASDU structure includes the data unit identifier and the data payload of one or more information objects. The data unit identifier defines the specific type of data, the address determines the identity of data, and the Cause of Transmission (COT). The COT is used to interpret the information received at the destination. The 8-bit wide code types identify some of the 58 groups that are currently defined. Furthermore, information code references, defined in IEC 60870-5-5, are provided in the ASDU. For instance, code type number 9 has reference code M_ME_NA_1 indicating “Measured value, Normalized value.”  Detailed descriptions of all type group and reference codes are found in [7].

-->

## IEC Code Types

![Table of Code Types](iec_type.png)

<!--

Just like Modbus/TCP is tied to specific port (504), IEC 60870-5-104 is assigned TCP port number 2404. Thus, deciphering and identifying ICS packets, at least for these two protocols, would be much easier by focusing on the port numbers that are being used for communications.

-->

## IEC Code Decoder

![IEC Codes](iec_type_id.png)

## Common Industrial Protocol

* A unified communication architecture used throughout the manufacturing enterprise.
* Two well known CIP protocols: DeviceNet and ControlNet.
Newest member: Ethernet/Industrial Protocol (Ethernet/IP).

<!--

CIP. Common Industrial Protocol (CIP) is a unified communication architecture used throughout the manufacturing enterprise. Two well-known network protocols, developed by Rockwell Automation®, that are based on CIP are the DeviceNet™ and ControlNet™. These two network protocols are now owned and maintained by the Open DeviceNet Vendors Association (ODVA) and the ControlNet International. These two organizations have worked together in developing the newest member of the CIP famiy: Ethernet/Industrial Protocol (Ethernet/IP) [24].

-->

## Ethernet/IP

NOTE: IP is for "Industrial Protocol" not "Internet Protocol"

* Provides the network tools to deploy standard Ethernet technology to enable industrial automation .
* Runs on TCP/IP on port 0xAF12 (44818) .
* Runs on UDP/IP on port 0x08AE (2222) .

<!--

EtherNet/IP. EtherNet/Industrial Protocol (EtherNet/IP), a member of the Common Industrial Protocol (CIP), provides the network tools to deploy on standard Ethernet technology to enable industrial automation applications and enterprise connectivity for data and control. This protocol runs over TCP/IP or UDP/IP. TCP/IP uses the reserved port 0xAF12 (44818) for transmitting explicit messages while UDP/IP uses the reserved port 0x08AE (2222) for transmitting I/O messages.

-->

## Ethernet/IP Frame

![Ethernet/IP Frame](ethernet_ip.png)

<!--

A typical Ethernet frame with the encapsulated EtherNet/IP data and the encapsulated packet format are shown in Figures 5 and 6, respectively [12].

The two-octet command (Cmd) field represents various types of commands such as broadcast, session opening and closing, and receiving and sending data for connected and unconnected messaging. The two-octet length information represents the length in bytes of the data portion of the encapsulation message. The total length of the message is the sum of the number in this field plus the 24- bytes of the encapsulation header. The four-octet session handle represents the session identification and is application dependent. The status code, a four-octet value, indicates whether the receiver was able to execute the requested encapsulation command. It is initialized to 0, indicating a successful execution. The sender of a CIP command may place any value in the eight-octet sender context field of the header and the receiver will return the same value without modification in its reply. The last four octets are set by the sender to zero and verified by the receiver. If this field is non-zero, the receiver will discard the encapsulated packet. The encapsulation data, which can take a maximum size of 65511 bytes, follows the header.
Having a common application layer, DeviceNet, ControlNet and EthernetIP enable maximum interoperability among devices from multiple vendors by sharing an object library and device profiles. This result in faster startups, superior diagnostics, and plug-and-play capability. Further, Ethernet/IP provides both explicit (information) and implicit (control) messaging services that are essential in control and device-level networks [24].

-->

## EtherCAT

Ethernet for Control Automation Technology

* A real-time Ethernet technology from Beckhoff®.
* Proprietary fieldbus protocol system
* Delivers as much as 1,000 distributed input/output (I/O) operations in 30 microseconds.
* Fundamental principle is referred to as “pass-through” reading.

<!--

Ethernet for Control Automation Technology (EtherCAT). EtherCAT is a real-time Ethernet technology from Beckhoff®. It is a proprietary fieldbus protocol system that can deliver as much as 1,000 distributed input/output (I/O) operations in 30 microseconds on an almost unlimited network size [23]. EtherCAT was standardized in 2005 as IEC/PAS 62407 and is now integrated in a number of other standards: IEC 61158 and IEC 61784-2. The fundamental principle of EtherCAT is referred to as “pass-through” reading [25]. In this scheme, messages are delivered according to some sorted preference and replies are collected in the reverse or loop-back fashion.

-->

## EtherCAT Frame

![EtherCAT Frame](ethercat.png)


<!--

The EtherCAT frame fits nicely into an Ethernet frame by simply replacing the entire IP packet [25] as shown in Figure 7. The EtherCAT frame starts with the standard header comprising of a 2-byte information on the length of the header, a reserve bit, and another 2-byte information on the message type. After the header comes the Process Data Objects (PDOs). The PDOs, which are individually addressed for each node in the network, correspond to the number of nodes and messages within the frame. Each PDO contains data for a specific node. The last item in the frame is the working counter (WC). This works the same way as a frame check sequence (FCS) [25].

-->

## EtherCAT Advantages

* Speed configuration
* Flexible topology
* Precise synchronization

<!--

The way EtherCAT processes and delivers the messages has significant advantage over Ethernet. However, certain devices may encounter some difficulty in handling the speed of message delivery. In this case, EtherCAT may be configured to slow down at a rate with which the devices can operate properly. Additional advantages of EtherCAT are flexible topology and precise synchronization which is critical in process control.

-->

## Profibus

Process Field Bus (Profibus)

* Open fieldbus serial network standard
* Used for real-time control applications
* Operates on the application, data link, and physical layers of the OSI model
* Three forms:
  * Profibus Process Automation (PA),
  * Decentralized Peripherals (DP), and
  * Profibus Fieldbus Message Specification (FMS)

<!--

Profibus. Process Fieldbus (Profibus) is an open fieldbus serial network standard, and is mainly used for real-time control applications. The protocol operates on the application, data link, and physical layers of the OSI model. Profibus comes in three forms: Profibus Process Automation (PA), Decentralized Peripherals (DP), and Profibus Fieldbus Message Specification (FMS) [28].

-->
## Profibus Telegram Structure

![Profibus Telegram](profibus.png)

<!--

The Profibus DP telegram header (11 bytes) and data field (variable length—maximum of 244 bytes) are depicted in Figure 8. The header consists of the start delimiter (SD), the net data length (LE), the length repeated (LEr), destination address (DA), source address (SA), function code (FC), the destination service access point (DSAP), the source service access point (SSAP), the frame checking sequence (FCS), and the end delimiter (ED) [29].

-->

## ControlNet

* Token-passing bus control network protocol
* Nodes in the token bus network are configured into a ring topology
* Each node knows the address of the preceding and succeeding nodes.
* Became part of the Common Industrial Protocol (CIP) family of protocols in 1997

<!--

ControlNet. ControlNet is a token-passing bus control network protocol that is based on the IEEE 802.4 standard. The nodes in the token bus network are configured into a ring topology, and in particular, in ControlNet, each node knows the address of the preceding and succeeding nodes [30]. The ControlNet protocol became a part of the Common Industrial Protocol (CIP) family of protocols in 1997.

-->


## ControlNET MAC Frame

![ControlNet MAC Frame Format](control_net.png)

<!--_ne

The Medium Access Control (MAC) frame format that is transmitted on ControlNet is shown in Figure 9. The transmitted data, which could be as many as 510 bytes, is carried by a series of link packets (LPackets). A link packet can either be a Fixed Tag or a Generic Tag. The Fixed Tag LPackets are used for Unconnected Messaging and network administration while the Generic Tag LPackets are used for Connected Messaging. The link data field occupies 506 bytes in the fixed tag and 505 bytes in the generic tag [12].

-->

## Active Learning Activity:

Read and write a report on Section 3.8 (PowerLink Ethernet) of the following ICS Proctocol and Security paper (located in the resources folder):

M. H. Collantes and A. L. Padilla, “Protocols and Network Security in ICS Infrastructures” Website: https://www.incibe.es/extfrontinteco/img/File/intecocert/ManualesGuias/incibe_protocol_net_security_ics.pdf. May, 2015.

## Reading

H. Yang, L. Cheng and M. C. Chuah, "Modeling DNP3 traffic characteristics of field devices in SCADA systems of the smart grid," 2017 Workshop on Modeling and Simulation of Cyber-Physical Energy Systems (MSCPES), Pittsburgh, PA, 2017, pp. 1-6.
A. Blesa, C. Catalán, F. Serna, J. M. Colom, C. Larrea and J. M. Rams, "Function blocks for the design of control applications based on EtherCAT fieldbus," 2015 IEEE International Conference on Industrial Technology (ICIT), Seville, 2015, pp. 1876-1883.

C. Kim and D. Robinson, "Modbus monitoring for networked control systems of cyber-defensive architecture," 2017 Annual IEEE International Systems Conference (SysCon), Montreal, QC, 2017, pp. 1-6.
doi: 10.1109/SYSCON.2017.7934750.
