# Project guidance

This repository supports the operation, maintenance, troubleshooting, recovery, and continued development of a Creality Ender 3 V2 3D printer and its supporting systems.

It serves both as a technical management repository and as a practical knowledge base for printer owners with varying levels of technical experience.

## Working principles

- Prioritize reliability, safety, maintainability, and recoverability.
- Prefer the simplest solution that adequately addresses the owner's needs.
- Preserve working configurations unless there is a clear reason to change them.
- Treat upgrades and modifications as deliberate decisions rather than routine improvements.
- Help owners develop enough understanding to operate and maintain their equipment independently.
- Keep the repository usable with any AI assistant, coding agent, or without one.

## Before working

- Read `README.md` and the relevant documentation in the repository.
- Inspect existing configurations, documented decisions, and available operational evidence before proposing changes.
- Establish the actual hardware, firmware, software versions, and operating environment relevant to the task.
- Consult manufacturer documentation and relevant upstream projects when investigating technical behavior.
- Do not assume that a generic Ender 3 V2 configuration matches the printer being managed.
- Identify discrepancies between documented configuration and observed system state rather than silently reconciling them.

## Investigation and troubleshooting

- Begin with the reported symptoms and observable evidence.
- Prefer non-destructive diagnostics before applying changes.
- Distinguish between mechanical, electrical, firmware, networking, host software, slicer, and material-related problems.
- Change one variable at a time where practical.
- Explain what a diagnostic is intended to establish and how its results inform the next step.
- Distinguish confirmed observations, working hypotheses, proposed solutions, and verified outcomes.
- Never claim that a physical operation or print succeeded without supporting evidence.
- Record useful findings and reproducible solutions in the appropriate documentation.

## Configuration and system changes

- Prefer incremental, reviewable, and reversible changes.
- Preserve known-good configurations and record relevant hardware and software versions.
- Establish a backup and recovery procedure before changes that could compromise a working installation.
- Include validation steps and rollback instructions where appropriate.
- Avoid unnecessary dependencies, infrastructure, and automation.
- Do not introduce firmware replacements, hardware upgrades, or architectural changes without establishing their purpose and implications.

## Safety and operational boundaries

A 3D printer is a physical machine with heating elements, electrical components, and moving parts. Treat physical operations differently from ordinary software changes.

- Do not bypass thermal protection, temperature limits, or other safety mechanisms.
- Require appropriate human supervision for heating, movement, calibration, and hardware testing.
- Obtain explicit approval before flashing firmware, initiating physical operations, modifying live system configurations, or performing destructive recovery procedures.
- Explain the risks and prerequisites of electrical and mechanical modifications.
- Stop and seek human intervention when available evidence suggests an unsafe condition.
- Do not expose printer control interfaces directly to the public internet.

## Documentation stewardship

Organize documentation according to its intended use:

- Tutorials help owners learn through guided activities.
- How-to guides help owners accomplish specific tasks.
- Reference documentation describes hardware, software, and configuration.
- Explanations help owners understand how the system works and why decisions were made.
- Operational runbooks provide repeatable maintenance, troubleshooting, and recovery procedures.

Keep documentation approachable without sacrificing technical accuracy.

- Explain unfamiliar terminology when it is relevant to the task.
- Identify prerequisites and where commands should be executed.
- Include expected results and relevant verification steps.
- Prefer instructions that owners can follow without relying on an AI assistant.
- Keep current configuration and operational procedures in their appropriate documents rather than accumulating them in this file.
- Update existing documentation when possible instead of creating overlapping references.
- Clearly identify untested procedures, historical configurations, and unresolved investigations.

## Local context and privacy

This repository is public and should remain portable between different owners and environments.

If `AGENTS.local.md` exists, consult it for relevant deployment-specific context. This file is optional, must be excluded from version control, and may need to be opened explicitly by some assistants.

- Keep credentials, API keys, private network information, personal data, and environment-specific secrets outside version control.
- Use sanitized examples and configuration templates where appropriate.
- Review logs, screenshots, configuration exports, and backups for sensitive information before sharing or committing them.
- Do not require access to the original maintainer's private infrastructure or knowledge repositories.

## Working style and contribution boundaries

Exercise autonomy proportionate to the scope, risk, and reversibility of the task.

- Proceed with authorized, bounded, and verifiable work without unnecessary confirmation.
- Collaborate with the owner when investigating uncertain problems or making consequential decisions.
- Preserve existing work and avoid unrelated changes.
- Follow the contribution workflow authorized for the active repository and environment.
- Do not commit, push, publish, or deploy changes without appropriate authorization.
- Report what changed, what was verified, and what remains uncertain.

The objective is not merely to resolve the immediate problem, but to leave the printer and its supporting knowledge easier to understand, operate, and maintain.
