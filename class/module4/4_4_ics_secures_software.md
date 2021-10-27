---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "25OCT2021"
subject: "ICS Network Security -- ICS Secure Software Development and Testing"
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

# ICS Network Security -- ICS Secure Software Development and Testing

## Learning Outcomes



## Warm Up



## Motovation to Secure ICS

* ICS operate our nation’s critical infrastructures
In 2016, ICS-CERT responded to 290 incidents reported by asset owners and industry partners.
* One of these incidents is a malware attack on a water control system facility that enabled a persistent malicious remote access.
* In FY2016, the first known cyberattack on a power grid that resulted in physical damage was discovered.
* Evidently, a mechanism to proactively prevent these cyber-attacks from materializing is needed.
* It is imperative that security must be instilled into the mindset of software developers.

<!--

Industrial control systems (ICS) such as those that operate our nation’s critical infrastructures are beset by challenges that affect the security of their real-time or near real-time operations. As documented in the 2016 ICS-CERT Year in Review [5], the Industrial Control Systems Cyber Emergency Response Team (ICS-CERT) responded to 290 incidents reported by asset owners and industry partners in 2016. One of these incidents is a malware attack on a water control system facility that enabled a persistent malicious remote access. Also in FY2016, the first known cyberattack on a power grid that resulted in physical damage was discovered. Evidently, a mechanism to proactively prevent these cyber-attacks from materializing is needed. It is imperative that security must be instilled into the mindset of developers and not make security as an after-thought. It is incumbent that software engineering education must include secure design, secure coding, and security testing to supplement the traditional concepts on software development.

-->

## Secure Software Design Strategies

* Secure by Design. This strategy advocates the application of the following secure methodologies at the outset of the design process.
* Secure by Default. This strategy can be achieved by the following: not installing features and capabilities by default, allowing least privilege to users, and applying adequate protection to resources through appropriate access control mechanisms.
* Secure in Deployment. This strategy advocates adhering to secure deployment guidelines such as the enabling of security features, creating quality patches, and secure utilization of the system.

<!--

In [6], Howard and LeBlanc describe a set of strategies: secure by design, by default, and in deployment to help achieve secure software development goals.

* Secure by Design. This strategy advocates the application of the following methodologies at the outset: designate a security personnel who is responsible for all security issues, require security training for all personnel, make sure that the threat models are in place after the completion of the design process, stay within the design and coding guidelines, correct bugs that deviate from the guidelines, continuously improve the guidelines, perform regression testing, simplify the code and the security model, and perform penetration testing [6].
* Secure by Default. This strategy can be achieved by the following: not installing features and capabilities by default, allowing least privilege to users, and applying adequate protection to resources through appropriate access control mechanisms.
* Secure in Deployment. This strategy advocates adhering to the following guidelines: ensure that the application enables the administration of security features, create quality patches for discovered vulnerabilities as soon as possible, and provide the user sufficient information, through a help facility or error messages, on securely using the system.

-->

## Secure Software Design Principles

* Learn from mistakes. Mistakes can be beneficial if taken as learning opportunities. In security, these mistakes can be security incidents or system vulnerabilities that are discovered.
* Minimize the attack surface. The attack surface refers to the number of ways an attacker can penetrate the system. By minimizing these opportunities, the probability of a successful attack gets smaller.
* Use defense in depth. Defense in depth is series of defense mechanisms that are used to protect a system from malicious intrusions. The idea is to build a series of defense mechanisms in a manner that if one fails, another will be in place to prevent the intruder from advancing.
* Use least privilege. The principle of least privilege refers to the concept of granting the minimal user privileges on a system based on what is needed by the user to effectively perform his/her function.

## More Scure Software Design Principles

* Assume external systems are insecure. The principle relates to the fact that any input originating from an external source could potentially be an attack vector.
* Plan on failure. There is no such thing as a perfect system. The constantly evolving hardware and software can cause one or both to fail. It is paramount that security contingency plans must be in place to alleviate the impact of such failure.
* Fail to a secure mode. Failure can place the system in a secure or insecure mode. Failing into an insecure mode could enable the loss of data integrity and/or confidentiality. It could also place the system in a highly vulnerable state that can lead to a successful attack.

