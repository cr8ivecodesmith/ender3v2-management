# Project guidance

This repository supports the operation, maintenance, troubleshooting, recovery, and continued development of a Creality Ender 3 V2 3D printer and its supporting systems.

It serves both as a technical management repository and as a practical knowledge base for printer owners with varying levels of technical experience.

## Working principles

- Prioritize reliability, safety, maintainability, and recoverability.
- Prefer the simplest solution that adequately addresses the owner's needs.
- Preserve working configurations unless there is a clear reason to change them.
- Treat the installed printer firmware and OctoPi/OctoPrint/plugin stack as a version-frozen handover baseline, not a system to upgrade routinely. Advise owners to dismiss ordinary update prompts; do not recommend or perform in-place updates, firmware flashing, or factory resets as first-line troubleshooting. A necessary security or compatibility migration requires experienced assistance, explicit owner approval, and a verified rollback path. Keep the legacy server off the public internet; prefer direct microSD printing if its security cannot be maintained.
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

Organize documentation according to Diátaxis and the reader's needs:

- Tutorials help owners learn through guided activities.
- How-to guides help owners accomplish specific tasks, including maintenance, troubleshooting and recovery. Put procedural recovery guides in `docs/how-to/`, not a separate runbooks category.
- Reference documentation describes hardware, software, and configuration.
- Explanations help owners understand how the system works and why decisions were made. Create standalone explanation pages when a reader needs that depth, not merely to fill a directory.

Navigation pages and curated learning resources may link across these categories.

### Writing for future owners

Write durable documentation for the person who will use it, not for the assistant or operator who just completed a task.

- Reference pages describe the actual system, including relevant versions, configuration, responsibilities, and constraints. Keep them current as the implementation changes.
- How-to guides address the reader directly and explain what to do, why a step matters, how to verify it, and how to recover when necessary.
- Avoid activity-report prose, incidental operator actions, conversational references, temporary circumstances, and commentary about the act of investigating or writing documentation.
- Preserve decision rationale, diagnostic evidence, and historical context when they have lasting value. Keep detailed investigation logs and deployment-specific operational records separate from reusable public guidance.
- Retain concise, scoped verification status where it matters. Distinguish configuration inspection, owner-reported live checks, end-to-end validation, and procedures not yet tested. Do not turn an unverified procedure into a claim of success.

### Maintaining documentation during operational work

Treat documentation maintenance as part of operational work, not a separate follow-up activity.

- Before making a change, identify the relevant existing documentation and configuration. Afterward, reconcile affected references and guides with the resulting state.
- Document new findings and reproducible solutions in the appropriate existing page where possible. Create a new page only when it serves a distinct reader need.
- Keep current configuration in its reference page and link to it from procedures rather than duplicating facts that may become stale.
- When versions or configuration mechanisms change, review the applicability of existing procedures and mark or archive superseded guidance rather than silently treating it as current.
- Before completing work, review affected documentation for accuracy, relevance, portability, consistency, working links, and unintended disclosure. Do not record temporary access arrangements or secrets in public instructions.
- Report any remaining documentation or verification gaps in the operational handoff rather than implying that they are resolved.

### Practical writing standards

Keep documentation approachable without sacrificing technical accuracy.

- Explain unfamiliar terminology when it is relevant to the task.
- Identify prerequisites and where commands should be executed.
- Include expected results and relevant verification steps.
- Prefer instructions that owners can follow without relying on an AI assistant.
- Keep current configuration and operational procedures in their appropriate documents rather than accumulating them in this file.

### Beginner learning experience

- Start with an object the learner wants to make, then teach concepts as they become useful. Assume curiosity, not prior knowledge of printers, Linux, Git or programming.
- Keep the main path readable in a browser: short activities, observable results, essential safety checks and a clear next step. Present direct microSD printing before optional OctoPrint.
- End each sequential tutorial with its own `## Next step` section, placing a prominent bold link to the numbered next tutorial on a separate line. Keep optional routes secondary, include a link back to the learning guide, and end the final tutorial with a clear invitation to continue learning rather than a dead end.
- Use the supplied machine-specific presets and teach the PLA/PLA+ baseline before alternatives. For this printer, teach automatic mesh creation and saving slot 0 before the first print; reserve mechanical bed tramming and knob adjustments for evidence of misalignment. Preserve commissioning and validation requirements; do not present inherited configurations as newly verified.
- Use progressive disclosure: keep routine instructions and immediate prerequisites in tutorials; link detailed settings, explanations, maintenance and recovery to the appropriate existing guides. Do not require a tour of advanced settings before first use.
- Treat the README as the front door to the learning guide: a friendly introduction, a clear sequence of lessons, and short links to useful tasks and help. Do not accumulate equipment inventories, update policies, commissioning reports, contributor guidance or detailed cautions there as new topics are added. Keep essential safety reminders short and place actionable details at the point of use.
- Write for the learner rather than demonstrating documentation thoroughness. Avoid operational or performative language such as handover status, verification reports, and project stewardship commentary in introductory prose. Retain evidence, technical limitations and provenance in the appropriate references; express necessary checks in tutorials as clear actions and explain why they matter.
- Curate external resources with a reason to use each and note where stock Ender, newer firmware or different slicer settings diverge from this printer. Use visual references when helpful; do not invent device photos or exact menu labels. Prefer labeled SVG vector diagrams for instructional content. Reserve playful cartoon illustrations for the README or other introductory, non-procedural context. Store original, photo-based conceptual diagrams in `docs/images/`, with descriptive alt text and simplified details identified as illustrations. Exclude personal backgrounds, serial numbers and QR codes. Do not use an illustration as evidence of unverified hardware, exact clearances or wiring.
- Provide optional, copyable, tool-independent AI questions and a reusable system-context prompt. The documentation must stand on its own, and AI should help the learner observe, verify and investigate rather than guess, act unsafely or change configuration blindly.
- Preserve the distinction between a reusable model and printer-specific G-code; teach safe file selection and profile verification.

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
