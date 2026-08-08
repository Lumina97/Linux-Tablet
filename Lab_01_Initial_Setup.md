# Lab 01 — Initial Setup: Orange Pi 5 Portable Linux Tablet

## Project Overview

This project started as an attempt to build a small, portable Linux tablet using an Orange Pi 5 and a touchscreen display.

The original goal was fairly simple:

> Build a portable Linux computer that can function as a normal tablet while still giving me access to a full Linux environment, development tools, networking utilities, and eventually cybersecurity/pentesting tools.

Rather than buying an existing tablet and modifying it, I wanted to build the system myself. The project has also been a way to learn more about Linux, single-board computers, hardware interfaces, USB, power management, displays, and eventually embedded/hardware development.

The project is still a work in progress.

---

## Hardware

### Main Computer

* Orange Pi 5
* ARM-based single-board computer
* Ubuntu Linux
* microSD storage
* HDMI output
* USB peripherals

### Display

* 1024×600 touchscreen
* HDMI for video
* Two USB ports for touchscreen connectivity

### Power

The Orange Pi requires a sufficiently powerful power source to operate reliably with the touchscreen and connected peripherals.

During initial testing, the available power source was not sufficient, which became the source of several seemingly unrelated problems.

---

## Initial Goal

The idea was to have something roughly between a traditional tablet and a small Linux workstation.

The target configuration is:

```text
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
```

The eventual goal is to have a usable touchscreen interface for portable use, while still being able to connect a Bluetooth keyboard and use the device more like a traditional Linux computer.

---

## The First Major Problem: Power

One of the first problems I encountered was that the Orange Pi would sometimes boot normally and sometimes enter a boot loop.

The symptom was:

```text
Orange Pi logo
       ↓
Loading circle
       ↓
~1 second
       ↓
Reboot
       ↓
Repeat
```

At first, this looked like it could be an operating-system or storage problem.

The usual suspects included:

* Corrupted Linux installation
* Bootloader problems
* SD card problems
* Kernel problems
* USB hardware
* Hardware failure

I disconnected the peripherals and even completely removed power for several minutes.

Nothing appeared to fix it.

Eventually, I connected the Orange Pi to a power bank, at which point the system booted normally.

This established that the board itself wasn't necessarily the problem. The system simply wasn't receiving enough power from the original setup.

The increased power demand from the Orange Pi and attached touchscreen was enough to cause the board to become unstable during boot.

This was the first major lesson from the build:

> Power problems can present themselves as software or operating-system problems.

---

## The Touchscreen Problem

Once the Orange Pi was booting again, the next problem was that the touchscreen's touch input no longer appeared to be working.

The display itself worked correctly through HDMI.

Ubuntu was able to initialize the display at:

```text
1024×600 @ 60 Hz
```

However, touch input was not being detected.

The first thing I checked was whether Linux could see the touchscreen as a USB device:

```bash
lsusb
```

The output showed the Orange Pi's USB root hubs but no touchscreen device.

I also checked:

```bash
ls /dev/input/
```

which showed several input devices:

```text
event0
event1
event2
event3
event4
event5
```

However, these devices alone did not prove that the touchscreen controller was being detected.

I then checked the kernel messages:

```bash
dmesg | tail -50
```

The output contained HDMI/display-related messages, including EDID and I2C errors, but there were no corresponding messages indicating that a touchscreen USB device had been connected.

At this point, I wanted to determine whether the problem was with the Orange Pi's USB subsystem or specifically with the touchscreen.

I connected a normal USB mouse receiver.

The Orange Pi detected it normally.

This established that the Orange Pi's USB ports and Linux USB subsystem were functioning correctly. The problem was specifically related to the touchscreen's USB connection.

---

## The USB Power Problem

The most confusing part of the troubleshooting process came from the touchscreen's two USB ports.

Both USB ports are intended for the touchscreen connection.

Originally, I had been using one USB connection from the touchscreen to a power bank because the Orange Pi's original power source wasn't providing enough power for the complete setup.

That configuration actually worked for quite a while.

The basic arrangement was:

```text
Power bank
    │
    ▼
Touchscreen
    │
    └──── USB ────► Orange Pi 5
                         │
                         └──── HDMI ────► Touchscreen
```

The problem was that the Orange Pi itself wasn't receiving enough power.

When I returned to the project and started testing the touchscreen again, I discovered something particularly strange: the Orange Pi could actually remain powered through the touchscreen's USB connection even after disconnecting the Pi's intended power source.

In other words, power was being **backfed through the touchscreen's USB connection**.

At first, I thought the solution was to connect both USB cables from the touchscreen to the Orange Pi while providing the Pi with its own dedicated power supply.

That solved the original power problem, but created another confusing situation.

The Pi now had enough power to operate properly, but the additional USB connection created another power path through the touchscreen.

Instead of simply giving Linux another data connection to the touchscreen, the USB connections were also participating in power delivery.

The result was extremely confusing:

* The Pi would previously crash when the setup didn't have enough power.
* The touchscreen could partially power the Pi through USB.
* Adding the proper Pi power supply fixed the original power problem.
* Adding the second touchscreen USB cable introduced another power path.
* The touchscreen would display video, but its touch interface was no longer being detected by Linux.

This was particularly confusing because the hardware had previously worked.

---

## The Final Solution

The actual solution was much simpler:

**Give the Orange Pi enough power in the first place, and use only one USB connection from the touchscreen.**

The Orange Pi's dedicated power supply provides enough power to run the board and the attached touchscreen without the Pi entering a brownout/reboot condition.

The final setup is:

```text
                 ┌─────────────────┐
                 │   Touchscreen   │
                 │                 │
                 │ USB ────────────┼────────► Orange Pi 5
                 │                 │
                 └────── HDMI ─────┼────────► Orange Pi 5
                                   │
                                   ▼
                            Orange Pi 5
                                   ▲
                                   │
                         Dedicated Pi
                         power supply
```

Only **one of the touchscreen's USB ports is being used**.

The second USB port is currently unnecessary.

The important part is that the Orange Pi is receiving adequate power from its own dedicated power supply rather than relying on USB power coming through the touchscreen.

With the correct power source and simplified USB configuration, the system is able to boot normally and the touchscreen setup is stable.

---

## What Actually Went Wrong

Looking back, there were really **two separate problems** that got tangled together.

### Problem 1 — Insufficient power

The original power source wasn't providing enough power for the Orange Pi and touchscreen setup.

Symptoms:

```text
Orange Pi logo
       ↓
Loading animation
       ↓
System begins loading
       ↓
Power demand increases
       ↓
Pi resets
       ↓
Boot loop
```

Switching the Pi to a sufficiently powerful dedicated power supply fixed this.

### Problem 2 — Unnecessary second USB connection

Once the Pi had enough power, I tried connecting both USB ports from the touchscreen to the Pi.

That introduced an additional power path through USB and caused the touchscreen's USB behavior to become confusing.

Removing the unnecessary second USB cable solved the issue.

---

## Final Lesson

The problem wasn't a missing driver.

It wasn't a broken Ubuntu installation.

It wasn't a dead touchscreen.

It wasn't a dead Orange Pi.

It was ultimately a **power and USB configuration problem**.

The solution was simply:

> **Give the Pi enough power and don't add unnecessary USB connections.**

This was one of the first major troubleshooting lessons of the project. It reinforced the importance of starting with the physical layer when debugging hardware instead of immediately assuming that the operating system or software is responsible.

The system is now in a stable state and ready for the next phase of the project: configuring the Linux environment, installing development tools, setting up Neovim, and eventually building a more usable tablet interface.
