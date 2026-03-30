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

This project will reuse concepts and implementation approaches from several previous assignments:

- Assignment 5 (Socket Server)
The TCP telemetry server will be based on the socket programming concepts implemented in aesdsocket, including connection handling and data transmission.
- Assignment 6 (Threading Support)
Multithreading will be used to handle telemetry generation, logging, and client communication concurrently, similar to the threaded socket server implementation.
- Assignment 7 (Circular Buffer)
A circular buffer will be used to store telemetry data efficiently, allowing safe access between threads and supporting continuous streaming.
- Assignment 8 (Character Driver + Multithreading)
Concepts from the character driver and synchronization will influence how telemetry data is structured and accessed, especially if extended to a device-style interface.
- Assignment 9 (Advanced Char Driver Operations)
Advanced operations such as ioctl-style configuration may be implemented to allow dynamic control of telemetry parameters.
- Assignment 4 (Buildroot Environment)
Buildroot will be used to build and deploy the embedded Linux system and integrate the telemetry application.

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
https://github.com/cu-ecen-aeld/final-project-aava7378

No additional repositories are required.

---

## Group Overview

This is an individual project.

---

## Schedule Page

https://github.com/cu-ecen-aeld/final-project-aava7378/wiki/Schedule