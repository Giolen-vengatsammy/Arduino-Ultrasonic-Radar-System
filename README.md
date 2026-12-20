# Arduino-Based Ultrasonic Radar System

## Project Overview

This project demonstrates the implementation of an Arduino-based ultrasonic object detection system with real-time radar visualisation using Processing.

The system integrates an Arduino Uno R3 microcontroller, an ultrasonic distance sensor and a servo motor to detect nearby objects and visually represent their distance and angular position through a computer-based graphical interface.

This project was completed as part of my personal robotics and embedded systems portfolio to develop practical experience in electronics, programming, automation and hardware-software integration.

## Project Demonstration

[Watch the project demonstration video](https://youtu.be/FNGDezR724k) 

## Project Image

### Hardware Setup

![Hardware Setup](IMG_5195.JPG)
![Hardware Setup](IMG_5187.JPG)

### Connections 
![Connections Setup](IMG_5487.JPG)


## Project Objectives

- Implement a functional ultrasonic object detection system.
- Integrate sensors and actuators with an Arduino microcontroller.
- Establish serial communication between Arduino and Processing.
- Visualise distance and angular position measurements in real time.
- Develop practical circuit assembly, testing and troubleshooting skills.

## Key Features

- Automated servo-controlled ultrasonic scanning.
- Scanning range between 15° and 165°.
- Real-time object distance measurement.
- Graphical radar-style visualisation.
- Visual highlighting of detected objects.
- Real-time angular position and distance display.
- USB serial communication between hardware and software.

## Hardware Components

| Component | Quantity |
|---|---:|
| Arduino Uno R3-compatible microcontroller | 1 |
| Ultrasonic distance sensor | 1 |
| SG90 servo motor | 1 |
| Breadboard | 1 |
| Jumper wires | As required |
| USB cable | 1 |

## Software and Technologies

| Technology | Application |
|---|---|
| Arduino IDE | Microcontroller programming |
| C/C++ | Embedded system control |
| Processing IDE | Graphical radar interface |
| Java-based Processing | Real-time data visualisation |
| Serial communication | Hardware-software data transmission |
| Servo library | Servo motor control |

## Technical Specifications

| Parameter | Value |
|---|---|
| Microcontroller | Arduino Uno R3 |
| Scanning range | 15°–165° |
| Total scanning angle | 150° |
| Angular increment | 1° |
| Servo delay per step | 30 ms |
| Object visualisation range | Below 40 cm |
| Serial communication speed | 9600 baud |
| Interface resolution | 1200 × 700 pixels |

## Pin Configuration

| Component signal | Arduino pin |
|---|---|
| Ultrasonic sensor Trigger | D10 |
| Ultrasonic sensor Echo | D11 |
| Servo motor signal | D12 |

## System Operation

The Arduino controls the servo motor, allowing the ultrasonic sensor to scan between 15° and 165°.

At each angular position, the ultrasonic sensor emits a sound pulse and measures the time taken for the reflected signal to return.

The Arduino calculates the distance of the detected object using the speed of sound and transmits the angular position and distance measurements to the computer through serial communication.

Processing receives and interprets the transmitted measurements and generates a graphical radar-style interface.

A moving green line represents the current scanning position, while red indicators represent detected objects within the configured visualisation range.

## Serial Communication

The Arduino transmits data using the following format:

`angle,distance.`

For example:

`90,25.`

This represents an angular position of 90 degrees and a measured distance of 25 centimetres.

The comma separates the two measurements, while the full stop indicates the end of the data transmission.

## Repository Structure

- Arduino — Microcontroller source code.
- Processing — Graphical interface source code.
- Images — Photographs of the completed project.
- Videos — Project demonstration.
- README.md — Technical project documentation.

## Installation and Execution

1. Obtain the Arduino and Processing sketches from this repository or the original tutorial source.
2. Assemble the hardware according to the pin configuration.
3. Open the Arduino sketch using Arduino IDE.
4. Select the appropriate Arduino board and serial port.
5. Upload the Arduino program to the microcontroller.
6. Open the radar visualisation sketch using Processing.
7. Update the serial port configuration to match the connected Arduino. The original implementation uses COM5.
8. Close the Arduino Serial Monitor before launching Processing.
9. Run the Processing application to launch the radar interface.

## Testing and Validation

The physical prototype was assembled and operated to demonstrate servo-controlled scanning, ultrasonic distance measurement and real-time radar visualisation.

Photographs and video demonstrations provide evidence of the completed system operating successfully.

## Technical Skills Demonstrated

- Embedded systems implementation
- Microcontroller programming
- Electronic circuit assembly
- Sensor and actuator integration
- Servo motor control
- Serial data communication
- Real-time graphical visualisation
- Hardware-software integration
- Functional testing and troubleshooting
- Technical project documentation

## Future Improvements

- Implement sensor calibration and distance accuracy testing.
- Introduce adjustable scanning speeds.
- Improve serial communication error handling.
- Implement configurable detection ranges.
- Develop a custom Python-based graphical interface.
- Introduce historical sensor data logging.
- Design a dedicated enclosure for the hardware components.

## Acknowledgements

This project was implemented by following an Arduino ultrasonic radar tutorial. Credit for the original project concept, design and reference source code belongs to the respective original creators.

Original YouTube tutorial: [https://www.youtube.com/watch?v=xngpwyQKnRw&t=1s]

The hardware assembly, system implementation, functional demonstration and project documentation were completed as part of my personal robotics portfolio.

## Project Status

Completed — December 2026.

