---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "12OCT2021"
subject: "ICS Networks and Protocol -- Deep Packet Inspection"
subtitle: "Class 3-3"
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

# ICS Networks and Protocol -- Deep Packet Inspection

## Learning Outcomes

Upon completion of this lesson, the student should be able to:
* Describe the relevance of deep packet inspection to security.
* Describe the frame structures of various ICS network protocols.
* Analyze packet captures on various ICS network protocols.

## Tools

* Windows TCP Dump (WinDump)
* TCP Dump (Linux)
* Wireshark

## Modbus Frame

* Address field identifies the controller/device to which the request/response is being directed.
* Function Code can be any code from one of these three categories: Public, User-defined, and Reserve function codes.
* Data field contains the information that is being requested.
Error-Check field contains the error-detection/correction information.


<!--

Packet filters found in network devices are the first line of defense against malicious packets. Deep packet inspection is a small part of the filtering techniques that are adopted by security providers in their commercial products. A non-exhaustive list of techniques is presented by Franz and Pothamsetty [2] and they include the following:

* Layer 2 filtering using intelligent switches/bridges;
* Access Control Lists on Layer 3 and 4 using routers;
* Stateful Firewall filtering;
* Application Proxy filtering; and
* Deploying DPI and Intrusion Prevention Systems.

Obviously, there is a great need for developing filters that are creatively constructed using DPI and intelligent mechanisms. These filters can then be applied on fields and values in control systems. These fields might include register read and write commands, controlled objects, and service requests [3].

Deep Packet Inspection is the process of allowing packet inspecting devices, such as firewalls and Intrusion Prevention Systems (IPS), to perform an in-depth analysis of packet contents. This in-depth analysis is much broader than common technologies in that it combines protocol anomaly detection and signature scanning to realize its potential (Ramos, 2009). For more comprehensive literature reviews on various tools and techniques for the development of DPI systems, the astute reader is referred to the work of Antonello, et al. [4].

ICS packet capture and analysis can be accomplished using freely available tools such as WinDump [31] and Wireshark [5]. These network packet analyzer tools provide a mechanism to drill down into each packet. These are very convenient tools to use especially with ICS packets since the control information is, most likely, encapsulated by the traditional protocol frames such as TCP and UDP. Furthermore, the Wireshark website provides packet capture samples [6] on a number of popular ICS protocol packets.
To be able to perform an effective ICS network traffic analysis, a solid understanding of the various ICS frame structures is required. The following sections provide high level discussions on the analysis of sample captured ICS packets.

-->
## Modbus Frame

![Modbus Frame](modbus_frame.png)

<!--

The single octet Address field identifies the controller/device to which the request/response is being directed. The single octet Function Code can be any code from one of these three categories: Public, User-defined, and Reserve function codes. The Data field contains the information that is being requested, the exception code, or the information, such as the addresses and number of registers, which are being passed to the server. The Error-Check field contains the Longitudinal Redundancy Check (LRC) information for the ASCII mode and for the RTU mode, the Cyclic Redundancy Check (CRC) information.

-->
## Modbus TCP ADU

* The Modbus PDU is encapsulated with the Modbus TCP ADU Function.
* Utilizes port 502.
* MBAP Header is made up the following: a two-octet Transaction Identifier (TID), a two-octet Protocol Identifier (PID), a two-octet total length (Len) in bytes of the remaining fields, and an octet indicating the Unit Identifier (UID) which identifies the remote slave connected by a serial line .

<!--

The Modbus organization, Modbus.org, extended the Modbus protocol to work over the Transmission Control Protocol (TCP) by encapsulating the Modbus PDU with the Modbus TCP ADU (Thomas, 2008). This protocol is registered to utilize port 502 and is realized by augmenting the standard Modbus PDU with a Modbus Application Protocol (MBAP) header as shown in Figure 18.


The MBAP Header is made up of the following: a two-octet Transaction Identifier (TID), a two-octet Protocol Identifier (PID), a two-octet total length (Len) in bytes of the remaining fields, and an octet indicating the Unit Identifier (UID) which identifies the remote slave connected by a serial line [10].

The ICS protocol packet suite included with this lesson contains multiple Modbus packet captures utilizing several of the functions codes shown in Table 1.
-->

## Modbus TCP ADU Frame

![Modbus TCP ADU Frame](modbus_pdu.png)

## IEC 60870.5

An open standard that is used for transmission of SCADA telemetry data and control.

![IEC 60870.5 Example](iec_capture.png)

<!--

IEC 60870.5. As previously discussed, the IEC 60870.5 standard is an open standard that is used for transmission of SCADA telemetry data and control. Figure 19 depicts the ACPI and ASDU components of the packet structure. Figure 20 provides the details of transmission such as control type, code, transmit and receive sequence numbers, and reference descriptions. A careful scrutiny of the information provided would reveal the following information: ASDU type code 50 with reference C_SE_NC_1 (“Set point command, short floating point number”), the APCI is Information type with Transmission sequence number 74 and Receive sequence number 16, the cause of transmission (COT) is 3 (Spontaneous), the Information Object Address (IOA) of 12, and a floating point value of 9.87.

