# Klipper Configuration for Ender 3

This repository contains the Klipper configuration for a modified Ender 3 3D printer.

## Specifications

| Component | Specification |
|---|---|
| **MCU** | STM32F103XE |
| **Host** | OrangePi Zero3 |
| **Kinematics** | Cartesian |
| **Build Volume** | 245mm x 230mm x 164mm |
| **Extruder** | Orbiter V2 |
| **Hotend** | Standard with EPCOS 100K B57560G104F thermistor |
| **Probe** | BLTouch-style Probe |
| **Stepper Drivers** | TMC2208 |
| **Bed** | Heated Bed with ATC Semitec 104GT-2 thermistor |

## Features

* **Input Shaping:** Configured with `shaper_type_x: 2hump_ei` and `shaper_type_y: mzv` to reduce ringing and improve print quality at high speeds.
* **Pressure Advance:** Set to `0.016` to ensure sharp corners and reduce stringing.
* **Automatic Bed Leveling (ABL):** Utilizes a probe with a 6x6 mesh for precise bed leveling.
* **Skew Correction:** Enabled to compensate for any frame imperfections.
* **Safe Z Homing:** Homes at the center of the bed to prevent nozzle crashes.
* **Firmware Retraction:** Configured for fast and consistent retractions.
* **Virtual SD Card:** Allows for printing directly from the web interface.
* **Custom Macros:** Includes macros for various printer operations.
* **Git Integration:** A `update_git` macro is included to easily update the Klipper configuration from this repository.

## Notes

* **Filament Sensor:** The configuration includes a section for a filament switch sensor, but it is currently commented out. To enable it, uncomment the `[filament_switch_sensor Sensor]` section in `printer.cfg`.
* **Git Update Macro:** The `update_git` macro can be used to pull the latest changes from this repository. This is useful for keeping your Klipper configuration up to date.
* **Volumetric Speed:** The `printer.cfg` contains notes on volumetric speed limitations for different filaments. It's recommended to review these before printing.
