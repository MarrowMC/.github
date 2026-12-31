# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities, remote crashes, sandbox escapes, and denial-of-service issues **privately** instead of opening a public GitHub issue or posting details in Discord.

GitHub Private Vulnerability Reporting is enabled on `MarrowMC/marrow` and serves as the intake channel for **all** `MarrowMC` repositories (including `marrow`, `launcher`, `registry`, `ligament`, and `MarrowMC/*` mods and tools):

- **Private report form:** https://github.com/MarrowMC/marrow/security/advisories/new

When reporting, please include:

- The affected repository name in the title (for example, `ligament: ...` or `registry: ...`).
- The affected version, tag, or commit SHA (and OS / architecture where relevant).
- A clear description of the impact and minimal reproduction steps.
- Any suggested fix or mitigation, if you have one.

Please keep vulnerability details private until a fix is released and we coordinate disclosure. (Pre-release and pre-audit repositories such as `MarrowMC/ligament` still prefer private reports for remote crashes, DoS, and security bugs; regular functional bugs can be filed as normal issues.)

## Supported Versions

Marrow is in early development (`0.3.x`). Security fixes target the latest release and `main` on Minecraft Java Edition `26.4.1` (JDK 25). Earlier multi-version targets (`1.7.10`, `1.21.1`, `26.1.2`) are archived on `archive/legacy-multi-version` and do not receive security updates.
