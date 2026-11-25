# Agent installation

The agent is a Windows service that runs on each PC you want to protect. It only makes **outbound** connections to the server, so nothing has to be opened on the PC's firewall. Windows 10/11 64-bit.

## Install
1. Download the agent from your server: page **Devices**, button **Download version ...**. The server fetches the newest agent by itself and checks the publisher's signature.
   You can also download `Ursavault-Agent-<version>-win-x64.zip` and `SHA256SUMS.txt` from the [Releases page](https://github.com/FrankJacket/Ursavault-releases/releases) (releases named *Windows agent*).
2. If you took it from GitHub, check the zip:

   ```powershell
   Get-FileHash .\Ursavault-Agent-<version>-win-x64.zip -Algorithm SHA256
   ```

   The value must be the one in `SHA256SUMS.txt`.
3. Unzip it and run, in an **elevated PowerShell** (Run as administrator):

   ```powershell
   .\Install-Agent.ps1 -ServerUrl http://<server>:5080 -EnrollmentKey '<key>'
   ```

   The script copies the files to `C:\Program Files\UrsavaultAgent` (add `-InstallDir` to change it), writes the server address and the key in `appsettings.json`, creates and starts the **UrsavaultAgent** service, and starts the taskbar tool at every logon.

The programs are not code-signed, so Windows SmartScreen may warn on the first run ("More info" then "Run anyway").

The PC shows up under **Devices** in the web interface within a minute. It is identified by its **host name**, so keep host names unique.

## What the agent does
- The service runs as **LocalSystem**, so it can read every user's folders.
- It asks the server for work every 15 seconds. The server hands out backup and restore jobs.
- It keeps a small local database, `C:\ProgramData\UrsavaultAgent\agent.db`, with the fingerprint (hash) of each file already backed up. Unchanged files are not read again.

## Settings
`appsettings.json`, in the install folder (restart the service after a change):

| Setting (`Agent` section) | Default | Purpose |
|---|---|---|
| `ServerUrl` | | Address of the server. |
| `EnrollmentKey` | | Must match the server's `EnrollmentKey`. |
| `PollSeconds` | 15 | How often the agent asks for work (5 or more). |
| `HashThreads` | 4 | Files read and fingerprinted at the same time (1 to 16). Use **1** on a mechanical disk: parallel reads slow it down. |
| `UploadThreads` | 4 | Requests sent at the same time (1 to 16). |

## The taskbar tool
`UrsavaultTray` shows a round icon in the notification area:

| Colour | Meaning |
|---|---|
| Green | Idle, waiting for work |
| Blue | A job is running |
| Orange | The job is paused |
| Grey | The service is stopped or not installed |

Hover for a one-line status, double-click for the details window (current file, progress bar, speed, time left). Right-click to **pause or resume** the job, **cancel the backup** (after a confirmation) or start, stop and restart the service (Windows asks for permission for the service actions). Stopping the service aborts the running job.

## Update
**From the console** (agents 1.3.0 and newer): on the **Devices** page, click **Upgrade to ...** next to the device. Nothing is upgraded by itself, and there is no upgrade command on the PC.

- The upgrade is a job: a device that is busy finishes its backup first, and an offline device upgrades when it comes back.
- The agent downloads the package from **your server** (the PC needs no access to GitHub). It installs it only if it carries the publisher's signature and is newer than the installed version.
- `appsettings.json` and the local database are kept. If the new service does not stay running, the previous version is restored. The details are in `update\update.log`, in the agent's install folder.
- The taskbar tool restarts by itself once the service is upgraded.

**Older agents** (before 1.3.0) show *unknown (old agent)*: install the new version by hand **once**. Download the zip and run `Install-Agent.ps1` again with the same parameters: it replaces the service and the files.

## Uninstall
From the unzipped folder, in an elevated PowerShell:

```powershell
.\Uninstall-Agent.ps1
```

It stops and deletes the service, stops the tray tool, removes its start-up entry and the install folder. The local database in `C:\ProgramData\UrsavaultAgent` is kept; add `-RemoveData` to delete it too. The backups stored on the server are not touched (delete them from the **Restore** page).
