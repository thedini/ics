---
title: "Cyber Physical Systems"
author: "Constantine Macris"
date: "TBD"
subject: "Industrial Control System Hardware -- Sensor & Actuators"
subtitle: "Class 2-5"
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

# Industrial Control System Hardware -- Sensors and Actuators

## Learning Outcomes

## Warm Up

Consider the following questions:

* What is an actuator? What is a sensor?
* How do sensors operate?
* How do actuators enable the control functions of an ICS?

## Sensor

* Performs the measurement of a process variable and initiates an activation process
* These functions can only be as effective as the sensor

## Sensor Characteristics

* Response Time
* Accuracy
* Consistency
* Sensitivity

<!--

In a process control loop, the device that performs the measurement of a process variable and initiates an activation process is the sensor. This measurement can only be as effective as the sensor itself. This sensor effectiveness is based on the following characteristics [9]:

* Response Time. This property of the sensor describes its ability to respond to a change in the measured variable. This can vary depending on the type of the variable that is being measured. Pressure and temperature measurement may take a bit longer compared to liquid level measurement. The response time property is very critical when the process control loop requires a very fast response to changes in the measured variable.
* Accuracy. This property refers to the degree to which the result of the measurement made by the sensor conforms with the actual value of the control variable. Oftentimes, there is a tolerance value, which is the acceptable deviation from the actual value. As long as the measured value is within this tolerance value, the sensor is considered accurate.
* Consistency. The ability of the sensor in producing the same measured value given exactly the same input parameters is called consistency.
* Sensitivity. This property refers to how well the sensor responds to the rate of change in the input value. A highly sensitive sensor should respond the same way, i.e. produce an accurate measurement, in both low and high rate of change in input value.

-->

## Types of Sensors

* Mechanically driven
* Electrically activated

<!--

There are various types of sensors ranging from those that are mechanically driven to electrically activated. Limit switches are fundamentally physical-driven devices that convert mechanical motion into electrical signals. A limit switch is shown in Figure 12. Proximity sensors are those that detect the presence of an object without the need for physical contact. A proximity switch is shown in Figure 13. Other types of sensors include a Hall-effect device, which detect the presence of a magnetic field, a photoelectric sensor that utilizes the light energy to detect the presence or absence of an object, and an ultrasonic sensor, which uses high-frequency sound waves to detect objects. An ultrasonic sensor is shown in Figure 14.

-->


## Limit Switch

![Limit Switch](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6a/Eindschakelaar_op_de_Mallegatsluis_in_Gouda.JPG/800px-Eindschakelaar_op_de_Mallegatsluis_in_Gouda.JPG)

## Proximity Sensor

