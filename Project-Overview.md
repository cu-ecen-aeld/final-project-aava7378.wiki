# Project Overview

## Overview

This project implements an Embedded Linux Fan Control and Telemetry Monitoring System using an STM32F103RB microcontroller and a Raspberry Pi 4. The STM32 reads a potentiometer input using its ADC and uses this input to control a PWM signal that drives a fan. The STM32 also transmits telemetry data—including system voltage, potentiometer voltage, potentiometer percentage, and PWM duty cycle—to the Raspberry Pi 4, where the data is received, logged, and displayed on a live plot for real-time monitoring.

The motivation for this project is to demonstrate a complete embedded control and telemetry pipeline integrating microcontroller-based sensing and control with an embedded Linux monitoring platform. The project combines hardware interfacing, real-time data communication, control systems (PWM-based actuation), logging, and live visualization in a practical embedded system.

---

## System Diagram
<img width="486" height="371" alt="AESLD_Final_proj_block_diagram" src="https://github.com/user-attachments/assets/239417e4-db1e-4e90-b9ed-0056cc6b5f07" />


---

## Target Build System

Buildroot will be used to generate the embedded Linux system.

---

## Hardware Platform

The project will use the following hardware platforms:

- **STM32F103RB** microcontroller board for voltage and current telemetry acquisition
- **Raspberry Pi 4** as the embedded Linux host platform for telemetry logging and live plotting

The Raspberry Pi 4 will run the main embedded Linux application. The STM32F103RB will act as the telemetry source and communicate with the Raspberry Pi 4 over UART.

---

## Open Source Projects Used

The project is expected to use the following open source components:

- Buildroot base system
- Standard Linux libraries for sockets, threading, and file I/O
- Python plotting libraries on the Raspberry Pi 4 for live telemetry visualization

---

## Previously Discussed Content

This project will reuse concepts and implementation approaches from several previous assignments:

- **Assignment 4 (Buildroot Environment Bringup)**  
  Buildroot concepts will be used for configuring the embedded Linux environment on the Raspberry Pi 4.

- **Assignment 5 (Native and Embedded Socket Server)**  
  Communication and server design concepts from `aesdsocket` will influence telemetry reception and transport design.

- **Assignment 6 (Socket Server Threading Support)**  
  Multithreading will be used for telemetry reception, logging, and live plotting support.

- **Assignment 7 (Circular Buffer Implementation)**  
  Circular buffer concepts may be used to store recent telemetry samples for plotting and logging.

- **Assignment 8 (Char Driver and Multithreading)**  
  Synchronization and structured data handling concepts will support safe access to telemetry data.

- **Assignment 9 (Advanced Char Driver Operations)**  
  Advanced interface ideas such as runtime configuration may influence how telemetry parameters are adjusted.

---

## New Content

This project introduces:

- STM32-based voltage and current telemetry acquisition
- Serial communication between a microcontroller and embedded Linux host
- Live plotting of telemetry data on the Raspberry Pi 4
- Integration of hardware data acquisition with embedded Linux monitoring
- Real-time telemetry logging and display

---

## Shared Material

This project is not shared with another course, but similar ideas to my Capstone class where telemetry is gathered and displayed in a live plot.

---

## Source Code Organization

All code will be stored in this repository:

- Raspberry Pi 4 embedded Linux application
- telemetry reception and logging code
- live plotting application
- Buildroot integration files
- project documentation and wiki pages

STM32 firmware used for telemetry transmission may also be referenced from this repository or linked separately if needed.

Repository link:
https://github.com/cu-ecen-aeld/final-project-aava7378

No additional repositories are currently required.

---

## Group Overview

This is an individual project.

---

## Schedule Page

https://github.com/cu-ecen-aeld/final-project-aava7378/wiki/Schedule

---

## Demo Video

Demo Video description page: https://github.com/cu-ecen-aeld/final-project-aava7378/wiki/Aaron-Van-Final-Project-Video

Google Drive Link: https://drive.google.com/file/d/1tylzXQFd-dwpCpEQ25rD6ITRBaWueWDF/view?usp=sharing