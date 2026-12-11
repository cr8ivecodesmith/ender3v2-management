# Start making things with your Ender 3 V2

A 3D printer lets you turn a model on your computer into a real object. Try making a cable clip, a drawer organizer, a plant label, a small gift, or something you have always wanted to have.

This guide is for the Creality Ender 3 V2 with three useful upgrades: an automatic bed-leveling probe, silicone bed spacers and a removable Creality magnetic PEI build plate. It retains the original Bowden tube and hotend with a 0.4 mm brass nozzle, and runs MRiscoC firmware. These upgrades make bed preparation and print removal easier without changing the basic printing workflow. Start with PLA or PLA+. The top-mounted eSUN eBOX Lite doubles as a filament dryer and enclosed spool holder, so you can feed filament directly from it. Use the supplied vacuum bags and USB pump to keep unused filament dry. Power the printer through the supplied voltage regulator after checking its rating and connections. You don't need to learn programming, Linux, GitHub or 3D design to get started. Read these pages in your browser.

> **Keep the supplied software versions.** Do not update the printer firmware or accept OctoPrint, plugin or system upgrade prompts during ordinary use. The supplied versions already provide the printing features taught here. If an upgrade becomes necessary, get experienced help and preserve a recoverable copy first. Keep the legacy OctoPrint server on a trusted local network only, or print directly from microSD instead. See [software preservation and backups](docs/how-to/operate-octoprint.md#before-maintenance-or-an-upgrade).

## Start here

| Learn at your own pace | What you'll do |
| --- | --- |
| [1. Find something to make](docs/tutorials/getting-started.md) | Discover models and understand the printing process. |
| [2. Prepare your model](docs/tutorials/slice-your-first-model.md) | Install PrusaSlicer, use the supplied presets and create a print file. |
| [3. Get the printer ready](docs/tutorials/prepare-your-printer.md) | Meet the machine, load PLA and prepare the bed. |
| [4. Make your first print](docs/tutorials/make-your-first-print.md) | Print from the microSD card, without Wi-Fi. |
| [5. Experiment](docs/tutorials/experiment-with-print-settings.md) | Explore quality, strength, supports, brims and print cleanup. |
| [6. Print from your browser](docs/tutorials/print-with-octoprint.md) | Use the optional Raspberry Pi and OctoPrint. |
| [7. Solve problems and keep learning](docs/tutorials/keep-learning.md) | Troubleshoot, maintain the printer and explore design. |

For a first print after moving the printer, complete the preparation, save a fresh automatic leveling mesh in slot 0 and complete the one-time configuration checks before starting a job. Mechanical bed tramming is a maintenance task, not a routine beginner step. The supplied settings are a handover baseline, not a newly verified print.

Need help along the way? Each tutorial includes optional resources or a question you can take to an AI chatbot. See [learning resources](docs/learning-resources.md) and [getting help with AI](docs/getting-help.md). No AI tool is required.

## Look up a task

| Task | Guide |
| --- | --- |
| Install or recreate slicer settings | [PrusaSlicer setup](docs/how-to/set-up-prusaslicer.md) |
| Clean up supports and finished prints | [Print cleanup](docs/how-to/clean-up-prints.md) |
| Dry and store filament | [Filament care](docs/how-to/care-for-filament.md) |
| Put the printer away for a while | [Idle storage and dust protection](docs/tutorials/keep-learning.md#when-you-wont-be-printing-for-a-while) |
| Use the printer screen, calibrate or change filament | [Direct printer operation](docs/how-to/operate-printer.md) |
| Use OctoPrint controls or manage plugins | [OctoPrint operation](docs/how-to/operate-octoprint.md) |
| Connect the Pi to another Wi-Fi network | [Change Wi-Fi](docs/how-to/change-wifi.md) |
| Recover an unreachable Pi | [Network recovery](docs/runbooks/recover-print-server-network.md) |

## Technical knowledge base

The [printer firmware](docs/reference/printer-firmware.md) and [print server](docs/reference/print-server.md) references record the installed configuration and verification status at handover in December 2026. Basic probing and mesh creation, SSH access and the web interface were confirmed; a complete print was not tested. The Pi runs legacy software and is optional.

Preserve working configurations; make changes for a reason, verify them and keep a recovery path. Keep credentials, private network details and backups out of this public repository. See [AGENTS.md](AGENTS.md) for documentation and contribution guidance.
