Orange Pi 5 Portable Linux Tablet
Project Overview

This project started as an attempt to build a small, portable Linux tablet using an Orange Pi 5 and a touchscreen display.

The original goal was fairly simple:

Build a portable Linux computer that can function as a normal tablet while still giving me access to a full Linux environment, development tools, networking utilities, and eventually cybersecurity/pentesting tools.

Rather than buying an existing tablet and modifying it, I wanted to build the system myself. The project has also been a way to learn more about Linux, single-board computers, hardware interfaces, USB, power management, displays, and eventually embedded/hardware development.

The project is still a work in progress.

Hardware
Main Computer
Orange Pi 5
ARM-based single-board computer
Ubuntu Linux
microSD storage
HDMI output
USB peripherals
Wi-Fi/Bluetooth as available through the chosen hardware/configuration
Display
1024×600 touchscreen
HDMI for video
USB connection for touchscreen input
Separate power connection
Power

The project has gone through several different power configurations while testing the hardware.

The final working configuration uses:

A dedicated, sufficiently powerful power source for the Orange Pi
The touchscreen's dedicated power supply
A single USB connection between the touchscreen and Orange Pi for touch/data
HDMI between the Orange Pi and touchscreen
Initial Goal

The idea was to have something roughly between a traditional tablet and a small Linux workstation.

The target configuration is:

                  ┌─────────────────────┐
                  │    Touchscreen      │
                  │     1024×600        │
                  └─────────┬───────────┘
                            │
                         HDMI + USB
                            │
                            ▼
                  ┌─────────────────────┐
                  │    Orange Pi 5      │
                  │                     │
                  │       Ubuntu        │
                  │                     │
                  │  Development Tools  │
                  │  Linux Utilities    │
                  │  Networking Tools   │
                  │  Security Tools     │
                  └─────────────────────┘

The eventual goal is to have a usable touchscreen interface for portable use, while still being able to connect a Bluetooth keyboard and use the device more like a traditional Linux computer.