![Proximity Sensor](http://www.matweb.com/services/DI_images/inductive-proximity-sensors.jpg)

## Ultrasonic Sensor

![Ultrasonic Sensor](https://www.rockwellautomation.com/content/dam/rockwell-automation/sites/images/products/allenbradley/gl/medlrgprod/873c-ultrasonicsensor-left1-large-312w255h.jpg)

## Actuator

Mechanical or electro-mechanical device
Provides controlled motion in ICS

<!--

Actuators are mechanical or electro-mechanical devices that provide controlled and sometimes limited movements in industrial control systems. The two basic motions of actuators are linear and rotary. Linear actuators, which works basically on a push or pull motion, are used mainly for positioning control. Rotary actuators, which function on a rotary motion, is are used mainly in controlling flow valves [10]. A linear actuator, a hydraulic type, is shown in Figure 15. Notice the two ports: Retract Flow and Extend Flow, which enable the forward and backward motion of the actuator.

-->

## Actuation Motions

* Linear
* Rotary

## Linear Actuator

![Actuator](https://cdn.shopify.com/s/files/1/0061/7735/7891/articles/IMG_4750_12d5c507-9173-4a95-9bab-a9f0bbac4064_1080x.jpg?v=1563641514)

## Rotary Actuator

![Rotarty Actuator](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Schwenkantrieb_auf_klappe.jpg/800px-Schwenkantrieb_auf_klappe.jpg)

(By HerbstrittM - Own work, CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=1670377)

## Another Rotary Actuator

![Rotary Pneumatic](https://img.hydraulicspneumatics.com/files/base/ebm/hydraulicspneumatics/image/2019/03/hydraulicspneumatics_1882_parker_rp_promo.png?auto=format&fit=crop&h=556&w=1000&q=60)

By Bill SErvice - Hydraulics & Pneumatics https://www.hydraulicspneumatics.com/technologies/cylinders-actuators/article/21885216/pneumatic-rotary-actuators-back-to-school)

## Types of Actuators

* Hydraulic
* Pneumatic
* Electric
* Thermal/Magnetic
* Mechanical

<!--

There are five main types of actuators:

* Hydraulic - This type of actuator uses hydraulic energy for controlling motion. It relies on the principle of fluid compression to generate the necessary force. It typically consists of a hollow cylinder tube filled with fluid, a piston, and a rod. The drawback of this type of actuator is in its inability to produce an accelerated motion. Figure 16 depicts a schematic of a hydraulic actuator.
* Pneumatic - This type of actuator uses the energy of compressed air to produce linear or rotary motion. It is mostly used with a valve to quickly open or close a diaphragm to enable the start or stop of the flow of fluid.
* Electric - In this type of actuator, electrical energy is converted to mechanical force to actuate a device or equipment. Typical applications for this type of actuator are opening and closing dampers, door controls, conveyors, and machine braking mechanism.
* Thermal/Magnetic - This type of actuator can be controlled through the application of thermal or magnetic energy. It is much lighter and compact compared to the other types. Typical applications include PC board temperature actuator, remote switch controller, micro pumps, door locks, hair dryer cutoff, and motor protector.
* Mechanical - This type of actuator converts rotary motion into linear motion to produce movement. It consists of gears, pulleys, chains, rails, and other devices.

-->


## Hydraulic Actuator
![Hydraulic Actuator](https://www.savery.co.uk/skin/savery/images/static/systems/cylinders-actuators.jpg)

## Linear Encoder

![Linear Encoder](https://1ugn2l2m3z2y31d4y73c1m5w-wpengine.netdna-ssl.com/wp-content/uploads/2019/10/THK-SHS-LE_Web.jpeg)

## Reading Linear Encoder

![](https://www.posic.com/media/catalog/product/cache/fa7f3e4482e94fbc7d672e8522fd9e42/a/p/ap9200l-absolute-linear-encoder-kit.jpg)

## Reading

Y. Yang and Y. Chen, "Innovative Design of Embedded Pressure and Position Sensors for Soft Actuators," in IEEE Robotics and Automation Letters, vol. 3, no. 2, pp. 656-663, April 2018.

J. Zhang and B. Cui, "Controlling a class of stochastic distributed parameter systems using mobile sensor-actuator networks with missing measurements," 2017 Chinese Automation Congress (CAC), Jinan, China, 2017, pp. 451-455.

<!--
## Module 2 References

[1]  President’s Commission on Critical Infrastructure Protection. “Critical Foundations-Protecting America’s Infrastructures.” Website: http://www.fas.org/sgp/library/pccip.pdf.
[2]  President’s Critical Infrastructure Protection Board and the Department of Energy “21 Steps to Improve Cyber Security of SCADA Networks.” Website:   http://www.oe.netl.doe.gov/docs/prepare/21stepsbooklet.pdf
[3] United States Department of Home land Security. “Cyber Storm Exercise Report,” September 12, 2006. Website: http://www.dhs.gov/xlibrary/assets/prep_cyberstormreport_sep06.pdf.
[4] Rockwell Automation. Stratix Managed Switches. User Manual. Website: http://literature.rockwellautomation.com/idc/groups/literature/documents/um/1783-um007_-en-p.pdf.
[5] JakeUM (Product Photograph) [GFDL (http://www.gnu.org/copyleft/fdl.html) or CC BY-SA 3.0 (https://creativecommons.org/licenses/by-sa/3.0)], via Wikimedia Commons. Underwater Linear Actuator. Website https://commons.wikimedia.org/wiki/File%3AUnderwater_Linear_Actuator.png.
[6] Rockwell Automation. Allen-Bradley™ ControlLogix 5580 Controllers. User Manual Website: http://literature.rockwellautomation.com/idc/groups/literature/documents/um/1756-um543_-en-p.pdf.
[7] Rockwell Automation. Allen-Bradley™ SLC 500 Modular Hardware Style User Manual Website: http://literature.rockwellautomation.com/idc/groups/literature/documents/um/1747-um011_-en-p.pdf.
[8] Rockwell Automation. FactoryTalk® Historian SE. Installation and Configuration Guide. Website: http://literature.rockwellautomation.com/idc/groups/literature/documents/in/hse-in025_-en-e.pdf.
[9] Bartelt, Terry, Industrial Automated Systems Instrumentation and Motion Control, Delmar, Cengage Learning, Clifton Park, NY 2011.
[10] Mtsunny. Bolt Shut-off Nozzle type BHP - pneumatic or hydraulic actuation info. Website: https://commons.wikimedia.org/wiki/File:Bolt_Shut-off_Nozzle_type_BHP_pneumatic_or_hydraulic_actuation_info.jpg#file.

-->
