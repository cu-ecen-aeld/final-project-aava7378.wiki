## Overview

This page provides an overview of Aaron Van's contribution to the AESD Final Project.

My work focused on developing an **Embedded Linux Telemetry Acquisition and Live Monitoring System** using an STM32 microcontroller and a Raspberry Pi 4 running Buildroot.

Key contributions include:
- Implementing telemetry acquisition on the STM32 for temperature, voltage, and current
- Designing UART communication between the STM32 and Raspberry Pi
- Parsing telemetry data and converting it into JSON format
- Integrating a Buildroot-based Linux system on the Raspberry Pi
- Enabling real-time telemetry visualization through a web-based UI

## Video Outline

video link

The video demonstrates:

- **System Overview**
  - High-level architecture: STM32 -> UART -> Raspberry Pi -> Web UI
  - Explanation of data flow and system components
  - Summary of the parts of the project I was responsible for

- **STM32 Telemetry Implementation**
  - Acquisition of telemetry values including voltage and pwm duty cycle percentage, 
  - Formatting telemetry into structured UART output for downstream processing

- **Raspberry Pi and Buildroot Integration**
  - Buildroot system setup and custom package integration
  - Serial communication and telemetry reception on the Raspberry Pi
  - Parsing the incoming telemetry stream into structured application data

- **JSON Formatting and Web UI**
  - Converting parsed telemetry into JSON format
  - Sending telemetry data to the web interface
  - Live visualization of telemetry 

- **End-to-End System Demonstration**
  - Real-time data flow from STM32 firmware to Raspberry Pi to web UI
  - Verification that telemetry is received, parsed, and displayed correctly
  - Demonstration of complete system operation

## Challenges

My most difficult challenges when implementing this project were:

- **JSON Telemetry Formatting**
  - One major challenge was spending more time than expected getting the telemetry into the correct JSON format for the web UI.
  - Small mismatches between firmware output, Python parsing logic, and frontend expectations caused display and parsing issues.
  - This required debugging across multiple layers of the system rather than in just one location.

- **Building Buildroot Directly on the Target**
  - A major mistake I made was building Buildroot directly on the Raspberry Pi instead of maintaining the full Buildroot environment separately from the target.
  - Because of that, when the SD card image was replaced, the complete Buildroot setup was lost.
  - I had only pushed my custom packages and project-specific changes to GitHub, not the full environment needed for another person to reproduce the build.
  - This made replication and long-term project preservation much more difficult than it should have been.

- **Time Management**
  - Another challenge was balancing this project with other classes and deadlines.
  - Since this project involved embedded firmware, Linux integration, serial communication, parsing, and UI work, integration and debugging often took longer than planned.
  - Managing time across all of those areas was difficult, especially during final integration.

## Lessons Learned

The most important topics I learned from this project were:

- **Reproducible Build Systems Are Critical**
  - The most important lesson I learned is that I should not have built Buildroot only on the target Raspberry Pi.
  - A better approach would have been to maintain the full Buildroot environment separately, version control the important configuration files, and make the build reproducible on another machine.
  - If I had done that, I could have cloned the Buildroot environment again, rebuilt it, and deployed it alongside Raspberry Pi OS or another setup without losing the full system after re-imaging the SD card.
  - Because I only saved my custom packages and not the complete build environment, someone else cannot fully reproduce my build from the repository alone.
  - In future projects, I would keep the full Buildroot configuration, external tree, and build instructions under version control so the system can be recreated from scratch.

- **Data Interface Consistency Matters**
  - Another lesson learned was the importance of keeping a consistent interface between firmware output, parser logic, and the web UI.
  - Even small differences in field ordering, names, or units can break the full telemetry pipeline.
  - Defining the data format clearly early in development would have reduced debugging time.

- **System Integration Is Often Harder Than Individual Development**
  - Many of the individual components worked correctly on their own, but integrating them together was the most difficult part of the project.
  - End-to-end validation exposed problems that were not obvious when testing firmware, parsing, or visualization separately.
  - This reinforced the importance of testing the complete system regularly during development rather than waiting until the end.

- **Debugging Visibility Is Extremely Valuable**
  - Logging raw serial data, checking parsed values, and validating data before sending it to the UI were all very important for debugging.
  - Having multiple ways to inspect system behavior made it easier to isolate issues and confirm where failures were occurring.