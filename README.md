# Command Cheat Sheets

A practical, evolving collection of command-line references for system administration, cybersecurity, DevOps and infrastructure management.

## Purpose

Find reliable commands quickly without searching through old notes or memorizing every option. Each cheat sheet focuses on syntax, frequently used options, practical examples and operational precautions.

## Index

| Category | Cheat sheet | Scope |
| --- | --- | --- |
| Linux | [ZIP & UNZIP](cheatsheets/linux/zip-unzip.md) | Create, inspect, extract and verify ZIP archives |
| Networking | [SCP](cheatsheets/networking/scp.md) | Securely transfer files and directories over SSH from Linux, macOS and Windows PowerShell |
| PowerShell | [ZIP & UNZIP](cheatsheets/powershell/zip-unzip.md) | Create and extract ZIP archives with PowerShell |

## Categories and future topics

| Directory | Topics |
| --- | --- |
| `cheatsheets/linux/` | Filesystem, permissions, processes, systemd, archives |
| `cheatsheets/containers/` | Docker, Docker Compose |
| `cheatsheets/version-control/` | Git, GitHub CLI |
| `cheatsheets/networking/` | SCP, SSH, Tailscale, IP, DNS, curl |
| `cheatsheets/databases/` | PostgreSQL, MySQL |
| `cheatsheets/cybersecurity/` | Nmap, OpenSSL, security utilities |
| `cheatsheets/virtualization/` | KVM, virsh, libvirt |
| `cheatsheets/powershell/` | ZIP archives, SCP (see Networking), PowerShell and Windows administration |

The index above lists available sheets; other topics in this table are planned.

## How to use this repository

Browse the index, read the prerequisites, then adapt the example commands to your environment. Pay special attention to warnings for commands that overwrite, delete, expose or modify data.

To add a new cheat sheet, copy the [standard template](templates/cheatsheet-template.md) and follow the [contribution guide](CONTRIBUTING.md). Use Git history to track documentation changes.

## Documentation approach

This repository follows a lightweight Docs as Code workflow and uses the reference and how-to elements of Diátaxis. Markdown is the canonical format. Each cheat sheet records its scope, command examples, verification status and limitations. Only completed sheets are linked in the index.

## Documentation attribution

The initial repository structure, documentation conventions, template and the Linux ZIP/UNZIP, SCP and PowerShell ZIP/UNZIP references (including PowerShell SCP examples) were prepared with **Project Documentation OS**, using its Knowledge Management and Technical Documentation workflows, followed by its documentation quality gate. This is a methodology attribution, not an external certification.
