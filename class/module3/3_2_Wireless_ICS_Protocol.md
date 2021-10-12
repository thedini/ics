---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "6OCT2021"
subject: "ICS Networks and Protocol -- Wireless Network Protocol"
subtitle: "Class 3-2"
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

# ICS Networks and Protocol -- Wireless Network Protocol

## Learning Outcomes

Upon completion of this lesson, the student should be able to:

* Describe the various wireless ICS protocols.
* Describe the important factors in choosing a wireless ICS architecture.
* Describe some of the features that distinguishes one protocol from the others.

## Warmup

Consider the following questions:

* What specific protocol information would uncover a Modbus packet? a DNP3 packet? an Ethernet/IP packet?
* What wireless protocol has gained dominance in ICS? Why?
* How do the ISA100.11a reference model map to the OSI model?
* How do the WIA-PA reference model map to the OSI model?

## Factors in Wireless Architecture Selection

* Scalability
* Security
* Legacy infrastructure
* System capability and capacity

<!--

The wireless variety of ICS protocols and standards includes WirelessHART™, 802.11 (WiFi), Ethernet Radio, 802.16 (Broadband), ISA 100.11a, and WIA-PA. The WirelessHART™, based on the IEEE 802.15.4 technology and released in 2008, has the largest installed base [15]. Choosing the right wireless architecture for ICS can be daunting task and can be influenced by the following factors:

* Scalability. The ICS wireless architecture may start small. However, a provision for future expansion must be in place.
* Security. It is imperative that security must be one of the primary considerations and not just an after-thought when designing an ICS wireless architecture.
* Legacy infrastructure. It is important to adapt to the existing communication infrastructure to mitigate a costly transition or conversion.
* System capability and capacity. The capability and capacity of control system components to work with the proposed wireless technology must also be considered. For instance, the speed and bandwidth of the wireless protocol may not be appropriate to the operating requirements of the existing control systems.

-->
## WirelessHART™

Wireless Highway Addressable Remote Trandsucer (WirelessHART™)

* Protocol for communication designed for measurements in industrial process and control applications.
* Open standard.
* Hybrid protocol with both digital and analog capability
* Designed using a mesh networking technology

<!--

WirelessHART™ is a protocol for communication designed for measurements in industrial process and control applications. It is an independent vendor and an open standard. Due to these two qualities and features, it is the world’s most widely supported protocol for the process industry. Currently, thousands of HART-based products are available from various vendors. The protocol is referred to as a hybrid protocol in that it combines both digital and analog communication. The HART protocol can communicate one variable through the use of a 4-20mA analog signal while at the same time communicate added information on a superimposed digital signal on the current loop of the standard 4-20mA [16].

-->
## WirelessHART™ Components

* Wireless Field Devices
* Gateway
* Network Manager

<!--

WirelessHART™ is a protocol for communication designed for measurements in industrial process and control applications. It is an independent vendor and an open standard. Due to these two qualities and features, it is the world’s most widely supported protocol for the process industry. Currently, thousands of HART-based products are available from various vendors. The protocol is referred to as a hybrid protocol in that it combines both digital and analog communication. The HART protocol can communicate one variable through the use of a 4-20mA analog signal while at the same time communicate added information on a superimposed digital signal on the current loop of the standard 4-20mA [16].

WirelessHART™ is designed using a mesh networking technology. In a mesh network, a device can serve as a router for messages from other devices. This capability allows the extended range of the network and enable reliability through redundant communication routes in a radio environment that commonly found in process networks. The following comprise a typical WirelessHART™ network [17]:

* Wireless Field Devices. These are the process controllers or field equipment.
* Gateway. This is the communication interface between the field devices and the host applications on the industrial communication network.
* Network Manager. An application that is responsible for network configuration, traffic management, message route management, monitoring the network health.

WirelessHART™ is mostly used for sensors and actuators, rotating equipment controls, safety application monitoring, and flexible manufacturing in which plant reconfiguration is required by certain specific products [18].

-->
## WirelessHART APDU

![WirelessHART APDU](wirelesshart_apdu.png)

<!--

The Application Layer Protocol Data Unit (APDU) of the WirelessHART™ is an aggregated collection of commands that is encapsulated by the Transport Layer PDU (TPDU). Each command starts with a 16-bit command number, followed by the size (length) of the command and the payload. The 16-bit command number indicates that there can be as many as 65535 commands. The APDU structure is depicted in Figure 10.

-->

## WirlessHART NPDU

![WirelessHART NPDU](wirelesshart_npdu.png)

<!--