-->

## IEC 60870.5 Packet Detail

![IEC 6070.5 Packet Detail](iec_packet_detail.png)

## Ethernet/IP

![Ethernet/IP Example](ethernet_ip_)

<!--

Ethernet/IP. A deep packet inspection of an Ethernet/IP packet can be skillfully done by referring to the detailed descriptions of each of the encapsulation header and data fields in the previous section. As shown in Figure 21, the source port number set to the value 44818 indicates Ethernet/IP running over the Transmission Control Protocol (TCP). Further, the sender context and options fields being set to zero indicates a normal transmission.

-->

## Ethercat

![Ethercat Example](ethercat_ip_packet_detail.png))

<!--

EtherCAT. As previously discussed, Ethernet for Control Automation Technology (EtherCAT) is a control system protocol that is mainly used to satisfy very high performance requirements in the manufacturing environment. The EtherCAT Process Data Object (PDO), also known as telegram, consist of one or more datagrams, each serving a particular memory area of the logical process images of up to 4 GB in size. The EtherCAT telegram header consists of a length field, a reserve field, and a type field which indicates the nature of the data carried by the EtherCAT telegram [26]. ICS communication messages are transported and encapsulated on EtherCAT as a UDP payload using port 0x88A4 (34990). EtherCAT is highly susceptible to Denial of Service (DoS) and spoofing attacks due to lack of authentication [27].

A snapshot of the details of a captured EtherCAT packet is shown on Figure 22. Points of interest on this EtherCAT packet snapshot are the following: the Ethernet frame type: EtherCAT (0x88a4), the Broadcast Write command (BWR) with data value 1100 as the first datagram command, the Broadcast Read (BRD) starting at slave address 0x0130, and the Auto Increment Physical Read (APRD) datagram command.

-->

## Active Learning

Read and write a respond to Section 3.10 (EtherCAT) of the following ICS Proctocol and Security paper (located in the resources folder) in Teams:

M. H. Collantes and A. L. Padilla, “Protocols and Network Security in ICS Infrastructures” Website: https://www.incibe.es/extfrontinteco/img/File/intecocert/ManualesGuias/incibe_protocol_net_security_ics.pdf. May, 2015.


## Reading

C. Singh, A. Nivangune and M. Patwardhan, "Function code based vulnerability analysis of DNP3," 2016 IEEE International Conference on Advanced Networks and Telecommunications Systems (ANTS), Bangalore, 2016, pp. 1-6.
W. Yusheng et al., "Intrusion Detection of Industrial Control System Based on Modbus TCP Protocol," 2017 IEEE 13th International Symposium on Autonomous Decentralized System (ISADS), Bangkok, 2017, pp. 156-162.
M. Wakchaure, S. Sarwade and I. Siddavatam, "Reconnaissance of Industrial Control System by deep packet inspection," 2016 IEEE International Conference on Engineering and Technology (ICETECH), Coimbatore, 2016, pp. 1093-1096.
S. Zamfir, T. Balan, F. Sandu and C. Costache, "Solutions for deep packet inspection in industrial communications," 2016 International Conference on Communications (COMM), Bucharest, 2016, pp. 153-158.


<!--

## References

[1]  Francia, G. A., & Francia, X. P. (2013). Dissecting Industrial Control Systems Protocol for Deep Packet Inspection. 17th Annual Colloquium for Information Systems Security Education (CISSE), (pp. 31-36). Mobile, AL.

[2]  Franz, M., & Pothamsetty, V. (2004). ModbusFW Deep Packet Inspection for Industrial Ethernet. Website: http://blogfranz.googlecode.com/files/franz-niscc-modbusfw-may04.pdf.

[3] Byres, E. (2016). Understanding Deep Packet Inspection for SCADA Security. Website:http://info.belden.com/dpi-tk-lp.

[4] Antonello, R., Fernandes, S., Kamienski, C., Sadok, D., Kelner, J., Godor, I., Westholm, T. (2012). Deep Packet Inspection Tools and Techniques in Commodity Platforms: Challenges and Trends. Journal of Network and Computer Applications (35), 1863-1878.

[5] Wireshark 2.0.5. (2016, August). Website:https://www.wireshark.org/

[6] Wireshark Sample Captures. (2016, August). Website: https://wiki.wireshark.org/SampleCaptures#DNP3

[7]  Clarke, G., Reynders, D., & Wright, E. (2004). Practical Modern  SCADA Protocols: DNP3, IEC 60870.5 and Related Systems. Burlington, MA: IDC Technologies, Elsevier Ltd.

[8] Curtis, K. (2005). A DNP3 Protocol Primer. The DNP Users Group.

[9] Thomas, G. (2008). Introduction to Modbus Serial and Modbus TCP. Website:http://www.ccontrols.com/pdf/Extv9n5.pdf.

