# SAMBOOT

A lightweight Android utility for Samsung devices that provides quick access to advanced reboot modes, shell access management, and detailed battery & system telemetry—no root required.

> **Note:** The app interface is currently in **Russian only**.

---

## Features

### 1. Reboot Modes
Quickly reboot your device into specific modes with a single tap:
- **Download** (Samsung Odin flashing mode)
- **Recovery** (System recovery and wipe)
- **Bootloader / Fastboot**
- **Reboot** (Normal system restart)
- **Power Off** (Full device shutdown)

### 2. Connection Management
Choose your preferred shell access method:
- **Local ADB** (`127.0.0.1:5555`) with port status indicator and built-in setup instructions
- **Shizuku** service integration and status check
- **Wireless Debugging** pairing via pairing code (Android 11+)

### 3. Battery & System Telemetry
Real-time hardware and software diagnostics in one place:
- **Battery:** Charge level, voltage (mV), temperature (°C), capacity counter (mAh), ASOC, BSOH, health status, **charge cycle count**, first boot date, and calibration date
- **Device & Hardware:** Model, SoC (chipset), board/revision, baseband/modem version
- **Region & CSC:** Active CSC, factory CSC, region status (changed/unchanged), country ISO
- **System & Security:** Android version, initial API, kernel, bootloader bit, Knox (`0x0`), Knox Guard (KG), bootloader lock status, Verified Boot, Debug Level, Project Treble, active system slot, SELinux status, boot reason, and security patch date
- **System Dump:** View or copy the full diagnostic dump directly from the app

---

## Requirements
- Android device (tailored for Samsung)
- **Local ADB** (Wireless Debugging on Android 11+) or **Shizuku** to execute reboot commands and read protected telemetry

---

*If you find this tool useful, feel free to star the repository.*