## Even More Secure Software Design Principles

* Never depend on security by obscurity. Security by obscurity relies on the secrecy of design and implementation as the main method of providing system security.
* Do not mix code and data. Many of the security vulnerabilities are enabled due to the notion of mixing code with data. Examples of this include the mingling macro codes with data in Microsoft Office applications, the commingling of scripts with email, and the web page text with Javascript.
* Fix security code correctly. When a security flaw is discovered, assume that it appears in other places as well. Always assume that the design or code pattern of insecurity persists and will have to be eradicated everywhere it exists in the application.

<!--

Building on these secure software design strategies, Howard and LeBlanc [6] shared the following secure design principles that are widely accepted in practice:

* Learn from mistakes. Mistakes can be beneficial if taken as learning opportunities. In security, these mistakes can be security incidents or system vulnerabilities that are discovered. It is important to understand how and why these mistakes occur. It is equally important to learn from these mistakes to prevent them from recurring.
* Minimize the attack surface. The attack surface refers to the number of ways an attacker can penetrate the system. By minimizing these opportunities, the probability of a successful attack gets slimmer. Minimizing the attack surface entails enabling a secure installation of the system as the default. If a feature is not a necessary for the normal operation of the system, then it should be disabled.
* Use defense in depth. Defense in depth is series of defense mechanisms that are used to protect a system from malicious intrusions. The idea is to build a series of defense mechanisms in a manner that if one fails, another will be in place to prevent the intruder from advancing.
* Use least privilege. The principle of least privilege refers to the concept of granting the minimal user privileges on a system based on what is needed by the user to effectively perform his/her function. For example, a user who performs data backup does not need administrative privileges such as installing applications and creating user accounts.
* Assume external systems are insecure. The principle relates to the fact that any input originating from an external source could potentially be an attack vector. A client could potentially harm a server with a harmful code masquerading as a legitimate request. Likewise, a trusted server, if compromised, can potentially be a carrier of malicious data.
* Plan on failure. There is no such thing as a perfect system. The constantly evolving hardware and software can cause one or both to fail. It is paramount that security contingency plans must be in place to alleviate the impact of such failure.
* Fail to a secure mode. Failure can place the system in a secure or insecure mode. Failing into an insecure mode could enable the loss of data integrity and/or confidentiality. It could also place the system in a highly vulnerable state that can lead to a successful attack. Failing securely protects the system and the information within from any disclosure or tampering. Further, these failures must be properly logged for future reference. Hereunder is an example, a slightly modified version of the example from Howard and LeBlanc [6], of failing into an insecure mode.

```
int PFlag = AccessPermission ( … );
if (PFlag == ACCESS_DENIED){
	// failed
} else {
	//success…proceed with privileged instruction
}
```

The problem with this code fragment is the unanticipated value that PFlag is initialized.  This could happen during the AccessPermission() function call due to a system failure such as heap or stack overflow. Having the PFlag set to a value other than ACCESS_DENIED would execute the privileged instruction. A “fail to secure” code would look like the following:  

```
int PFlag = AccessPermission ( … );
if (PFlag == NO_ERROR){
	//success…proceed with privileged instruction
} else {
	//failed
}
```

* Never depend on security by obscurity. Security by obscurity relies on the secrecy of design and implementation as the main method of providing system security. An interesting, although a bit appalling, example of this is on an attempt to secure an online poll by not allowing anyone to vote more than once. In this case, the security mechanism seems to be hidden in cookies. However, this can easily be circumvented by deleting the cookie.
* Do not mix code and data. Many of the security vulnerabilities are enabled due to the notion of mixing code with data. Examples of this include the mingling macro codes with data in Microsoft Office applications, the commingling of scripts with email, and the web page text with Javascript.
* Fix security code correctly. When a security flaw is discovered, assume that it appears in other places as well. Always assume that the design or code pattern of insecurity persists and will have to be eradicated everywhere it exists in the application. It is better to fix the security code as early in the design or implementation process as possible.

