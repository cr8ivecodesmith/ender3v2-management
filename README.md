# Ender 3 V2 Management

A practical knowledge base and technical management repository for the Creality Ender 3 V2 3D printer and its supporting systems.

Owning a 3D printer involves more than knowing how to print something. Over time, there is also a need to understand how to maintain it, diagnose problems, manage its configuration, and recover it when something stops working.

This repository is intended to make that knowledge accessible and maintainable, particularly for owners who are technically curious but may not necessarily have a background in software engineering or electronics.

## Start here

**[Getting started with the Ender 3 V2](docs/tutorials/getting-started.md)** introduces the printer, slicer and two operating paths. You can use the printer directly from its microSD card, or use the optional Raspberry Pi with OctoPrint on your local network.

| What you want to do | Guide |
| --- | --- |
| Set up a slicer on Windows or Mac | [Set up PrusaSlicer](docs/how-to/set-up-prusaslicer.md) |
| Prepare and print using the printer screen, without Wi-Fi | [Operate the printer directly](docs/how-to/operate-printer.md) |
| Print and monitor from a browser | [Operate OctoPrint](docs/how-to/operate-octoprint.md) |
| Connect the Pi to another Wi-Fi network | [Change Wi-Fi](docs/how-to/change-wifi.md) |
| Recover an unreachable Pi | [Network recovery](docs/runbooks/recover-print-server-network.md) |
| Understand the installed hardware, versions and capabilities | [Printer firmware](docs/reference/printer-firmware.md) and [print server](docs/reference/print-server.md) |

The references capture the configuration at handover in December 2026. Basic probing and mesh creation, SSH access and the web interface were confirmed; a complete print was not tested during recommissioning. The Pi uses legacy software and is optional for printing; see the print server reference for support and migration considerations.

## Purpose

The repository aims to help printer owners:

- Set up and operate the printer.
- Understand its hardware and software components.
- Perform routine maintenance and calibration.
- Diagnose and resolve common problems.
- Manage and preserve working configurations.
- Recover the system after hardware or software failures.
- Evaluate and implement modifications when they serve a practical purpose.

The goal is not necessarily to build the most advanced configuration possible, but to maintain a reliable printer that its owners can understand and manage independently.

## Scope

The repository may contain documentation, configuration files, scripts, and other resources covering:

- Printer hardware and mechanical components.
- Firmware and printer configuration.
- Print servers and supporting computers.
- Network connectivity and remote management.
- Slicer configuration and printing workflows.
- Calibration and preventive maintenance.
- Troubleshooting and system recovery.
- Hardware and software modifications.

Where practical, documented configurations should be reproducible and accompanied by relevant setup and verification instructions.

## Documentation

Documentation will develop alongside actual experience with the printer, rather than attempting to anticipate every possible problem or configuration from the outset.

It will be organized around different practical needs:

| Documentation | Purpose |
| --- | --- |
| Tutorials | Learn how to use and understand the printer. |
| How-to guides | Accomplish specific tasks. |
| Reference | Look up hardware, software, and configuration details. |
| Explanation | Understand how components work together and why particular decisions were made. |
| Runbooks | Perform maintenance, troubleshooting, and recovery procedures. |

## Working with AI assistants

The repository is intended to be useful both independently and with the assistance of AI tools.

An AI assistant can help explain unfamiliar concepts, investigate problems, interpret configurations, suggest diagnostic procedures, and assist with maintaining the repository.

The [AGENTS.md](AGENTS.md) file provides project-specific guidance for assistants working with this repository.

You are free to use whichever assistant or tools you prefer. No particular AI service or development environment is required.

An assistant cannot independently establish the physical condition of a printer. Its recommendations should be evaluated against actual observations, relevant documentation, and appropriate safety precautions.

## Maintenance philosophy

A working configuration is worth preserving.

Changes should address an actual need, and improvements should be evaluated not only in terms of new capabilities but also in terms of the complexity they introduce, their reliability, and the owner's ability to maintain them.

Where possible, changes should be documented, verifiable, and recoverable.

## Public repository and private configuration

This repository contains reusable knowledge and technical resources.

Deployment-specific credentials, private network configurations, personal files, and sensitive backups should be maintained separately.

## Project status

The initial documentation describes the handover configuration and available operating procedures. Future owners can update the references and guides as they verify functionality or change the system.