The Network Layer PDU (NPDU) consists of the following [19]:
* a 1-byte Control field which specifies an addressing scheme employed and indicates if special routes are used;
* a 1-byte Time-to-live (TTL) field which indicates the maximum number of hops that the packet is allowed before it is discarded;
* a 1-byte Absolute Slot Number (ASN) Snippet field that provides performance metrics and diagnostic information. It includes the creation time stamp of the packet;
* a Network ID which specifies a unique network number to which the packet belongs;
* a Graph ID which is used to route the packet across the network;
* a Destination Address and a Source Address for routing purposes;
* an optional field which may contain some additional routing information;
* a Security Sublayer field consisting of a 1-byte Control field, a 1-byte Counter, and a 1-byte Message Integrity Code (MIC). The Control field specifies the type of security employed. The security type and the Counter field is used by the applicable security algorithm. The MIC field is used to check the data integrity; and
* an encrypted Transport Layer PDU which encapsulates the APDU (shown in Figure 10).

The WirelessHART™ NPDU is show above. The minimum length of the NPDU header is 21 bytes.

-->

## Wifi

Also known as IEEE 802.11

* 802.11 (1997)- 2 Mbps
* 802.11b (1999)-11 Mbps (2.4 GHz)
* 802.11a (1999)-54 Mbps (5-GHz)
* 802.11g (2002)-combines a and b
* 802.11n (2009)-300 Mbps (MIMO)
* 802.11ac (2012)-Dual-band- 450-1300 Mbps

<!--

IEEE 802.11 (WiFi). The Institute of Electrical and Electronics Engineers (IEEE) created 802.11, a Wireless Local Area Network (WLAN) standard with 2 Mbps maximum bandwidth, in 1997. In 1999, the need for more bandwidth ushered two expanded WLAN standards: 802.11b and 802.11a. The 802.11b standard, operating on the 2.4-GHz Industrial Scientific and Medical (ISM) band, was able to deliver a maximum bandwidth of 11 Mbps. The 802.11a, operating on the higher frequency 5-GHz ISM band, was able to deliver a maximum bandwidth of 54 Mbps. In 2002, the 802.11g emerged. It combines the technical merits of 802.11a and 802.11b to deliver a better performance. In 2009, IEEE ratified the adoption of a new WLAN standard: 802.11n. This standard utilizes a new technology called Multiple Input Multiple Output (MIMO) which utilizes multiple antennas to enable simultaneous multiple I/O operations. The standard is rated at a maximum throughput of 300 Mbps. The newest standard 802.11ac utilizes the dual-band technology, i.e. simultaneously transmitting on both ISM bands: 2.4 GHz and 5-GHz channels. This standard is designed to deliver maximum bandwidths of up to 450 Mbps on the 2.4-GHz channel and 1300 Mbps on the 5-GHz channel.

-->
## Wifi Frame Structure

