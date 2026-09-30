# LR-03 – Power Regulator Control System

https://www.rampf.de/

This repository contains the official project releases for the **LR-03 Power Regulator Control System**.

It is intended for deployment, maintenance, and optional modification of the LR-03 system using Siemens TIA Portal.

---

## Requirements

To open, extract, and download this project to a device, the following software is required:

- Siemens TIA Portal V20 or newer
- Compatible hardware configuration for LR-03 system
- Appropriate access rights for PLC/HMI download

Older versions of TIA Portal may not support this project format.

---

## Project Purpose

The LR-03 system is designed to control and monitor power regulation processes through a Siemens PLC and KTP700 HMI panel.

Key features include:
- Temperature and block-based control logic
- Pulse control functionality
- Error monitoring and handling
- HMI-based user interaction
- System status and configuration pages

---

## Releases

All stable versions are available under the **Releases** section of this repository.

Each release includes:
- TIA Portal project archive
- Version-specific changes and fixes
- Deployment-ready configuration

Always use the latest stable release unless a specific version is required.

---

## Installation / Deployment

1. Download the desired release from the **Releases** section
2. Extract the project archive
3. Open the project in Siemens TIA Portal V20 or newer
4. Verify hardware configuration matches the target system
5. Upload the program to the CPU and HMI.
6. Perform a functional system check before operation

---

## Updates

When updating an existing installation:
- Create a backup of the current project and PLC program
- Create a backup of the recipes using a USB-stick
- Review release notes before deployment
- Ensure compatibility with existing hardware configuration
- Test system behaviour after update before returning to production use

---

## Modifications

This project may be modified by users according to their own requirements.

However:
- Any modifications are performed at the user’s own responsibility
- The original system behaviour may change if logic or hardware configuration is altered
- It is recommended to document all changes for maintenance purposes

---

## Liability

We do not assume responsibility for:

- Incorrect configuration or deployment
- Modifications made to the program or hardware setup
- Damage caused by improper use of the system
- Downtime resulting from updates or changes

Use of this project is at the user’s own risk.
