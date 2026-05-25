This page is a template for final project related scheduling tasks

## Status Icons

<p>Please use these status icons for the status column:</p>
<p>❌ Not started (Issue should include DoD)</p>
<p>✔️ Complete (Issue should contain detail about implementation, DoD in description should be up to date)</p>
<p>➕ In Progress (Issue have up to date DoD, should contain detail about status)</p>
<p>🔴 Blocked (Issue should include DoD and contain link to blocker)</p>

## Project Backlog
Target Milestone | Status | Owner | Issue Link
-- | -- | -- | --
Sprint 1 | ✔️ | reboot-required | [Hardware Setup & Yocto Base Image](https://github.com/reboot-required/cirthfb-yocto/issues/1)
Sprint 1 | ✔️ | reboot-required | [Kernel Module Skeleton](https://github.com/reboot-required/cirthfb-yocto/issues/2)
Sprint 1 | ✔️ | reboot-required | [SPI Communication](https://github.com/reboot-required/cirthfb/issues/1)
Sprint 1 | ✔️ | reboot-required | [Static Bitmap Rendering](https://github.com/reboot-required/cirthfb/issues/2)
Sprint 1 | ✔️ | reboot-required | [Kernel Debugging & Validation](https://github.com/reboot-required/cirthfb/issues/3)
Sprint 2 | ✔️ | reboot-required | [Framebuffer Subsystem Integration](https://github.com/reboot-required/cirthfb/issues/4)
Sprint 2 | ✔️ | reboot-required | [Device Tree Overlay](https://github.com/reboot-required/cirthfb-yocto/issues/11)
Sprint 2 | ✔️ | reboot-required | [Userspace Daemon cirthfbd](https://github.com/reboot-required/cirthfb/issues/5)
Sprint 2 | ✔️ | reboot-required | [Out-of-Tree Module Structure Cleanup](https://github.com/reboot-required/cirthfb-yocto/issues/3)
Sprint 3 | ✔️ | reboot-required | [Text Rendering](https://github.com/reboot-required/cirthfb/issues/6)
Sprint 3 | ✔️ | reboot-required | [Yocto Environment Setup](https://github.com/reboot-required/cirthfb-yocto/issues/4)
Sprint 3 | ✔️ | reboot-required | [meta-cirthfb Layer](https://github.com/reboot-required/cirthfb-yocto/issues/5)
Sprint 3 | ✔️ | reboot-required | [Kernel Module Recipe](https://github.com/reboot-required/cirthfb-yocto/issues/6)
Sprint 3 | ✔️ | reboot-required | [Device Tree Overlay Recipe](https://github.com/reboot-required/cirthfb-yocto/issues/7)
Sprint 3 | ✔️ | reboot-required | [Systemd Service Recipe](https://github.com/reboot-required/cirthfb-yocto/issues/8)
Sprint 3 | ✔️ | reboot-required | [Image Recipe & End-to-End Test](https://github.com/reboot-required/cirthfb-yocto/issues/9)
Sprint 3 | ✔️ | reboot-required | [Documentation & README](https://github.com/reboot-required/cirthfb-yocto/issues/10)

## Blockers
| Blocked Ticket | Blocked By | Status |
|---|---|---|
| SPI Communication | Kernel Module Skeleton | ✔️ Resolved |
| Static Bitmap Rendering | SPI Communication | ✔️ Resolved |
| Kernel Debugging & Validation | Static Bitmap Rendering | ✔️ Resolved |
| Framebuffer Subsystem Integration | Static Bitmap Rendering | ✔️ Resolved |
| Device Tree Overlay | SPI Communication | ✔️ Resolved |
| Userspace Daemon cirthfbd | Framebuffer Subsystem Integration | ✔️ Resolved |
| Text Rendering | Userspace Daemon cirthfbd | ✔️ Resolved |
| Out-of-Tree Module Structure Cleanup | Framebuffer Subsystem Integration | ✔️ Resolved |
| Yocto Environment Setup | Sprint 2 complete | ✔️ Resolved |
| meta-cirthfb Layer | Yocto Environment Setup | ✔️ Resolved |
| Kernel Module Recipe | meta-cirthfb Layer + Out-of-Tree Module Structure Cleanup | ✔️ Resolved |
| Device Tree Overlay Recipe | meta-cirthfb Layer + Device Tree Overlay | ✔️ Resolved |
| cirthfbd Systemd Service Recipe | meta-cirthfb Layer + Userspace Daemon cirthfbd | ✔️ Resolved |
| Documentation & README | Image Recipe & End-to-End Test | ✔️ Resolved |