![Wifi IEEE 802.11 Frame](https://www.researchgate.net/profile/Karen-Scarfone/publication/238668444/figure/fig14/AS:484492960899076@1492523531369/3-IEEE-80211-Frame-Format.png)

<!--

The IEEE 802.11 Medium Access Control (MAC) frame structure consists of a MAC header, the frame body, and a frame check sequence (FCS). The number of bytes for each field is also depicted. The following discussions provide a detailed description of each of the frame fields.

-->
## Wifi Frame Control

![Wifi Frame Control](https://mrncciew.files.wordpress.com/2014/10/cwap-802-11-control-frames-01.png)

<!--

The Frame Control field,contains control information used for defining the type of 802.11 MAC frame and providing information necessary for the following fields to understand how to process the MAC frame [20]. The number of bits in each field is also depicted.

The following describe the purpose of each of the Frame Control subfield:

* Protocol Version. This represents the version of the 802.11 protocol used.
* Type and Subtype. These fields determine the function of the frame. There are three frame types: control, data, and management.  Each of these types has multiple subtypes which determine the specific function to perform for its associated frame type.
* To DS and From DS. These fields indicate whether the frame is going to or exiting from the distributed system (DS).
* More Fragments. This field indicates whether more fragments of the frame are to follow.
* Retry. Indicates frame retransmission.
* Power Management. This field indicates whether the sending station is in active or power-save mode.
* More Data. This field indicates to a station in power-save mode that the access point (AP) has more frames to send. It is also used for APs to indicate that additional broadcast/multicast frames are to follow.
* WEP. This is the Wired Equivalent Privacy (WEP) flag. It indicates whether or not encryption and authentication are used in the frame. It can be set for all data frames and management frames, which have the subtype set to authentication.
* Order. This field indicates that all received data frames must be processed in order.

The Duration/ID field is used for all control type frames, except with the subtype of Power Save (PS) Poll, to indicate the remaining duration needed to receive the next frame transmission. When the sub-type is PS Poll, the field contains the association identity (AID) of the transmitting station [20].

The Address fields represent MAC addresses of the source, the destination, the AP, and the ad-hoc station.

The Sequence Control field contains a 12-bit Sequence Number subfield and a 4-bit Fragment Number subfield.

The Frame Body field contains the data or information included in either management type or data type frames.

The Frame Check Sequence (FCS) field contains the error-checking information. A cyclic redundancy check (CRC) is used over all the fields of the MAC header and the frame body field to generate the FCS value.

![Frame Types](https://mrncciew.files.wordpress.com/2014/10/cwap-802-11-control-frames-02.png)
-->

## Ethernet Radio

* High speed frequency hopping Ethernet data radio communications on the ISM bands
* Point-to-point or point-to-multipoint setups
* Bandwidth of 512 kbps at a distance of at most 45 miles

<!--

Ethernet Radio. High speed frequency hopping Ethernet data radio communications on the license free 900 MHz and 2.4GHz bands have also been deployed for telemetry and SCADA applications in the water, wastewater, gas, oil, and mining industries. Most of these Ethernet radios provide a point-to-point or point-to-multipoint setups and can transmit at a speed of 512 kbps at a distance of at most 45 miles.
The J-Series TRIO Radio [14], manufactured by Schneider Electric, employs several layers of security. The first layer uses the network name for deriving the hopping sequence. The second layer of protection uses the serial numbers as trusted labels. The third layer is through the use of a 256-bit AES encryption key to encrypt the data that is to be transmitted [13].

-->

## Cellular Broadband

Cellular Broadband (802.16) is being adopted at an unprecedented pace by utility companies to provide the communication functions needed to manage vital control systems

<!--

Cellular Broadband (802.16). Modern cellular networks are currently being adopted at an unprecedented pace by utility companies to provide the communication functions needed to manage vital control systems. Cellular system providers now offer data services over the 3G networks such as Wideband Code Division Multiple Access (W-CDMA) and High Speed Downlink Packet Access (HSDPA). With the introduction of 4G technologies to work with the newer mobile devices, Long-Term Evolution (LTE) technologies is projected to have an impact on the remote management of control systems as well.
Although these publicly accessible cellular modems are provided with built-in security features such as IPSec-compliant Virtual Private Network (VPN) and firewall capabilities, vulnerabilities still exist. A proof-of-concept attack on a SCADA system that is controlled by cellular technology is described by Francia, et al. [13].

-->
## ISA 100.11a

International Society of Automation (ISA) 100.11a

* Similar to the WirelessHART™ and the WIA-PA relying on the underlying physical layer of the IEEE 802.15.4 protocol.
* Provide a data rate of 250 kbps on 15 globally allowed channels on the ISM band.
* Uses graph routing for packet transmission. Graph routing provides for a number of different data paths for different types of network traffic.

<!--

International Society of Automation (ISA) 100.11a. The standard is similar to the WirelessHART™ and the WIA-PA in that they all rely on the underlying physical layer of the IEEE 802.15.4 protocol. They all provide a data rate of 250 kbps on 15 globally allowed channels on the ISM band [15].
The ISA100.11a Data Link Layer provides support for the creation, maintenance and packet forwarding. It uses graph routing for packet transmission. Graph routing provides for a number of different data paths for different types of network traffic within the Data Link subnet. Devices use multiple graph routes to transmit different types of data which may vary from small chunks of data for equipment monitoring to large data blocks for process control. Depending on the type of data and process requirement, the System Manager creates and assigns the appropriate graph route.  

-->
## ISA 100.11.a

* flexibility
* support for multiple protocols
* use of open standards
* support for multiple applications
* reliability (error detection, channel hopping)
* determinism (TDMA, QOS support), and
* security

<!--

International Society of Automation (ISA) 100.11a. The standard is similar to the WirelessHART™ and the WIA-PA in that they all rely on the underlying physical layer of the IEEE 802.15.4 protocol. They all provide a data rate of 250 kbps on 15 globally allowed channels on the ISM band [15].
The ISA100.11a Data Link Layer provides support for the creation, maintenance and packet forwarding. It uses graph routing for packet transmission. Graph routing provides for a number of different data paths for different types of network traffic within the Data Link subnet. Devices use multiple graph routes to transmit different types of data which may vary from small chunks of data for equipment monitoring to large data blocks for process control. Depending on the type of data and process requirement, the System Manager creates and assigns the appropriate graph route.  

-->
## ISA 100.11a Reference Model

| OSI Layer    | ISA100.11a                                                                                                                                                                                                              |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Application  | Object-oriented approach to encapsulate data and methods. Ensures open and interoperable environment. Provides a common integration point to multiple host control systems and secured session between network devices. |
| Presentation | Object-oriented approach to encapsulate data and methods. Ensures open and interoperable environment. Provides a common integration point to multiple host control systems and secured session between network devices. |
| Session      | Object-oriented approach to encapsulate data and methods. Ensures open and interoperable environment. Provides a common integration point to multiple host control systems and secured session between network devices. |
| Transport    | Connectionless service User Datagram Protocol (UDP)-based with optional security                                                                                                                                        |
| Network      | Provides network addressing and translation, routing, fragmentation and reassembly                                                                                                                                      |
| Data Link    | Provides secure, robust, and reliable links and time synchronization                                                                                                                                                    |
| Physical     | Utilizes 2.4 GHz ISM band with IEEE 802.15.4 radio                                                                                                                                                                      |

## WIA-PA

Wireless Network for Industrial Automation-Process Automation

* Uses proprietary addressing scheme
* Proposed by the Chinese Industrial Wireless Alliance (CIWA) in 2007
* Approved and renamed by the IEC in 2011
* Became IEC-62601

<!--

Wireless Networks for Industrial Automation-Process Automation (WIA-PA). While the ISA100.11a standard utilizes the Internet Protocol version 6 (IPv6) addressing scheme, the WirelessHART™ and the WIA-PA standards use proprietary addressing schemes [15]. The WIA-PA standard was proposed by the Chinese Industrial Wireless Alliance (CIWA) in 2007 and was approved as a publicly available specification by the International Electrotechnical Commission (IEC) and renamed as IEC-62601 in 2011 [22]. The standard defines five types of devices:
    • Host-acts as the main interface to process operators.
    • Gateway-provides the connectivity between the control network and the wireless network.
    • Router-responsible for the efficient and effective routing of network packets.
    • Field device-acts main process enabler.
    • Handheld device-the portable wireless instrument.
The WIA-PA standard allows either a mesh or star network topology. Before joining the network, a device has a 64-bit physical address. After joining the network, it assumes a 2-byte address representing a two-part addressing scheme: an 8-bit cluster address and an 8-bit intra-cluster address. A typical network layer packet frame is depicted in Figure 15.


-->
## WIA-PA Devices

* Host
* Gateway
* Router
* Field device
* Handheld device

## WIA-PA Frame

 ![WIA-PA Network Layer Packet Frame](wia-pa.png)

## WIA-PA Referene Model

| OSI Layer    | WIA-PA                                                                                                                                                          |   |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| Application  | Object-oriented approach; Tunneling Support for legacy applications; Virtual Communication Relationship (VCR): publisher/subscriber, source/sink, client/server |   |
| Presentation | Object-oriented approach; Tunneling Support for legacy applications; Virtual Communication Relationship (VCR): publisher/subscriber, source/sink, client/server |   |
| Session      | Object-oriented approach; Tunneling Support for legacy applications; Virtual Communication Relationship (VCR): publisher/subscriber, source/sink, client/server |   |
| Transport    | Object-oriented approach; Tunneling Support for legacy applications; Virtual Communication Relationship (VCR): publisher/subscriber, source/sink, client/server |   |
| Network      | Star or mesh topology; static redundant routing; packet and data aggregation; fragmentation and reassembly.                                                     |   |
| Data Link    | Hybrid CSMA and TDMA; Frequency Hopping; IEEE 802.15.4 MAC extension; Message Integrity Code (MIC)                                                              |   |
| Physical     | IEEE 802.15.4 radio                                                                                                                                             |   


## Active Learning Activity

Read and write a reaction to the following whitepaper on the comparison of WirelessHART and ISA100.11a:

M. Nixon, “A Comparison of WirelessHART and ISA100.11a,” Emerson Process Management. Website: http://www2.emersonprocess.com/siteadmincenter/PM%20Central%20Web%20Documents/wirelesshart-vs-isa-WP.pdf.  September 23, 2012.


## Reading

A. Tanyakom, S. Pongswatd, A. Julsereewong and A. Rerkratn, "Integration of WirelessHART and ISA100.11a field devices into condition monitoring system for starting IIoT implementation," 2017 56th Annual Conference of the Society of Instrument and Control Engineers of Japan (SICE), Kanazawa, 2017, pp. 1395-1400.
M. Karrenbauer, A. Weinand and H. Schotten, "On Hybrid MAC Approaches within MC-CDMA Systems for the use in Wireless Industrial Communications," European Wireless 2017; 23th European Wireless Conference, Dresden, Germany, 2017, pp. 1-6.
Y. t. Ye and H. d. Lei, "Wireless industrial communication system based on Profibus-DP and ZigBee," 2016 11th International Conference on Computer Science & Education (ICCSE), Nagoya, 2016, pp. 666-669.
