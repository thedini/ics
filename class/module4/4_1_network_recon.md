---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "13OCT2021"
subject: "ICS Network Security -- Network Reconnaissance"
subtitle: "Class 4-1"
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

# ICS Network Security -- Network Reconnaissance

## Learning Outcomes

* Describe the purpose of ICS network reconnaissance.
* Describe the common tools for ICS network reconnaissance.
* Identify the ICS devices on a network.

## Warm Up

Consider the following questions:
* How can an ICS network be mapped?
* Can the attributes of each device in an ICS network be found?
* What are the tools used for ICS network reconnaissance?

## Network Reconnaissance

* Process of scanning the ICS network for the purpose of mapping the devices attached to the network.
* Discover important characteristics:
  * ports opened and closed
  * IP addresses
  * services offered
  * operating systems
* Could possibly have a harmful effect on an ICS

<!--

ICS network reconnaissance is the process of scanning the ICS network for the purpose of mapping the devices attached to the network and their vital characteristics such ports opened and closed, IP addresses, services offered, and operating systems. Although this process is passive and non-intrusive, it could have a harmful effect on an ICS. The most common and basic tools for network reconnaissance are ping, netstat and traceroute. More advanced tools, which will be the main topic in this lesson, are the nmap and the zenmap network mapping tools.

-->

## Common Tools for ICS Network Reconnaissance

* ping
* netstat
* traceroute
* nmap
* zenmap

<!--


-->

## Ping

This tool sends out Internet Control Messaging Protocol (ICMP) echo packets to a specified host to check its responsiveness. In IPv6, the equivalent command is ping6.    

<!--

his is a command-line network utility tool that comes with most operating systems. This tool sends out Internet Control Messaging Protocol (ICMP) echo packets to a specified host to check its responsiveness. However, if the firewall on that host is configured to block ICMP requests, then it would appear that it is not responding to the request. In IPv6, the equivalent command is ping6.  

If you are no familiar with the ping command try to open up a terminal (on Linux/OSx) or Powershell/Command Prompt (on Windows) and Ping a host name or FQDN

-->

## Netstat

A command-line network utility tool that is used to display network connectivity information such the contents of the routing table, the active ports, number of bytes sent and received, etc.

<!--

The manual page for netstat in Ubuntu 21.04 reads:

```
This program is mostly obsolete.  
Replacement for netstat is  ss.   
Replacement for netstat -r is ip route.  
Replacement for netstat -i is ip-s link.  Replacement for netstat -g is ip maddr.
```

That being said note the replacements and take a moment to read the documentation. Netstat will still work so feel free to use it but the future is not bright for this tool
-->

## Traceroute

A command-line network diagnostic tool that is used to determine the route to a specified host by sending Internet Control Message Protocol (ICMP) echo packets to that host.

<!--

Traceroute (tracert in Windows®) is a command-line network diagnostic tool that is used to determine the route to a specified host by sending Internet Control Message Protocol (ICMP) echo packets to that host. In these packets, Traceroute uses varying Time-To-Live (TTL) values. The TTL value is 1 at the start so when it crosses the first router, it is decremented to zero. The router then sends an ICMP "Time Exceeded" message back to the source. The TTL is incremented at each subsequent transmission until it reaches the specified host. This technique allows the source of each error message to be documented and hence, tracing the route from the sender to the receiver.

In Linux you will see both `traceroute6` and `tracepath`. Traceroute was part of a package called `net-tools` and is no longer deault to be installed on most modern versions of Linux. Intead the `ip` command comes standard and `tracepath` which is comparable.

-->


## Advanced Recon

* Nmap - A free and open source utility for network discovery and security auditing. It uses raw IP packets to discover hosts on the network.

* Zenmap - The graphical interface of nmap. It summarizes details about a single host or a complete scan in a convenient display and displays a map topology of discovered networks.

<!--

Nmap ("Network Mapper") is a free and open source utility for network discovery and security auditing [1]. It uses raw IP packets to discover hosts on the network, the services offered by each of those hosts, the operating system running in each, the type of packet filters/firewalls in each, etc. It is available for all major operating systems such as Linux, Windows, and Mac OS X.

Zenmap. Zenmap is the graphical interface of nmap. It is still free and open source. Zenmap can arrange its display to show all ports on a host or all hosts running a particular service. It summarizes details about a single host or a complete scan in a convenient display. It even displays a map topology of discovered networks [1]. Further, it facilitates the saving of previous and current scans for the purposes of comparison and establishing network and system baselines.

-->

## Network Recon with Zenmap

This is an example network we will scan with Zenmap

![Network Layout](zenmap_network.png)

<!--

Make sure that the OpenPLC web interface on Host B is remotely accessible by browsing it from Host A. If it is not accessible, enable http service on port 8080 on the Windows firewall of Host B. When remotely browsing the OpenPLC web interface from Host A, the displayed web page should resemble Figure 2.

Next, double click on the zenmap icon to launch the GUI. You should see a figure similar to that shown in Figure 3. Enter the target address, select Quick scan on the drop-down profile, and click the Scan button.

-->

## Zenmap Quick Scan

![Zenmap Quick Scan](zenmap_results.png)

<!--

Notice that the scan did not produce a Modbus service nor a report on port 502, the standard Modbus TCP port. Change the scan configuration similar to that shown on Figure 4.
-->

## Zenmap Intense Scan

![Zenmap Intense scan](zenmap_intense.png)

<!--

This time, Host B will be subjected to an intense scan on all TCP ports.


-->


## Zenmap Intense Scan Results

![Zenmap Intense Scan Results](zenmap_intense_results.png)

<!--

The output of the intense scan on all TCP ports is shown in Figure 5. This time, the Modbus TCP service is manifested and that port 502 is open for that service.

-->

## Active Learning

Read and write a review on the following ICS report (located in the resources folder):

Industrial Control Systems Cyber Emergency Response Team (ICS-CERT). ICS-CERT Annual Assessment Report. FY 2016. Website:
https://ics-cert.us-cert.gov/sites/default/files/Annual_Reports/FY2016_Industrial_Control_Systems_Assessment_Summary_Report_S508C.pdf.


<!--

## Supplementary Reading

Supplementary Readings
R. S. Ramachandruni and P. Poornachandran, "Detecting the network attack vectors on SCADA systems," 2015 International Conference on Advances in Computing, Communications and Informatics (ICACCI), Kochi, 2015, pp. 707-712.
A. Keliris and M. Maniatakos, "Remote field device fingerprinting using device-specific modbus information," 2016 IEEE 59th International Midwest Symposium on Circuits and Systems (MWSCAS), Abu Dhabi, 2016, pp. 1-4.
doi: 10.1109/MWSCAS.2016.7870006

-->
