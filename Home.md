# FlexiSoftRuntime Wiki

**FlexiSoftRuntime** is a small Win32 operator/service support application for SICK Flexi Soft systems.

It reads selected Flexi Soft states through RK512, shows operator messages, can send configured command bits, tracks repeated returns of the same fault, and provides local logging and multilingual documentation.

> **Safety notice:** FlexiSoftRuntime is not part of the machine safety function. Safe evaluation, the safe machine state, and the enable/reset logic must remain in the Flexi Soft project and machine wiring.

## Current public release

Current public beta:

`v1.0-beta1`

Release page:

https://github.com/KVLab/FlexiSoftRuntime/releases/tag/v1.0-beta1

The release build is Win32/x86, targets the legacy-compatible `v141_xp` toolset, uses the static `/MT` runtime, and uses Windows subsystem version `5.01`.

The current package and the bundled FlexiSoftMdReader were smoke-tested on:

- Windows XP SP3
- Windows 11

## Main features

- RK512 communication with SICK Flexi Soft
- direct serial transport
- TCP client transport through an Ethernet/RS-232 converter
- optional UDP transport
- monitoring of up to four configured channels
- operator alerts for active faults
- controlled command/reset output
- repeat-fault detection
- command-failed notification and retry flow
- tray icon status and commands
- runtime logging
- JSON configuration
- multilingual UI and documentation
- local Markdown documentation through `FlexiSoftMdReader.exe`

## Wiki pages

- [Getting Started](Getting-Started)
- [Runtime Operation](Runtime-Operation)
- [Configuration](Configuration)
- [Communication and RK512](Communication-and-RK512)
- [Channels and Commands](Channels-and-Commands)
- [Repeat Faults and Alerts](Repeat-Faults-and-Alerts)
- [Languages, Fonts and Documentation](Languages-Fonts-and-Documentation)
- [Logging and Diagnostics](Logging-and-Diagnostics)
- [Safety and Integration](Safety-and-Integration)
- [Windows XP and Build](Windows-XP-and-Build)
- [Release Packages](Release-Packages)
- [Troubleshooting](Troubleshooting)
- [Development and Release](Development-and-Release)

## Project links

Repository:

https://github.com/KVLab/FlexiSoftRuntime

Releases:

https://github.com/KVLab/FlexiSoftRuntime/releases

The complete localized operator/service documentation is also included in the release package under `docs/`.
