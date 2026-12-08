---
title: Project Design and Results Reflection
---

# General Functionality

The project has been split into three main boards: Power distribution and chip processing, motor control and camera/IR. The largest of the three boards provides regulated power to the other two, and also has additional female headers through which +5V and +3.3 are accessible as well. The motor control board serves to communicate with the ESP32 so that the motor can appropriately turn on and off when the ESP32 receives a signal via Bluetooth. The combined Camera/IR sensor operates somewhat more independently, where the camera is sent out via the tether to the user laptop. The IR still remains connected to the ESP32 for further processing. In this case, the independent camera subsystem allows for live feedback to the user, allowing them to see any irregularities within the pipe. The IR provides numerical feedback on the potential distance to a blockage. The motor control subsystem allows for the user to more accurately control the crawler without accidentally providing the wrong input, i.e. when they need the crawler to remain stationary without accidentally moving forward or back. 

# Decision Making Process

Each subsystem was split up between group members depending on their individual strengths as well as foresight into how each board could appropriately fit within the crawler. For instance, the board housing power distribution and chip processing was designed in such as way that it could fit alongside the battery in the middle compartment of the crawler, which reduces the need for a thicker tether trailing behind. Other boards were inherently smaller, however required more crucial integration into the 3D printed model. The camera needed a specific housing built into the general shape of the crawler and the motor control board required a closer proximity to the rear wheels. 

# Version 2.0 Discussion 

One of the core improvements that could be made to the board design would be to include an additional button to allow the serial programmer for the chip to enter boot mode. There were significant difficulties in prepping the ESP32S3 for code flashes. This debug process was lengthy and efforts could have been redirected elsewhere. Additionally, a different transistor setup for the motor control board's H-Bridge setup would be useful, as the original design had to be circumvented. A different camera that could be wired directly to the same chip could be useful as well so that this information could be communicated wirelessly, however this would require a more robust chip than the S3 model

# Schematic Layout

## Power In 

![PIN](POIN.png)

## 3.3V Regulator

![REG2](REG2.png)

## 5.0V Regulator 

![REG1](REG1.png)

## ESP32S3-WROOM-2 

![CHIP](CHIP.png)

## Power Out 

![POUT](POOUT.png)

## Motor Subsystem

![MOT](ENZOSCH.png)

# PCB Designs 

## Power Distribution and Central Processing PCB Layers 

Top Layer 

![Top](314PCBTOP.png)

Inner Copper Layer 1

![2nd](PCB2NDVIEW.png)

Inner Copper Layer 2

![3rd](314PCB3RD.png)

Bottom Layer

![Bot](314PCBBOT.png)

## Camera and IR Subsystem  

![Cam](ALESPCB.png)

## Motor Control Subsystem 

![MOT](ENZOPCB.png)
