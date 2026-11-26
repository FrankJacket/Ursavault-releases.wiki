# Quick start

You need a machine that runs Docker (the server) and a Windows PC to protect (64-bit, administrator rights).

## 1. Start the server
Pick a long random value for the enrollment key. Every agent will use the same one.

Choose a folder of the Docker host for the backups. **It must be mounted on `/data` (a bind mount): do not use a Docker named volume**, which is unstable with Ursavault. Replace `<data folder>` below with its absolute path, for example `/srv/ursavault`. The container runs as user 1654, who must be able to write there.

```bash
sudo mkdir -p "<data folder>"
sudo chown -R 1654:1654 "<data folder>"
docker run -d --name ursavault --restart unless-stopped -p 5080:5080 \
  -e EnrollmentKey=<long random value> -e TZ=America/Toronto \
  -v "<data folder>:/data" ghcr.io/frankjacket/ursavault-server:latest
```

Open `http://<docker host>:5080`. The dashboard appears. See [Server installation](Server-Installation) for the options.

## 2. Install the agent on the PC
Download `Ursavault-Agent-<version>-win-x64.zip` and `SHA256SUMS.txt` from the [Releases page](https://github.com/FrankJacket/Ursavault-releases/releases), check the zip, unzip it, then run in an **elevated PowerShell**:

```powershell
.\Install-Agent.ps1 -ServerUrl http://<server>:5080 -EnrollmentKey '<the same key>'
```

Within a minute the PC appears under **Devices** in the web interface. More in [Agent installation](Agent-Installation).

## 3. Create a backup plan
1. Open **Backup plans**, then add a plan.
2. Choose the device, the folders to back up (one per line, for example `C:\Users`) and how many copies to keep.
3. Save it, then start it from the plan list, or set a schedule.

## 4. Watch it run
**Jobs** shows the progress live: current file, percentage, remaining time. A taskbar icon on the PC shows the same.

## 5. Get a file back
Open **Restore**, choose the backup, click **Browse / restore files**, tick what you want and restore it to a folder on the PC. Details in [Using the web interface](Using-the-Web-Interface).
