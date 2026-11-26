# Troubleshooting and FAQ

## The PC does not appear under Devices
- Check `ServerUrl` and `EnrollmentKey` in `C:\Program Files\UrsavaultAgent\appsettings.json`, then restart the **UrsavaultAgent** service.
- Open the server address in a browser on that PC. If it fails, the problem is the network or the firewall of the server.
- A wrong key makes the server refuse the agent (HTTP 401).
- If the web interface says "No enrollment key is set", the server refuses every agent: set `EnrollmentKey` on the server (a value other than the placeholder `<long random value>`), restart it, and use the same key in the agents.
- The agent's log is in the Windows event log, or run `UrsavaultAgent.exe` in a console to see it.

## The server container does not start, or says `DataDir` is not writable
The container runs as user 1654. `/data` must be a folder of the host mounted into the container (not a [named volume](Server-Installation#data-folder)), writable by that user: `sudo chown -R 1654:1654 "<data folder>"`. Check with `docker logs ursavault`. With `docker run`, a `-v` option is needed for any path you use as `DataDir`.

## A backup fails
Open **Jobs** and read the message of the failed job.
- *"the server was restarted before the image was finished: run the backup again"*: the server restarted during the backup. Run it again.
- *"the agent stopped sending data"*: the PC was off or lost the network for 12 hours.
- *"N file(s) skipped (locked/changed/inaccessible)"*: not an error. Those files were in use. They are picked up by the next backup.
- Not enough disk space on the server: free some space or lower *Copies to keep*.

## A backup is slow
Read the timings in the job message. A first backup sends everything; later ones are much faster. On a mechanical disk set `HashThreads` to 1.

## Can I stop a backup?
Yes, from the **Jobs** page or the taskbar tool. See [Using the web interface](Using-the-Web-Interface).

## Can I lose my backups if Ursavault disappears?
No. Each backup is a standard VHDX image of an NTFS volume that Windows (or Linux) can open directly. See [How backups work](How-Backups-Work).

## Does it work on Linux or macOS?
The server does (it runs in Docker). The agent is for **Windows** only.

## How much disk space do I need?
About the size of the data times the number of copies you keep, because there is no deduplication between backups. Use *Copies to keep* to limit it.

## Does it encrypt my backups?
No. See [Security](Security).

## Windows SmartScreen blocks the installer
The programs are not code-signed. Click *More info*, then *Run anyway*, after checking the zip against `SHA256SUMS.txt`.

## How do I update?
Update the **server first**, then the agents. See [Server installation](Server-Installation) and [Agent installation](Agent-Installation).

## Where do I report a problem?
Open an issue on the [releases repository](https://github.com/FrankJacket/Ursavault-releases/issues) and include the job message and the version.
