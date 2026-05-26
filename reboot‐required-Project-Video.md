# Overview

This page provides an overview of reboot-required's contribution to the AESD Final Project.

## Google Drive Video Link
[cirthfb-yocto Demo Video](https://drive.google.com/file/d/12LDXfjjVU_UpYzNIlY83_c1R81iYV6Xt/view?usp=sharing)

The video demonstrates:

- Boot of the Yocto image on the Raspberry Pi Zero 2W and the e-ink display updating automatically
- The `cirthfb.ko` kernel module: SPI framebuffer driver for the Waveshare 2.13" EPD2in13V4, registered as `/dev/fb1`
- The `cirthfbd` userspace daemon: reads CPU%, RAM%, temperature, and uptime from `/proc` and renders them to the display every 30 seconds
- The `meta-cirthfb` Yocto layer: out-of-tree kernel module recipe, Device Tree overlay, systemd service, and image recipe producing a flashable image

### Challenges

My most difficult challenges when implementing this project were:

- `ioctl(FBIO_WAITFORVSYNC)` is a no-op in Linux 6.x: it routes through `fb_ioctl` instead of `fb_sync`, so the display never updated; fixed by using `pwrite()` which routes through `cirthfb_write` -> `cirthfb_flush` and handles ARM cache coherency via `copy_from_user`
- Linux GPIO numbering on the Pi Zero 2W under Scarthgap uses a gpiochip base offset of 512, so BCM pin 25 is Linux GPIO 537; using BCM numbers directly caused `gpio_request` to claim the wrong pins silently
- The framebuffer is landscape (250×122) but the EPD RAM is portrait (122×250); every flush requires a pixel-by-pixel 90° CW coordinate rotation before the SPI transfer

### Lessons Learned

The most important topics I learned from this project were:

- The Linux SPI subsystem driver model: `module_spi_driver()`, `spi_driver.probe/remove`, and `spi_write()` for command/data transfers
- The Linux framebuffer subsystem: `fb_ops`, `register_framebuffer`, and how userspace writes route from `fb_sys_write` through a driver's `fb_write` implementation
- Device Tree overlay authoring for SPI peripherals and how `compatible` strings connect hardware descriptions to kernel drivers
- Yocto `inherit module` for cross-compiling out-of-tree kernel modules and `inherit systemd` for packaging a daemon with automatic startup
- `devm_` resource management in kernel drivers: managed allocations are released automatically on probe failure or device removal, eliminating manual unwind code
