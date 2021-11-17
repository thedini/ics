---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "8NOV2021"
subject: "ICS Network Security -- ICS Security Architecture and Controls"
subtitle: "Class 4-4"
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

# ICS Network Security -- ICS Security Architecture and Controls

## Learning Outcomes

* Describe the need for an ICS security architecture and the various segmented zones of a Purdue Control Framework.
* Describe the function of each level in the Cell/Area zone and the Enterprise zone.
* Understand the ICS security controls.

## Warm Up

* How does a secure ICS architecture looks like?
* What is the rationale behind an ICS network segmentation?
* What are the necessary controls needed by a secure ICS?

## Segregation of IT and OT Networks

* Best to separate the Information Technology (IT) network from the Operational Technology (OT) network.
* Network traffic activities such as those for web browsing, emails, FTPs, and cloud services must be allowed only in IT networks but never in OT networks.
* Inside the OT network, further segmentation of the network into layers could provide extra defense-in-depth mechanisms.
* Segmentation should be based on factors such as management authority, uniform policy and level of trust, functional criticality, and amount of communications traffic that crosses the domain boundary.

<!--

As previously described in Module 1, it is best to separate the Operational Technology network from the Information Technology (IT) network. Network traffic activities such as those for web browsing, emails, FTPs, and cloud services must be allowed only in IT networks but never in OT networks. Furthermore, inside the OT network, further segmentation of the network into layers could provide extra defense in depth mechanisms. This segmentation should be based on factors such as management authority, uniform policy and level of trust, functional criticality, and amount of communications traffic that crosses the domain boundary [10].   
In order to fully appreciate the reference logical architecture for a secure ICS network, we first look into the Purdue Enterprise Reference Architecture Model as shown in Figure 10. This model of a Control Hierarchy Logical Framework is developed by the International Society of Automation ISA-95 Committee for Manufacturing and Control Systems Security.
The framework is divided into four zones: The Cell/Area zone, the Manufacturing zone, the Demilitarized zone (DMZ), and the Enterprise zone.

-->

## Purdue Enterprise Reference Architecture Model

![Purdue Model](purdue.jpg)

Source: Didier, P., et al., “Converged Plantwide Ethernet (CPwE) Design and Implementation Guide.” Rockwell Automation and
Cisco Four Key Initiatives. Website:http://literature.rockwellautomation.com/idc/groups/literature/documents/td/enet-td001_-en-p.pdf.
September, 2011.

## Four-Zone Model of a Control Hierarchy Logical Framework

* The Cell/Area zone
* The Manufacturing zone
* The Demilitarized zone (DMZ)
* The Enterprise zone.

## Cell/Area Zone

* Availability and performance requirements are most distinct
* Three Level Segmentation
  * Level 0
  * Level 1
  * Level 2

<!--

The availability and performance requirements are most distinct in the Cell/Area zone [12]. This zone is further subdivided into the following three levels:
    • Level 0. In this network level are the sensors, actuators, drives, and any other ICS devices that require real-time I/O communications.
    • Level 1. The basic controllers are found in this level of the cell/area zone. These devices provide control functionalities such as batch, discrete and analog, drive, process, basic human machine interfacing, and safety.
    • Level 2. This level includes the control room, controller status indicators, ICS network/application administration systems, and other control-related applications such as the supervisory controller and the historian.
With regard to security, the Cell/Area zone is particularly susceptible to the following attacks: unauthorized access, MAC flooding and spoofing, spanning tree attack, VLAN attack, DHCP starvation, and DHCP impersonation. The purpose of the security design is to provide the following functions to prevent the realizations of these attacks [11]:
    • Securing network access by devices. By limiting access only to authenticated and authorized devices, the risk of process interruption can be mitigated.
    • Protecting key Cell/Area network infrastructure and functions. By enabling the built-in security features of network devices, attacks such as spanning tree attack, VLAN attack, DHCP attacks, and MAC attacks can be prevented.

-->

## Cell/Area Zone Security Issues

* The Cell/Area zone is particularly susceptible to the following attacks:
  * unauthorized access
  * MAC flooding and spoofing
  * spanning tree attack
  * VLAN attack
  * DHCP starvation and impersonation
* The purpose of the security design is to provide the following functions to prevent the realizations of these attacks :
  * Securing network access by devices.  
  * Protecting key Cell/Area network infrastructure and functions.

## Manufacturing Zone

* This zone includes the management functions for work flows and other IT services such as DHCP, DNS, file management and storage, and distributed directory information.
* The work flow management functions may include the following:
  * production scheduling
  * reliability assurance
  * site-wide control optimization
  * security management, and
  * network management.