https://www.pearson.com/us/higher-education/program/Le-Blanc-Writing-Secure-Code-2nd-Edition/PGM76030.html
-->

## Secure Coding

Request validation. This activity includes user authentication and authorization, request cleansing, and data encapsulation. It is imperative that proper user authentication for system access and authorization for data retrieval is enforced. In ICS, this security mechanism must be applied, not only to the system devices, but also to the HMI and the historian as well.
 
Exception Handling. In many modern programming languages error handling mechanisms are provided. It would be best to judiciously handle these so called exceptions to let the application perform a graceful degradation without revealing messages that can be used by the adversary to craft an attack.

## More Secure Coding

* Creation of self monitoring code. Self monitoring code is another defense in depth mechanism that automates the process of monitoring security events.
* Recognition of the faults of programming languages. Certain security faults are prevalent to most programming languages. These limitations are extensively documented in published literature. Developers, at the very least, must be familiar with the following programming faults:
  * Buffer overflow. A buffer overflow is an application or system run-time condition in which an attempt is made to write more data into a buffer than it can hold.
  * Unsafe functions. Unsafe C/C++ function calls are the most notorious and potentially dangerous functions.

<!--

After completing the secure design processes, implementation steps that include secure coding activities come next. These activities are described by Grembi [7] as follows:

* Request validation. This activity includes user authentication and authorization, request cleansing, and data encapsulation. It is imperative that proper user authentication for system access and authorization for data retrieval is enforced. In ICS, this security mechanism must be applied, not only to the system devices, but also to the HMI and the historian as well. Requests, especially those made on the historian could possibly carry malicious strings that facilitate SQL injection. Thus, requests must be scrubbed of unexpected strings or special characters. Encapsulation is a technique of shielding data from direct access and making them accessible only through class mutator and accessor methods. Limiting data access through these methods provides a mechanism for defense in depth.
* Exception Handling. In many modern programming languages error handling mechanisms are provided. It would be best to judiciously handle these so called exceptions to let the application perform a graceful degradation without revealing messages that can be used by the adversary to craft an attack.
* Creation of self monitoring code. Self monitoring code is another defense in depth mechanism that automates the process of monitoring security events. In addition, the application implementation must include robust alert and recovery features to effectively handle security incidents.
* Recognition of the faults of programming languages. Certain security faults are prevalent to most programming languages. These limitations are extensively documented in published literature. Developers, at the very least, must be familiar with the following programming faults:
  * Buffer overflow. A buffer overflow is an application or system run-time condition in which an attempt is made to write more data into a buffer than it can hold. This attempt to write data outside the bounds of a block of allocated memory can cause a program to crash or the execution of malicious code [8].
  * Unsafe functions. Unsafe C/C++ function calls are the most notorious and potentially dangerous functions. These functions have safe counterparts that can be used instead.

-->

## ICS Software Testing

* Software testing is the process of verifying and validating that an application or system software fulfills all the specifications and performs all the functions for which it is intended.
* Verification is mostly static in nature;  the process of validation is dynamic.
* ICS software security testing is basically a type of software testing that centers on checking whether the applications that control the operations of ICS are secure or not.

<!--

Software testing is the process of verifying and validating that an application or system software fulfills all the specifications and performs all the functions for which it is intended. While the process of verification is mostly static in nature, the process of validation is dynamic. Verification methods include code inspections, design walkthroughs, and document reviews. Validation methods include black box testing, gray box testing, and white box testing. In this lesson, we focus on ICS software security testing.

-->

## ICS Security Concepts to be Tested

* Confidentiality. This concept deals with the need to keep information secret. In ICS, it is not as important as integrity and availability.
* Integrity. This concept requires that information be free from corruption. It is very critical that data going to and coming from control devices and peripherals are tamper-free .
* Availability. This concept requires the availability of devices and information at all times to enable effective and efficient operations.

