---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "2021"
subject: "Case Study"
subtitle: "Stuxnet"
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

# Stuxnet Case Study

## Iran's Nuclear Program

The timeline that gets us to the Stuxnet event starts a lot longer ago than you may think. Stuxnet was launched in 2010 but to understand how we (as a world) got to that point we need to look back. Way back to 1957 when Iran joined in a program with the USA called "Atoms for Peace".

* [Columbia K=1 Writeup](https://k1project.columbia.edu/content/atoms-peace-jcpoa-history-iranian-nuclear-development)
* [Columbia K=1 Infograpic](https://public.tableau.com/profile/k1project#!/vizhome/IranianNuclearHistory/Dashboard1)

But first lets go back a little more first... In 1945 America uses two atomic weapons on Japan that helps to end World War 2 and springboard America into a leadership role as the worlds first nuclear power. The US used nuclear power as a policy tool and was aiming at building [peaceful nuclear programs](https://www.iaea.org/about/history/atoms-for-peace-speech).

Following the timeline we see:

* 1967 Tehran supplied with 5 MW Research Reactor by US - [Tehran Research Reactor](https://iranprimer.usip.org/sites/default/files/u/TRR.jpg) (TRR)
* 1970 Iran signs Nuclear Non-Proliferation Treaty (NPT) - Opened up inspection from International Atomic Energy Agency (IAEA)
* 1974 Shah Establishes Atomic Energy Organization of Iran (ATOI). Plans on building 20 reactors
* 1975 German Company KraftWerk get  ~ $5B to build two nuclear power plants -- mainly the Bushehr Nuclear Plant

---- Iranian Revolution -----

* 1979 Ayatoliah Ruhollah Khomeini decides nuclear power is "Un-Islamic" -- Kinda angry about the IAEA inspections
* 1979 Given KraftWerk's deal was with the Shah not the new government they decide to stiff Iran and not finish the Bushehr Plant and keep the rest of the money.
* 1995 Iran hires Russia to finish the 915MW Bushehr Plant

At the same time as the Bushehr Plant was being finished the Iranians were building a secret underground facility at [Natanz](https://en.wikipedia.org/wiki/Nuclear_facilities_in_Iran#Natanz) for enrichment of Uranium. This facility uses centrifuges accomplish this. The secret facility was leaked in 2002. This angered the USA and when Iranian President Mahmoud Ahmadinejad announced in 2006 that they had completed their goal of uranium enrichment this set off George W. Bush.

## Stuxnet on the scene

Stuxnet was discovered by a security researcher at the firm VirusBlokAda in Belarus on June 17th 2010. A customer of the company from Iran contacted the company because their machine was unstable and kept rebooting on a [SIMATIC WinCC](https://new.siemens.com/global/en/products/automation/industry-software/automation-software/scada/simatic-wincc-v7.html) server. This was an Industrial Control SCADA software. The researcher identified what was thought to be a Zero-Day vulnerability in the Operating System an decided to contact Microsoft. The malware was a whopping 1MB in size which is considerably larger than standard malware (10-20 times larger). When the security team at Microsoft determined the malware used not one but **FOUR** Windows zero-day vulnerabilities. Symantec later discovered the malware was made around 2006-2007.

* If you want a technical deep drive look at [To Kill a Centrifuge](https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf).
* [Malware analysis by Symantec](https://www.wired.com/images_blogs/threatlevel/2010/11/w32_stuxnet_dossier.pdf)
* [History of Stuxnet](https://www.afcea.org/committees/cyber/documents/TheHistoryofStuxnet.pdf)

In short Stuxnet was responsible for the damage or destruction of over 3000 centrifuges. It was able to bypass an air-gapped network and was by far one of the most advanced pieces of malware ever written. NYT later attributed the ["Olympic Games"](https://archive.nytimes.com/www.nytimes.com/interactive/2012/06/01/world/middleeast/how-a-secret-cyberwar-program-worked.html) as a US Israel program.

## Technical Deep Dive

Lets jump into the PDF for a deep dive!