<!--

Manufacturing zone. This zone includes the management functions for work flows and other IT services such as DHCP, DNS, file management and storage, and distributed directory information. The work flow management functions may include production scheduling, reliability assurance, site-wide control optimization, security management, and network management.

-->

## Demilitarize Zone

* Not included in the original Purdue Model but was put in place by Cisco® and Rockwell Automation® in their Converged Plantwide Ethernet Architecture.
* Provides for the separation of the Enterprise (layers 4 and 5) from the ICS network (layers 0, 1, 2, and 3).
* This separation is essential to ensure that the network traffic in the Enterprise do not affect the real-time availability and security requirements of the ICS network.
* Firewalls are deployed to enforce the separation and to act as defense in depth mechanisms.
* Additional functions : Unified Threat Management (UTM), authentication and authorization, Application and Data Sharing via Access replication or terminal services

<!--

Demilitarize zone (DMZ). This zone is not included in the original Purdue Model but was put in place by Cisco® and Rockwell Automation® in their Converged Plantwide Ethernet Architecture [11]. This zone provides for the separation of the Enterprise (layers 4 and 5) from the ICS network (layers 0, 1, 2, and 3). This separation is essential to ensure that the network traffic in the Enterprise do not affect the real-time availability and security requirements of the ICS network. As depicted in Figure 10, firewalls are deployed to enforce the separation and to act as defense in depth mechanisms. Additional functions that are provided by this zone are Unified Threat Management (UTM), authentication and authorization, Application and Data Sharing via Access replication or terminal services [11].

-->

## Enterprise Zone

* Many enterprise applications have been implemented to enable more efficient manufacturing as well as Internet applications to facilitate Business-to-Business (B2B) or Business-to-Consumer (B2C) communications.
* These applications may include Internet-based Enterprise Resource Planning (ERP), Customer Relationship Management (CRM), and supply chain management (SCM) systems.
* Although these new found conveniences provide some enhancement to productivity, they also have increased the cyber security risk, not only for the enterprise network but also for the ICS network as well.
* Further subdivided into two levels.

## Enterprise Zone Levels

* **Level 4**
* **Level 5**

<!--

Enterprise zone. Many enterprise applications have been implemented to enable more efficient manufacturing as well as Internet applications to facilitate Business-to-Business (B2B) or Business-to-Consumer (B2C) communications. These applications may include Internet-based Enterprise Resource Planning (ERP), Customer Relationship Management (CRM), and Supply Chain Management (SCM) systems. Although these new found conveniences provide some enhancement to productivity, they also have increased the cyber security risk, not only for the enterprise network but also for the ICS network as well. This zone is further subdivided into the following two levels:
    • Level 4. This network level includes the manufacturing facility IT services which may include scheduling systems, material flow applications, manufacturing execution systems (MES), and local IT services (phone, E-mail, printing, security/monitoring) [11].
    • Level 5. In this network level, management applications (such as ERP, SCM, CRM, etc.), productivity software (such as document processing, spreadsheets, presentation, etc.), and connectivity services (such as Internet access, Virtual Private Networks, etc.) are found.

This Purdue Model is further refined in the ANSI/ISA–62443-2-1 (99.02.01)–2009 Security for Industrial Automation and Control Systems: Establishing an Industrial Automation and Control Systems Security Program Standard. This standard has been developed in large part from a previous Technical Report produced by the ISA99 committee, ANSI/ISA–TR99.00.02–2004, Integrating Electronic Security into the Manufacturing and Control Systems Environment [13]. This standard is a complete security life-cycle program, with best practices for developing and deploying policy and technology solutions to address security issues in control systems. In this standard, segmentation of control system layers is realized through the utilization of “zones” and “conduits.” A zone is a grouping of logical or physical assets that share common security requirements based on factors such as criticality and consequence. An asset in a zone is designated with a security level capability which should be at least equal to the requirement level for that zone. If it fails to meet this minimum requirement, additional security measures must be implemented on that asset. Communications between zones must be done via conduits. A communication conduit facilitates the controlled access to zones, prevents the propagation of malware, resists Denial of Service attacks, and protects the integrity and conﬁdentiality of network traffic. The built-on controls in a conduit are intended to mitigate the difference between a zone’s security level capability and its security requirements. By focusing on conduit mitigations, the tedious and costly process of upgrading every asset in a zone to meet the security requirements is circumvented [14].

![Purdue](purdue.jpg)

Another adaptation of the Purdue Model is shown on Figure 11. This recommended secure ICS network architecture utilizes the same zones and conduits that were suggested by the ANSI/ISA–62443-2-1 standard. The placement of the network firewalls at strategic places facilitates the implementation of communication conduits.
-->

