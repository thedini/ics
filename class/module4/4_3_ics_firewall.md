---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "20OCT2021"
subject: "ICS Network Security -- ICS Firewalls"
subtitle: "Class 4-3"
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


# ICS Network Security -- ICS Firewalls

## Learning Outcomes

Upon completion of this lesson, students will be able to:

* Understand the function of a network firewall
* Describe the categorizations of firewalls
* Configure an ICS firewall

## Network Firewall

 A firewall is a device that determines whether to allow or discard a packet that goes through it depending on certain preset policies.   

## Categorization of Firewalls

* Packet Filtering
* Stateful
* Application Layer Proxy
* Unified Threat Management Devices (UTM)
* Next-Generation Firewallwas (NGFW)

<!--

The concept of a firewall originated from the wall that separates sections of a building having the purpose of preventing fire from spreading from one section to another. In network security, a firewall is a device that determines whether to allow or discard a packet that goes through it depending on certain preset policies.   

Whitman and Mattord [4] provide a categorization of firewalls as follows:

* Packet Filtering Firewalls. These are network devices that examine each incoming and outgoing packet for information that are allowed or disallowed by the preset rules. These pieces of information may include IP addresses, port numbers, packet types, service types, flag settings, or protocol types.
* Application Layer Proxy Firewalls. As the name implies, this firewall works on the application layer of the network hierarchy. It provides both proxy and firewall services. While a firewall service provides for packet filtering, a proxy service provides for an interfacing between the requestor of information and the server. The drawback of using an application layer proxy firewall is that they are designed for a specific application layer protocol and is very difficult to reconfigure for other protocols [4].
* Stateful Packet Inspection Firewalls. Using a state table, this firewall keeps track of the established network connection between the two endpoint systems. The state table contains the information about the state and context of each network traffic. It is stricter than a simple packet filtering firewall in that it restricts access to packets that are essentially responses to internal requests. However, this extra work of verifying packets against the state table can be overwhelming in face of excessive incoming external packets.
* Unified Threat Management (UTM) Devices. This device is a conglomeration of various network devices. It functions as a stateful packet inspection firewall, an intrusion detection and prevention system, a spam filter, and malware filtering system. A more advanced version of this devices could also be configured to work as a Deep Packet Inspection (DPI) system.
* Next-Generation Firewalls (NGFW). This type of firewall works essentially like the UTM devices with the ability to do decryption of encrypted packets. There is very little difference between the two but they maintain the same disadvantage of having all security functionalities concentrated in one device—a single point of failure.

-->

## Firewall Iptables

* Iptables-- a command-line utility that is used for configuring a software-base firewall in Linux that uses policy chains to allow or block traffic.
* Iptables inspect the headers of network and transport layers and is made part of the popular Linux distributions since the 2.6 kernel.
* Iptables are made up of a collection of tables. The default table is the Filter table.
* A table is a collection of chains.
* A chain is a collection of rules.

<!--

Iptables is a command-line utility that is used for configuring a software-base firewall in Linux that uses policy chains to allow or block traffic. When a connection attempt is made on a system, iptables looks in its list for a rule to match it to. A “no match” result forces the firewall to the default action. Iptables can easily inspect the headers of network and transport layers and is made part of the popular Linux distributions since the 2.6 kernel. Iptables are made up of a collection of tables. The default table is the Filter table; the other important tables are the NAT and the Mangle tables. Within each table is a collection of chains and within each chain is a collection of rules. Each rule defines a criterion/criteria and a target. A matched criterion/criteria moves the process to the rules specified in the target or executes the target value. If the matching is unsuccessful, the process moves to the next rule in the chain. Figure 8 illustrates the iptables structure.

-->

## Firewall Iptables Structure

* Each rule defines a criterion/criteria and a target. A matched criterion/criteria moves the process to the rules specified in the target or executes the target value.
* The Figure below illustrates the iptables structure.

