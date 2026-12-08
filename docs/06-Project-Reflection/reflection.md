---
title: Project Design and Results Reflection
---

The project has been split into three main boards: Power distribution and chip processing, motor control and camera/IR. The largest of the three boards provides regulated power to the other two, and also has additional female headers through which +5V and +3.3 are accessible as well. The motor control board serves to communicate with the ESP32 so that the motor can appropriately turn on and off when the ESP32 receives a signal via Bluetooth. The combined Camera/IR sensor operates somewhat more independently, where the camera is sent out via the tether to the user laptop. The IR still remains connected to the ESP32 for further processing. 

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
