<p align="center"><img src="https://raw.githubusercontent.com/FrankJacket/Ursavault-releases/main/Ursavault.svg" alt="Ursavault" width="500"></p>

# Ursavault

Ursavault backs up Windows PCs to a server you own. A **server** (a Docker container with a web interface) stores the backups. A small **agent** on each PC sends its data to the server. Nothing goes to the cloud.

- **File backups**: choose the folders to protect. Only what changed is sent, and each backup is a complete, browsable snapshot.
- **Full machine backups**: a whole-disk image of the PC, so a computer can be rebuilt after a failure (Bare Metal Recovery).
- **Web interface**: plans, schedules, live progress, file browser, restore and delete.
- **Taskbar tool** on each PC: live status, pause, resume and cancel.
- Your data stays in standard **VHDX** images (NTFS) that Windows can open directly.

## Where to start

| I want to... | Read |
|---|---|
| Try it in 10 minutes | [Quick start](Quick-Start) |
| Install the server | [Server installation](Server-Installation) |
| Install the agent on a PC | [Agent installation](Agent-Installation) |
| Create plans, schedule backups, restore files | [Using the web interface](Using-the-Web-Interface) |
| Understand how backups are stored | [How backups work](How-Backups-Work) |
| Back up a whole PC and recover it | [Full machine backups](Full-Machine-Backups) |
| Keep it safe | [Security](Security) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Downloads
The latest agent (Windows x64) and its checksum file are on the [Releases page](https://github.com/FrankJacket/Ursavault-releases/releases). The server is a Docker image for x64 and ARM64: `ghcr.io/frankjacket/ursavault-server`, also on Docker Hub as `frankjacket/ursavault-server`.

## License
Apache License 2.0.