![IP Tables](https://static.thegeekstuff.com/wp-content/uploads/2011/01/iptables-table-chain-rule-structure.png)

## The complete IP Tables

![IP Tables Flow](https://miro.medium.com/max/1400/1*OIoNQkH4RTSm-eY2lUMBcQ.jpeg)

## Iptables Chain

The default (Filter) table uses the following three chains:

* Input. This chain is used to control incoming connection packets.
* Forward. This chain is used to control for incoming connection packets that are not to be delivered locally.
* Output. This chain is used for outgoing connection packets.


## Rules Target Values

* ACCEPT – Firewall will accept the packet.
* DROP – Firewall will drop the packet.
* QUEUE – Firewall will pass the packet to the user space.
* RETURN – Firewall will stop executing the next set of rules in the current chain for this packet and will return control to the calling chain.

## Iptables Advanced Features

* The u32 match features allows the extraction of 32 bits of packet data from a specified location and the comparison of that extracted 32-bit information with a specified value.
* Nivethan & Papa, illustrates the process utilizing u32 to extract specific information in an ICS payload:
  * Extract the header length field from the IP header and multiply it by 4 to get the header length in bytes. Use this value to jump to the beginning of the TCP header.
  * Extract the header length field from the TCP header and multiply it by 4 to get the header length in bytes. Use this value to jump to the beginning of the ICS payload.
  * Specify an offset with respect to the beginning of the ICS payload and compare it with a specified value.

<!--

Notable advanced features of iptables are string matching support and the u32 match [15]. The u32 match allows the extraction of 32 bits of packet data from a specified location and the comparison of that extracted 32-bit information with a specified value. Using the header length information of the variable IP and TCP headers respectively, the u32 utility facilitates the movement to the beginning of the ICS payload. The following algorithm, due to Nivethan & Papa [16], illustrates this process:

1. Extract the header length field from the IP header and multiply it by 4 to get the header length in bytes. Use this value to jump to the beginning of the TCP header.
2. Extract the header length field from the TCP header and multiply it by 4 to get the header length in bytes. Use this value to jump to the beginning of the ICS payload.
3. Specify an offset with respect to the beginning of the ICS payload and compare it with a specified value.

The following iptables rule applies the above algorithm to filter and drop a Modbus packet that attempts to read the identification of a Modbus device (function code 43). The interested reader is referred to an earlier lesson on ICS protocols (a lesson in this series of ICS security modules) for a list of Modbus function codes. This example iptables rule is adopted from Nivethan & Papa [16].

-->

## An Iptables Rule

The following rule illustrates that dropping of a packet that contains a payload to read the identification of a Modbus device (function code 43).

```
iptables –A INPUT –p tcp –-dport 502 \! –f –m u32 –-u32 “0>>22&0x3C @ 12>>26&0x3C @ 7>>24&0xFF=0x2B” –j DROP
```

## Modbus/TCP APDU

![Modbus APDU](modbus_pdu.png)

<!--

* TDI - 2 Bytes
* PID - 2 Bytes
* Len - 2 Bytes
* UID - 1 Byte
* Function Code - 1 Bytes
* Data - Variable Size

-->

## Parsing an Iptables Rule

| String             | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                                        |   |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| -A INPUT           | append rule at the end of the INPUT chain                                                                                                                                                                                                                                                                                                                                                                                                      |   |
| -p tcp –-dport 502 | match with TCP protocol on port 502 (Modbus port)                                                                                                                                                                                                                                                                                                                                                                                              |   |
| \! –f              | match with non-fragmented packet                                                                                                                                                                                                                                                                                                                                                                                                               |   |
| -m u32             | use module u32                                                                                                                                                                                                                                                                                                                                                                                                                                 |   |
| --u32              | the following u32 expression                                                                                                                                                                                                                                                                                                                                                                                                                   |   |
| 0>>22&0x3C @       | The header length field for IP is bits 4-7 of the first byte of the header. Applying u32 will yield the first 32 bits and right shifting by 22 bits will yield the length multiplied by 4. The value is extracted my masking the result with 0x3C. Finally, the @ symbol indicates a jump ahead by the number of bytes as indicated in the preceding expression. At this point, the current packet position is at the start of the TCP header. |   |
| 12>>26&0x3C @      | With u32, the next 32 bits is extracted starting from the 12 byte position of the TCP header. This is multiplied by 4 by right shifting 26 bits and applying the mask 0x3C. the @ symbol indicates a jump ahead by the number of bytes as indicated in the preceding expression. At this point, the current packet position is at the start of the Modbus Application Protocol (MBAP) header (see Figure 9).                                   |   |
| 7>>24&0xFF=0x2B    | The Modbus function code (1 byte) follows the 7-byte MBAP header. Thus, starting at the 7th byte position extract 32 bits, right shift those bits by 24 bit positions , and masking those 8 bits with 0xFF will yield the function code. This value will be compared with 0x2B (43 decimal), which is the function code for Modbus device identification.                                                                                      |   |
| -j DROP            | Jump to target: DROP (drops the packet).                                                                                                                                                                                                                                                                                                                                                                                                       |   |



## Active Learning

Read and write a respond to on Section 3 (Understanding Common ICS Vulnerabilities) of the following DHS report:
	Department of Homeland Security (DHS). “Common Cybersecurity Vulnerabilities in Industrial Control Systems ,” Website:
  [https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/DHS_Common_Cybersecurity_Vulnerabilities_ICS_2010.pdf](https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/DHS_Common_Cybersecurity_Vulnerabilities_ICS_2010.pdf)

  <!--

## Additional Reading

  J. Nivethan and M. Papa, "A Linux-based firewall for the DNP3 protocol," 2016 IEEE Symposium on Technologies for Homeland Security (HST), Waltham, MA, 2016, pp. 1-5.
M. Cheminod, L. Durante, A. Valenzano and C. Zunino, "Performance impact of commercial industrial firewalls on networked control systems," 2016 IEEE 21st International Conference on Emerging Technologies and Factory Automation (ETFA), Berlin, 2016, pp. 1-8.
O. Rysavy, J. Rab and M. Sveda, "Improving security in SCADA systems through firewall policy analysis," 2013 Federated Conference on Computer Science and Information Systems, Krakow, 2013, pp. 1435-1440.

-->