## Establishing Standards

* Refinement of the Purdue Model
* A complete security life-cycle program, with best practices for developing and deploying policy and technology solutions to address security issues in control systems. Segmentation of control system layers is realized through the utilization of “zones” and “conduits.”
* A zone is a grouping of logical or physical assets that share common security requirements based on factors such as criticality and consequence. An asset in a zone is designated with a security level capability which should be at least equal to the requirement level for that zone.
* Communications between zones must be done via conduits. A communication conduit facilitates the controlled access to zones.

## Recommended Secure ICS Network Architecture

![DHS Imporved Architecture](dhs_arch.png)

Source: Department of Homeland Security (DHS), Office of Cybersecurity and Communications, “Recommended Practice: Improving Industrial
Control System Cybersecurity with Defense-in-Depth Strategies.” Industrial Control Systems Cyber Emergency Response Team.
Website: https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/NCCIC_ICS-CERT_Defense_in_Depth_2016_S508C.pdf.
September, 2016.

## ICS Architecture Security Zones

![DHS Secutiy Zones](dhs_security_zone.png)

Source: Department of Homeland Security (DHS), Office of Cybersecurity and Communications, “Recommended Practice: Improving Industrial
Control System Cybersecurity with Defense-in-Depth Strategies.” Industrial Control Systems Cyber Emergency Response Team.
Website: https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/NCCIC_ICS-CERT_Defense_in_Depth_2016_S508C.pdf.
September, 2016.

## ICS Architecture Security Zones

* Enterprise Security Zone
* Manufacturing Security Zone
* Cell Security Zone

<!--

The ICS architecture security zones are depicted in Figure 12. The segmentation of business IT and OT networked information systems is based on the following basic functions:

* Enterprise Security Zone. This zone includes connectivity to the Internet, peer locations, and backup or remote offsite facilities, communication networks and servers such as email servers, Domain Name System (DNS) servers, web servers, database servers and other IT business systems. The Internet-facing DMZ is the untrusted section of this zone.
* Manufacturing Security Zone. This zone consists of the majority of monitoring and control functions. Operational support, such as data historians and HMIs, and engineering management systems are found in this zone. The Manufacturing Zone provides the required connectivity to the Enterprise zone and operational control to the field devices. The priority of this area is high. Risks are associated with its direct connectivity to any external systems or networks [12].
* Cell Security Zone. The Cell Security Zone contains systems used for local or remote area control, such as HMIs and PLCs, and basic input/output devices such as actuators and sensors. In most modern control system network, these devices will likely be accessible through an ICS protocol that is encapsulated within the Transmission Control Protocol/Internet Protocol (TCP/IP). It may also include safety-instrumented systems (SIS) on a separate network to minimize the risk of being compromised [12].

-->

## ICS Security Controls

<!--

It is imperative for an organization to implement effective security controls that could mitigate its risk exposure. Controls that assert the following security best practices are important:

-->

* Create an inventory of all devices.
* Create an inventory of all application and system software.
* Enable secure configurations for hardware and software on mobile devices, laptops, workstations, and servers.
* Implement a continuous vulnerability assessment and remediation program.
* Perform a system audit and minimize the use of administrative privileges.
* Identify, minimize, and secure all network connections to the ICS.

## ICS Security Controls

* Identify, minimize, and secure all network connections to the ICS.
* Harden the ICS and supporting systems by disabling unnecessary services, ports, and protocols.
* Enable available security features
* Implement robust configuration management practices.
* Perform continuous monitoring and assessment of the security of the ICS, networks, and interconnections.
* Implement a risk-based defense-in-depth approach to securing ICS systems and networks.
* Manage the human aspect of security by establishing expectations for performance, holding individuals accountable for their performance, establishing the necessary usage policies, and providing ICS security training for all personnel involved.

## Active Learning Activity

Read and respond to Chapter 2 (ICS Defense-in-depth Strategies) of the following ICS-CERT report (located in the resources folder):

Department of Homeland Security (DHS), Office of Cybersecurity and Communications, “Recommended Practice: Improving Industrial Control System Cybersecurity with Defense-in-Depth Strategies.” Industrial Control Systems Cyber Emergency Response Team. Website: https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/NCCIC_ICS-CERT_Defense_in_Depth_2016_S508C.pdf. September, 2016.

<!--
## Supplementary Readings

J. Graham, J. Hieb and J. Naber, "Improving cybersecurity for Industrial Control Systems," 2016 IEEE 25th International Symposium on Industrial Electronics (ISIE), Santa Clara, CA, 2016, pp. 618-623.

