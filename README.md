# ESP32-S3 IoT Development Board

## Overview

A compact four-layer IoT development board based on the ESP32-S3FN8 microcontroller, featuring wireless connectivity, USB communication, an external RF antenna interface, and general-purpose input/output headers.

The electronic schematic and PCB layout are designed using KiCad.

## Key Features

- ESP32-S3FN8 microcontroller
- Dual-core Xtensa LX7 processor
- 2.4 GHz Wi-Fi
- Bluetooth Low Energy 5
- 8 MB embedded flash memory
- USB-C interface with ESD protection
- External antenna through U.FL connector
- RF pi matching network
- 3.3 V voltage regulation
- Resettable input protection fuse
- BOOT and RESET buttons
- GPIO expansion headers
- Four-layer PCB

## Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | ESP32-S3FN8 |
| CPU architecture | Dual-core Xtensa LX7 |
| CPU frequency | Up to 240 MHz |
| Flash memory | 8 MB |
| Wi-Fi | 2.4 GHz |
| Bluetooth | BLE 5 |
| USB interface | USB 2.0 Type-C |
| ESD protection | PRTR5V0U2X |
| Input voltage | 5 V via USB |
| Operating voltage | 3.3 V |
| Voltage regulator | AZ1117C-3.3 |
| Input protection | 750 mA resettable PTC fuse |
| Main oscillator | 40 MHz |
| RTC oscillator | 32.768 kHz |
| RF connector | U.FL |
| RF target impedance | 50 Ω, not yet verified |
| Expansion headers | 2 × 15 pins |
| PCB layers | 4 |
| PCB thickness | 1.6 mm |
| PCB material | FR-4 |
| Mounting holes | 4 × M2 |
| Design software | KiCad 9 |

## Hardware Architecture

### Power Supply

The board is powered through a USB-C connector. An AZ1117C-3.3 linear voltage regulator provides the 3.3 V supply required by the microcontroller.

### Microcontroller

The ESP32-S3FN8 provides processing capabilities, wireless connectivity, USB communication, and peripheral interfaces for embedded IoT applications.

### USB Interface

The USB-C interface includes CC pull-down resistors and dedicated ESD protection for the USB data lines.

### RF Interface

The RF circuit includes an external U.FL antenna connector and a pi matching network. The RF transmission line targets a characteristic impedance of 50 Ω, subject to stack-up calculation and measurement.

### Clock Circuit

A 40 MHz crystal provides the main system clock, while a 32.768 kHz crystal supports RTC functionality.

## PCB Stack-Up

| Layer | Function |
|---|---|
| L1 — F.Cu | Components and signal routing |
| L2 — In1.Cu | Ground plane |
| L3 — In2.Cu | 3.3 V power plane |
| L4 — B.Cu | Signal routing |

## Design Considerations

- Controlled-impedance RF routing
- USB differential pair routing
- Power supply decoupling
- Ground plane continuity
- Electromagnetic compatibility
- QFN-56 footprint and assembly constraints
- Thermal management
- ESD protection
- Design for manufacturing and assembly

## Applications

- Internet of Things devices
- Wireless sensor networks
- Embedded control systems
- Home automation
- Industrial monitoring
- Wireless communication systems
- Electronic prototyping

## Repository Structure

| File or Directory | Description |
|---|---|
| `hardware/` | KiCad schematic, PCB layout and project configuration |
| `fab/README.txt` | Fabrication and assembly notes |
| `JOURNAL.md` | Original engineering design journal |
| `LICENSE` | Open hardware license |
| `README.md` | Technical documentation |

## Design Verification

| Verification | Status |
|---|---|
| Original design ERC | 0 reported errors |
| Original design DRC | 0 reported errors |
| Original unrouted connections | 0 reported |
| RF impedance validation | Pending |
| RF matching validation | Pending |
| Physical prototype | Not yet manufactured |
| Functional hardware testing | Pending |

The original ERC and DRC results were reported using KiCad 9.0.7. Five intentional footprint-related DRC notices were documented. Independent verification remains necessary.

## License

Licensed under the CERN Open Hardware Licence Version 2 — Permissive (CERN-OHL-P-2.0).

Based on the Raiden S0-1 hardware design by [Raiden Technology](https://github.com/RaidenTechnology/raiden-s01). Original license notices and Git history are retained.

See the `LICENSE` file for details.