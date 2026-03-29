# Project Overview

## Overview (Goals and Motivation)

This project implements an Embedded Linux Telemetry Monitoring System using simulated sensor data. The system generates telemetry values such as temperature, voltage, and current, logs the data to a file, and streams it to a client via a TCP socket for real-time monitoring in a terminal.

The motivation for this project is to demonstrate a complete embedded Linux system integrating user-space applications, networking, and system-level design. The project simulates a real-world monitoring system without requiring physical sensors or a graphical interface.

---

## System Diagram
<img width="320" height="365" alt="Final_Prop_AESD" src="https://github.com/user-attachments/assets/cafd0f72-08e6-4a7f-b854-2c3d92ba5f78" />

---

## Target Build System

Buildroot will be used to generate the embedded Linux system.

---

## Hardware Platform

The project will run on:

- QEMU (qemuarm64)

This platform is supported by Buildroot and does not require physical hardware since telemetry data is simulated.

---

## Open Source Projects Used

No additional open source projects will be used beyond:

- Buildroot base system
- Standard Linux libraries (pthreads, sockets, file I/O)

---

## Previously Discussed Content

This project will use concepts from previous assignments:

- aesdsocket (TCP server design)
- multithreading (pthread usage)
- file I/O (logging telemetry)
- Buildroot integration
- synchronization (mutexes)

---

## New Content

This project introduces:

- simulated telemetry data generation
- real-time data streaming over TCP
- multi-client handling
- continuous logging system
- configurable telemetry parameters

---

## Shared Material

This project is not shared with another course.

---

## Source Code Organization

All code will be stored in this repository:

- Buildroot integration
- telemetry generator
- TCP server
- logging system

Repository link:
[PASTE YOUR REPO LINK HERE]

No additional repositories are required.

---

## Group Overview

This is an individual project.

---

## Schedule Page

[ADD LINK TO SCHEDULE PAGE HERE]