D. Robinson and C. Kim, "A cyber-defensive industrial control system with redundancy and intrusion detection," 2017 North American Power Symposium (NAPS), Morgantown, WV, 2017, pp. 1-6.

Z. Ma, A. Hudic, A. Shaaban and S. Plosz, "Security Viewpoint in a Reference Architecture Model for Cyber-Physical Production Systems," 2017 IEEE European Symposium on Security and Privacy Workshops (EuroS&PW), Paris, 2017, pp. 153-159.

O. A. Harshe, N. Teja Chiluvuri, C. D. Patterson and W. T. Baumann, "Design and implementation of a security framework for industrial control systems," 2015 International Conference on Industrial Instrumentation and Control (ICIC), Pune, 2015, pp. 127-132.

## References

[1] NMap.org, “NMap Security Scanner” Website: https://nmap.org/.
[2] Alves, T.R., Buratto, M., de Souza, F.M., and Rodrigues, T.V. “OpenPLC: An Open Source Alternative to Automation” IEEE 2014 Global Humanitarian Technology Conference, San Jose, CA. 2014.
[3] Bace, R.G. “Vulnerability Assessment” in Computer Security Handbook 5th Edition, Vol. 2, Bosworth, S., Kabay, E., and Whyne, E., eds. Chapter 46, pp.46.1-46.11. John Wiley & Sons, 2009.     
[4] Whitman, M.E. and Mattord, H.J. Management of Information Security. Cengage Learning, Boston, MA, 2017.  
[5] Industrial Control Systems Cyber Emergency Response Team (ICS-CERT). ICS-CERT Year in Review Industrial Control Systems Cyber Emergency Response Team 2016. Website: https://ics-cert.us-cert.gov/sites/default/files/Annual_Reports/Year_in_Review_FY2016_Final_S508C.pdf.
[6] LeBlanc, D. and Howard, M. Writing Secure Code, 2nd Ed. Microsoft Press. 2002.
[7] Grembi, Jason, Secure Software Development A Security Programmer’s Guide. Course Technology. Cengage Learning, Boston, MA, 2008.
[8] Open Web Application Security Project (OWASP). “Buffer Overflow.” Website: https://www.owasp.org/index.php/Buffer_Overflow. 2016.
[9] Open Web Application Security Project (OWASP). “Testing Guide v4.0” Website: https://www.owasp.org/images/1/19/OTGv4.pdf.
[10] Stouffer, K. V. Pilitteri, S. Lightman, M. Abrams, and A. Hahn, “Guide to Industrial Control Systems (ICS) Security.” NIST Special Publication 800-82rev2. National Institute of Standards and Technology, U.S. Department of Commerce. Website: http://dx.doi.org/10.6028/NIST.SP.800-82r2. May, 2015.
[11] Didier, P., et al., “Converged Plantwide Ethernet (CPwE) Design and Implementation Guide.” Rockwell Automation and Cisco Four Key Initiatives. Website:http://literature.rockwellautomation.com/idc/groups/literature/documents/td/enet-td001_-en-p.pdf. September, 2011.
 [12] Department of Homeland Security (DHS), Office of Cybersecurity and Communications, “Recommended Practice: Improving Industrial Control System Cybersecurity with Defense-in-Depth Strategies.” Industrial Control Systems Cyber Emergency Response Team. Website: https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/NCCIC_ICS-CERT_Defense_in_Depth_2016_S508C.pdf. September, 2016.
[13] International Society of Automation (ISA). ANSI/ISA–62443-2-1 (99.02.01)–2009 Security for Industrial Automation and Control Systems: Establishing an Industrial Automation and Control Systems Security Program.  Website: https://www.isa.org/store/products/product-detail/?productId=116731. 2009.
[14] Byres, E. “Revealing network threats, fears How to use ANSI/ISA-99 standards to improve control system security” InTech, January-February, 2011 issue. Pp. 26-31. 2011.  
[15] Rash, M. “Linux firewalls: Attack detection and response with iptables, psad, and fwsnort” No Starch Press. San Francisco, CA 2007.
[16] Nivethan, J. and M. Papa “On the use of open-source firewalls in ICS/SCADA systems,” Information Security Journal: A Global Perspective, Taylor & Francis Group.Pp.83-93. 2016.
[17] Department of Homeland Security (DHS). “Common Cybersecurity Vulnerabilities in Industrial Control Systems ,” Website: https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/DHS_Common_Cybersecurity_Vulnerabilities_ICS_2010.pdf. May, 2011.

-->
