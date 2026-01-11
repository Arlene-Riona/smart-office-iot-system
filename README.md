# Smart Office Integrated IoT System (Edge–Cloud Architecture)

This repository contains a simulated Internet of Things (IoT) system that connects two smart office locations using a hybrid edge-to-cloud architecture. The project demonstrates multi-site IoT device integration, automation, and cloud-based monitoring using Cisco Packet Tracer.

## Project Overview

The system consists of:
- **Main Smart Office (City A)** – locally managed IoT devices connected via a wireless router
- **Branch Smart Office (City B)** – remotely managed devices connected through a home gateway
- **IoT Cloud Server** – centralized registration, monitoring, and automation control

Both locations are connected through cloud infrastructure, allowing centralized monitoring, automation, and remote control of devices.

## Key Features

- Multi-location IoT system simulation (City A & City B)
- Hybrid **edge-to-cloud** architecture
- Device registration via IoT Cloud Server
- Automation rules triggered by sensor events
- Remote device monitoring using tablets and smartphones
- End-to-end communication validation using PDU simulation
- OSI layer inspection for packet-level analysis

## System Components

### Main Smart Office (City A)
- IoT devices including motion detectors, lights, thermostat, fan, smoke detector, cameras, door locks, and sensors
- Wireless router connected to the internet via cable modem
- Local tablet dashboard for device control

### Branch Smart Office (City B)
- IoT devices including motion detectors, trip sensors, lights, fan, webcam, and alarms
- Home gateway connected to the IoT Cloud Server
- Remote tablet and smartphone access via cloud connectivity

### IoT Cloud Server
- Central device registration
- Automation rule configuration
- Data monitoring and access authentication

## Automation Rules

Example automation logic implemented:
- If a motion detector or trip sensor is triggered → lights and camera turn ON
- If no motion is detected → lights and camera turn OFF

These rules are configured and managed through the IoT Cloud Registration Server.

## How to Run the Project

1. Open **Cisco Packet Tracer**
2. Load the `.pkt` file from the `packet-tracer/` directory
3. Switch to **Simulation Mode**
4. Test device automation and PDU communication
5. Inspect OSI layers to verify end-to-end routing

## Technologies Used

- Cisco Packet Tracer
- IoT Cloud Server
- Wireless Routers & Home Gateways
- IoT Sensors & Actuators
- Edge-to-Cloud Architecture Concepts

## Academic Context

This project was completed as part of an **Internet of Things coursework** and focuses on system design, cloud integration, automation logic, and network-level communication analysis.

## Author

**Arlene Riona Devasahayarajan**  
Data Science & AI Student  
University of Doha for Science and Technology  

GitHub: https://github.com/Arlene-Riona