[10] Modbus.org. (2012, April 26). Modbus Application Protocol v1.1b3. Website:http://www.modbus.org/docs/Modbus_Application_Protocol_V1_1b3.pdf.

[11] Tanenbaum, A. S., & Wetherall, D. J. (2010). Computer Networks (5th ed.). Pearson.

[12] Schiffer, V. (2016) The Common Industrial Protocol (CIP) and the Family of CIP Networks. Website: https://www.odva.org/Portals/0/Library/Publications_Numbered/PUB00123R1_Common-Industrial_Protocol_and_Family_of_CIP_Networks.pdf. February, 2016.

[13] Francia, G, Thornton, D. & Brookshire, T., “Cyberattacks on SCADA Systems." Proceedings of the 2012 Colloquium for Information Systems Security Education (CISSE), Orlando, FL, June, 2012.

[14]	Schneider Electric, “J Series: Spread Spectrum Ethernet Radio JR900 & JR240.” Website: http://www.trio.com.au/p-j-over.php.

[15]	Åkerberg, J., Merlin, T., & Bollmeyer, S., “Leading the way to wireless automation.” ABB Review, 03/2017. Website: https://library.e.abb.com/public/4b3b957202b0491bae2c60d2a93437b5/16-19%203m7015_EN_72dpi.pdf?x-sign=Cuf9JQhMXnqVBXgsE7srZDAvszs9YO3qfzfruR3EmvE0OtGD4I+0vQ3d5hNJ6xRD.

[16] Raza, S., & Landernäs, K. (2009). “Security considerations for the WirelessHART protocol.” Emerging Technologies & Factory Automation, 2009. ETFA 2009. IEEE Conference on (pp. 1-8). IEEE. September, 2009.


[17]	FieldComm Group, “WirelessHART—How it Works.” Website: https://fieldcommgroup.org/technologies/hart.

[18] Nixon, Mark. (2012). “A Comparison of WirelessHART™ and ISA 100.11a.” Website: http://www2.emersonprocess.com/siteadmincenter/PM%20Central%20Web%20Documents/wirelesshart-vs-isa-WP.pdf. September 23, 2012.

[19] Konovalov, Igor. (2010). “A Framework for WirelessHART™ Simulation.” Website: http://soda.swedish-ict.se/3808/1/T2010_06.pdf. June, 2010.

[20] Microsoft Technet (2003), “How Wireless Works.”  Website: https://technet.microsoft.com/en-us/library/cc757419(v=ws.10).aspx. March, 2003.

[21] International Society of Automation (ISA) (2009). “ISA-100.11a-2009. An ISA Standard. Wireless Systems for Industrial Automation: Process Control and Related Applications.” Website: http://ipi.ir/standard/STANDS/ISA/100.11A.PDF. 2009.

[22] Chen, Yu (2017). “IEC 62601: Wireless Networks for Industrial Automation—Process Automation (WIA-PA).” Website: http://www.cs.wayne.edu/~hzhang/courses/8260/Lectures/Chapter%2034%20-%20IEC62601%20Wireless%20Networks%20for%20Industrial%20Automation%20-%20Process%20Automation%20%28WIA-PA%29.pdf. 2017.

[23] Beckhoff (2017). “EtherCAT-The Real-time Ethernet Fieldbus.” Website: https://www.beckhoff.com/english.asp?ethercat/default.htm. 2017.

[24] Brooks, Paul (2001). “Ethernet/IP: Industrial Protocol White Paper.” IEEE, EFTA, Logix/NetLinx Technology Adoption. Rockwell Automation. Website: http://literature.rockwellautomation.com/idc/groups/literature/documents/wp/enet-wp001_-en-p.pdf. October 2001.

[25] Real Time Automation (2008). “EtherCAT Leopard-like Speed and Efficiency.” Website: http://rtaautomation.wpengine.netdna-cdn.com/wp-content/uploads/2014/07/ECAT_OV.pdf. 2008.

[26] EtherCAT Technology Group (2016). EtherCAT-the Ethernet Fieldbus. Website: https://www.ethercat.org/en/technology.html#3.1. August, 2016.

[27] Knapp, E. D., & Langill, J. T. (2014). Industrial Network Security: Securing Critical Infrastructure Networks for Smart Grid, SCADA. Syngress. December, 2014.
[28] Krutz, R.L. (2006). Securing SCADA Systems. Wiley, Indianapolis. 2006.

[29] Acromag Incorporated. (2002). Department of Engineering and Information Technology, University of Catania. Website: http://www.diit.unict.it/users/scava/dispense/II/Profibus.pdf.

[30] Lian, F., Moyne, J., & Tilbury, D. (2001). “Performance Evaluation of Control Networks: Ethernet, ControlNet, and DeviceNet.” IEEE Control Systems Magazine, pp. 66-83. February, 2001.

[31] WinDump (2013). TcpDump for Windows using WinPcap. Riverbed Technology. Website: https://www.winpcap.org/windump/
