# Hexapod Robot — Atalanta

A six-legged robotics demo built for WECE Engineering Open House, combining a Flutter mobile control app, wireless robot communication, Arduino-based control logic, servo-driven locomotion, sensor feedback, and 3D-printed mechanical design.

## Overview

Atalanta is a space-themed hexapod robot designed to demonstrate hardware/software integration through a mobile control interface and a six-leg motion platform. The mobile app gives users an interface for movement commands, camera view, sensor pages, and preprogrammed routines such as **Wave**, **Climb**, and **Dance**.

The robot system connects app-level commands to physical motion through an Arduino-based controller, servo driver, distance sensing, and a 3D-printed chassis.

## My Role

I contributed mainly to the hardware and motor-control side of the project. My work included wiring and helping integrate the robot hardware, supporting the Arduino-based control system, optimizing motor logic for movement routines, and helping connect app commands to real robot behavior.

## Project Gallery

### System Architecture

The mobile app sends user commands through the wireless communication layer to the Arduino controller. The controller coordinates the PCA9685 servo driver, distance sensing, and servo motor outputs that actuate the six-leg chassis.

<p align="center">
  <img src="docs/assets/system-architecture.png" alt="Hexapod robot system architecture diagram" width="600" />
</p>

### Mobile Control App

The Flutter app uses a purple space-themed interface for robot interaction. The home screen includes routine buttons such as **Wave**, **Climb**, and **Dance**, while the camera page is designed around a robot-perspective view and movement controls.

<p align="center">
  <img src="docs/assets/mobile-app-home.png" alt="Atalanta mobile app home screen" width="220" />
  &nbsp;&nbsp;&nbsp;
  <img src="docs/assets/mobile-app-camera.png" alt="Atalanta mobile app camera view" width="220" />
</p>

### Hardware Wiring

The hardware wiring connects the Arduino Mega, distance sensor, and PCA9685 servo driver. The servo driver expands the available PWM outputs so multiple servo channels can be coordinated for the six-leg motion system.

<p align="center">
  <img src="docs/assets/wiring-diagram.png" alt="Arduino Mega, distance sensor, and PCA9685 servo driver wiring diagram" width="600" />
</p>

### CAD and 3D-Printed Body Design

The hexapod body and leg assembly were designed for 3D printing. The mechanical design supports the body, internal electronics, and repeated leg actuation during demo routines.

<p align="center">
  <img src="docs/assets/cad-design.png" alt="Hexapod CAD design and leg assembly" width="600" />
</p>

## Tech Stack

| Area | Tools |
| --- | --- |
| Mobile App | Flutter, Dart, Android Studio |
| Hardware Control | Arduino, Arduino IDE, servo-control logic |
| Communication | Bluetooth / wireless command interface |
| Motion System | PCA9685 servo driver, servo motors, gait coordination |
| Sensing | Ultrasonic / distance sensor feedback |
| Mechanical Design | CAD, Fusion 360, 3D printing assets |

## Features

- Flutter mobile app with Home, Camera View, Info, Sensor Data, and Help pages
- Manual and preprogrammed movement routines, including Wave, Climb, and Dance
- Wireless command flow from app interface to robot controller
- Arduino-based control logic for coordinated gait movement
- Multi-servo leg actuation using a PCA9685 servo driver
- Distance sensing for obstacle-aware and reactive robot behavior
- 3D-printed hexapod chassis and leg assembly

## Hardware / Control Logic

Atalanta’s hardware system combines a 3D-printed hexapod body with an Arduino-based control system. The control logic reads sensor feedback and translates app commands into coordinated motion routines. Each leg is designed around multiple servo-driven joints, allowing the robot to imitate coxa, femur, and tibia-style limb movement.

The control pipeline is:

```txt
Mobile App Command
        ↓
Wireless Communication
        ↓
Arduino Controller
        ↓
PCA9685 Servo Driver
        ↓
Servo Motors + Hexapod Leg Assembly
```

## Repository Structure

```txt
.
├── README.md
├── docs/
│   ├── assets/
│   │   ├── system-architecture.png
│   │   ├── mobile-app-home.png
│   │   ├── mobile-app-camera.png
│   │   ├── wiring-diagram.png
│   │   ├── cad-design.png
│   │   └── eoh-poster.png
│   └── wece_eoh_poster.pdf
├── GCodeFor3DPrinting/          # 3D-printing files for body and leg parts
├── Hexapod_code/                # Hardware-control workspace files
└── wece_hexapod_app/            # Flutter mobile app
    ├── lib/                     # App pages, Bluetooth handling, UI components
    ├── images/                  # App image assets
    ├── android/                 # Android project files
    └── ios/                     # iOS project files
```

## Local Setup

### Flutter App

```bash
cd wece_hexapod_app
flutter pub get
flutter run
```

### 3D Printing Files

The `GCodeFor3DPrinting/` folder contains body and leg print files used for the physical robot build.
