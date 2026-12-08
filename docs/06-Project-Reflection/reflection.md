---
title: Project Design and Results Reflection
---

# General Functionality

The project has been split into three main boards: Power distribution and chip processing, motor control and camera/IR. The largest of the three boards provides regulated power to the other two, and also has additional female headers through which +5V and +3.3 are accessible as well. The motor control board serves to communicate with the ESP32 so that the motor can appropriately turn on and off when the ESP32 receives a signal via Bluetooth. The combined Camera/IR sensor operates somewhat more independently, where the camera is sent out via the tether to the user laptop. The IR still remains connected to the ESP32 for further processing. In this case, the independent camera subsystem allows for live feedback to the user, allowing them to see any irregularities within the pipe. The IR provides numerical feedback on the potential distance to a blockage. The motor control subsystem allows for the user to more accurately control the crawler without accidentally providing the wrong input, i.e. when they need the crawler to remain stationary without accidentally moving forward or back. 

# Decision Making Process

Each subsystem was split up between group members depending on their individual strengths as well as foresight into how each board could appropriately fit within the crawler. For instance, the board housing power distribution and chip processing was designed in such as way that it could fit alongside the battery in the middle compartment of the crawler, which reduces the need for a thicker tether trailing behind. Other boards were inherently smaller; however, they required more crucial integration into the 3D-printed model. The camera needed a specific housing built into the general shape of the crawler and the motor control board required a closer proximity to the rear wheels. 

# Version 2.0 Discussion 

One of the core improvements that could be made to the board design would be to include an additional button to allow the serial programmer for the chip to enter boot mode. There were significant difficulties in prepping the ESP32S3 for code flashes. This debug process was lengthy and efforts could have been redirected elsewhere. Additionally, a different transistor setup for the motor control board's H-Bridge setup would be useful, as the original design had to be circumvented. A different camera that could be wired directly to the same chip could be useful as well so that this information could be communicated wirelessly, however this would require a more robust chip than the S3 model

An improvement we could make to our communication architecture would be to add more information sent back to the user, especially for debugging. If we could find a way to report back to the user currents and voltages going through the system. It would be very useful for debugging electrical issues. Since we spent a lot of time on the project worrying about the processing power on the one ESP32 we were planning on using, it may have been wise to divide the labor between two ESP32’s instead. We could have given one ESP32 the task of processing information from the camera and IR receiver. And another ESP32 the task of receiving controls for the drivetrain and servo systems.

# Lessons Learned

1. Since we’re working on a lot of these things for the first time, it is important to have a backup plan that is simple and achievable with less time.
2. It is important to have a timeline, especially accounting for things that may go wrong.
3. It is crucial that members communicate frequently, especially in person.
4. No member should be overworked; work should be delegated between people.
5. Any important problems that arise should be addressed as soon as possible. Letting problems linger can make them worse.
6. Members should divide work based on their strengths and interests; this will make it more likely for them to succeed.
7. Extra electrical components should always be ordered.
8. When components arrive, they should be tested as early as possible to ensure they work. If not, replacements/alternativee should be ordered.
9. Members should agree on a minimum viable product if they try to be ambitious with their project. This works in conjunction with having a backup plan.
10. It is important to hold members accountable if they do not pull their weight in the project. This can be in the form of confronting them and making an improvement plan.

# Recommendations for Future Students

1. Students should brush up on their electrical circuit knowledge, as it may have been a semester or two since they worked heavily with complicated circuits.
2. Students should identify what they were good at in EGR 304 and either try to expand upon those skills or learn other skills to support what they’re good at.
3. Students should identify after EGR 304 if they are compatible with their team, as they will likely have the opportunity to work with the same people again.
4. Students should create space in their schedule to work with their team outside of class, and find an area to do so (probably Peralta lab)
5. Students should learn or have someone on their team that has experience in CAD, as it is an easy way to make their 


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
