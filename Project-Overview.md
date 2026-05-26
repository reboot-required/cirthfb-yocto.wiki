## Overview

**cirthfb** is a Linux framebuffer driver for the Waveshare 2.13" e-ink display HAT (V4), targeting the Raspberry Pi Zero 2W. The project implements a custom out-of-tree kernel module exposing a standard Linux framebuffer interface (`/dev/fb`), a userspace daemon reading system metrics, and a minimal Yocto image that loads everything automatically on boot.

### Motivation

Headless embedded systems give little visibility into their own state. cirthfb addresses this by implementing a custom Linux framebuffer driver for a low-power e-ink display, exposing live system metrics through the standard /dev/fb interface, packaged as a fully reproducible Yocto image for the Raspberry Pi Zero 2W.

**Goals:**
- Write a real Linux device driver using the SPI subsystem and framebuffer framework
- Package the driver and daemon as a custom Yocto layer (`meta-cirthfb`)
- Create a reproducible, flashable image where the display works out-of-the-box

![alt](https://github.com/reboot-required/cirthfb/blob/main/cirthfb_system_diagram.svg)

## Target Build System

The project uses **Yocto** (Poky, with `meta-raspberrypi`) as the primary build system.

## Hardware Platform

| Component | Details                            |
|-----------|------------------------------------|
| SBC       | Raspberry Pi Zero 2W               |
| Display   | Waveshare 2.13" e-ink HAT V4 (SPI) |

The Raspberry Pi Zero 2W is supported via the [`meta-raspberrypi`](https://git.yoctoproject.org/meta-raspberrypi) Yocto layer. Waveshare display documentation and reference schematics are available at [Waveshare Wiki — 2.13inch e-Paper HAT](https://www.waveshare.com/wiki/2.13inch_e-Paper_HAT).

Hardware is already available.

## Open Source Projects Used

- [Yocto Project / Poky](https://www.yoctoproject.org/): primary build system used to produce the final flashable image and manage all recipes and layers
- [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi): Yocto BSP layer providing Raspberry Pi Zero 2W machine configuration, kernel, and bootloader support
- [meta-openembedded](https://github.com/openembedded/meta-openembedded): collection of additional Yocto layers providing supplementary recipes required by meta-raspberrypi

Waveshare reference documentation or [Waveshare Git](https://github.com/waveshareteam/e-Paper) may be consulted for SPI initialization sequences but no external code will be included directly.

## Previously Discussed Course Content

The following topics covered in lectures and assignments will be applied in this project:

- **Yocto Basics**: Baseline build configuration.
- **Kernel Modules**: Out-of-tree kernel module compilation, integration, and target initialization sequences.
- **Makefiles**: Kbuild-compatible Makefile for out-of-tree module build.
- **Kernel Debugging**: inspection throughout driver development for validation and troubleshooting.

## New Content

The following topics go beyond what was covered in the course and are central to this project:

- **Linux SPI subsystem**: registering a `spi_driver`, implementing `probe`/`remove`, and performing SPI transfers to communicate with the e-ink display controller
- **Linux Framebuffer subsystem**: implementing `fb_ops` and registering an `fb_info` structure to expose `/dev/fb` to userspace
- **Device Tree Overlays**: authoring a `.dts` overlay to declare the SPI device and GPIO pins for the display HAT
- (**Yocto kernel module packaging**: writing a `.bb` recipe using the `kernel-module` bbclass to build, install and autoload `cirthfb.ko`)
- (**Yocto systemd service recipe**: packaging `cirthfbd` as a systemd service that starts automatically on boot)

## Shared Material

This project is developed exclusively for this course.

## Source Code Organization

Yocto repository (including `meta-cirthfb` layer) will be hosted at [`https://github.com/reboot-required/cirthfb-yocto`](https://github.com/reboot-required/cirthfb-yocto)

Kernel module (`cirthfb.ko`) and userspace daemon (`cirthfbd`) source will be hosted at [`https://github.com/reboot-required/cirthfb`](https://github.com/reboot-required/cirthfb)

## Group Overview (Single Project)

[reboot-required](https://github.com/reboot-required) (Developer)

## Schedule Pages

[Schedule wiki page](https://github.com/reboot-required/cirthfb-yocto/wiki/Schedule)

[Backlog view](https://github.com/users/reboot-required/projects/1/views/1)