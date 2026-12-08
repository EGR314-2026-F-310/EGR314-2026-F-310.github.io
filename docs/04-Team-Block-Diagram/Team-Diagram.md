---
Block Diagram, Protocol, and Message Structure
---

There are a total of four subsystems that each team member is responsible for. Alessandro will be addressing the sensing technologies at the front of the deliverable, which include a camera and IR emitter/receiver setup. Gael will be responsible for developing the steering mechanisms fixed to the sides of the deliverable. Enzo's subsystem will consist of the motor to the drive the active wheel near the front of the device, as well as a motor control board that will send out the signal of distance traveled to the ESP32C6. Julian will be responsible for handling power distribution for the entire device, including connection, regulation and supply, as well as connection between the sensors and microcontroller.

## Methodology

Our block diagram began with dividing the ports of the esp32 between the components we selected on DigiKey. We began by allocating ports to the camera, since it needed the most amount of ports. Then came the servos, IR emitter and transceiver, and the motor. These components didn’t need any specific ports on the esp32, so we just allocated them to whatever ports were available. Having all these components selected and supported on the esp32 allowed our project to meet the requirements we set for it.

## Functionality

We designed communication sequence diagrams for each of the subsystems in our project. Detailing what information would be sent to and from the components of the subsystem and the esp32. We also included any external communication there would be, whether that was to a physical controller or a computer.

## Decision Process

We decided to keep the information sent to the user at a minimum, so as to simplify the work we needed to do and not overwhelm the user. Thus, the only critical information we chose to display was the live camera feed and information from the IR receiver.

![Block Diagram](314BlockDiagram-1.png)