## More ICS Security Concepts to be Tested

* Authentication. The authentication of users and devices must be enforced at all times. Older ICS systems have been designed with very little security features such as that on authentication.
* Authorization. This concept specifies the access limitations of authenticated users and devices. It implements the security principle of least privilege.
* Non-repudiation. This concept ensures that operational control or actions can trivially be associated to a unique device or user.

<!--

ICS software security testing is basically a type of software testing that centers on checking whether the applications that control the operations of ICS are secure or not. It is making sure that ICS software behave in face of a malicious attack. There are six basic ICS security concepts that need to be covered by testing processes:

* Confidentiality. This concept deals with the need to keep information secret. In ICS, it is not as important as integrity and availability.
* Integrity. This concept requires that information be free from corruption. It is very critical that data going to and coming from control devices and peripherals are tamper-free for secure and safe operations.
* Availability. This concept requires the availability of devices and information at all times to enable effective and efficient operations.
* Authentication. The authentication of users and devices must be enforced at all times. Older ICS systems have been designed with very little security features such as that on authentication. A challenge to security practitioners working on ICS is to redesign and implement application software with authentication mechanisms.
* Authorization. This concept specifies the access limitations of authenticated users and devices. It implements the security principle of least privilege.
* Non-repudiation. This concept ensures that operational control or actions can trivially be associated to a unique device or user.

ICS software security testing may involve additional types of traditional software such as black box testing, unit testing, integration testing, functional testing, regression testing, scalability testing, stress testing, etc.   In what follows, we shall look closely into the usability testing of a Human Machine Interface (HMI) and integrity testing of a Data Historian—both of which are principal components of an ICS.

-->

## ICS Software Testing

* HMI Usability Testing. HMI usability testing, a black box testing technique, checks the level of acceptability of the HMI by the users.
* Data Historian Integrity Testing. Data Historian integrity testing refers to the verification process that data being stored by the ICS is not compromised during saving, updating, restoring, or retrieving.

<!--

HMI Usability Testing. HMI usability testing, a black box testing technique, checks the level of acceptability of the HMI by the users. The parameters involved in this type of ICS software testing are the following: the navigation setup, the layout of controls, the speed, the content, and the ease of use.  

Data Historian Integrity Testing. Data Historian integrity testing refers to the verification process that data being stored by the ICS is not compromised during saving, updating, restoring, or retrieving. This type of testing is intended to uncover design flaws that may result in data corruption, unauthorized data access, lack of data integrity across multiple tables or databases, and degradation in performance.

-->

## Active Learning Activity

Read and write a response on Chapter 2 (Defense-in-Depth Strategies) of the following DHS report (located in the resources folder):

Department of Homeland Security (DHS), Office of Cybersecurity and Communications, “Recommended Practice: Improving Industrial Control System Cybersecurity with Defense-in-Depth Strategies.” Industrial Control Systems Cyber Emergency Response Team. Website: https://ics-cert.us-cert.gov/sites/default/files/recommended_practices/NCCIC_ICS-CERT_Defense_in_Depth_2016_S508C.pdf. September, 2016.

## Supplementary Readings

E. Enoiu, D. Sundmark, A. Čaušević and P. Pettersson, "A Comparative Study of Manual and Automated Testing for Industrial Control Software," 2017 IEEE International Conference on Software Testing, Verification and Validation (ICST), Tokyo, 2017, pp. 412-417.

S. A. Jolly, V. Garousi and M. M. Eskandar, "Automated Unit Testing of a SCADA Control Software: An Industrial Case Study Based on Action Research," 2012 IEEE Fifth International Conference on Software Testing, Verification and Validation, Montreal, QC, 2012, pp. 400-409.
K. Siu et al., "Flight critical software and systems development using ASSERT™," 2017 IEEE/AIAA 36th Digital Avionics Systems Conference (DASC), St. Petersburg, FL, 2017, pp. 1-10.
