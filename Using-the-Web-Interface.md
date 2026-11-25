# Using the web interface

The menu has five pages: **Dashboard**, **Devices**, **Backup plans**, **Jobs** and **Restore**. The menu also lets you switch between the Light and Dark themes.

## Dashboard
Devices online, number of plans, jobs queued and running, failures in the last 24 hours, and the space used by the backups.

## Devices
**Windows agent** (top of the page): downloads the agent kept by the server, with the command that installs it. The server looks for a new agent version once a day at 01:00 (server time, see `TZ`), and at start-up only while it has none.

Below, every PC whose agent has contacted the server, with its agent version. When the server has a newer agent, **Upgrade to ...** queues the upgrade of that device (see [Agent installation](Agent-Installation#update)). A device is *online* when it was heard from in the last 90 seconds (an agent running a long job still counts, because progress reports act as a heartbeat).

**Deleting a device**: the *Delete* button at the end of a row removes the device for good. A dialog first shows what will go: the number of plans, backups and job-history entries, and the space the backups use on the server. You must type the device's host name to confirm. The deletion removes the device, its plans, its jobs and backups (records and files), including its whole `backups/<HOSTNAME>/` folder (VHDX images, disk images of full machine backups). It cannot be undone. It is refused while one of the device's jobs is running or being finished (cancel it on the Jobs page first). If some files cannot be deleted (for example an image still mounted), the device and its remaining backups are kept and the error is shown. If the agent is still installed and running on the PC, it registers again as a new, empty device on its next contact: uninstall the agent first (`Uninstall-Agent.ps1`).

## Backup plans
A plan says what to back up on one device, and when.

| Field | Meaning |
|---|---|
| Name, Device | The plan's name and the PC it runs on. |
| What to back up | **Files** (folders) or **Full machine** (all internal disks, see [Full machine backups](Full-Machine-Backups)). |
| Folders to back up | One per line, for example `C:\Users` or `D:\Photos`. |
| Exclusions | One per line, with wildcards: `*.tmp`, `*\node_modules\*`. |
| Skip folders synchronised with cloud storage | Leaves out OneDrive, Google Drive, Dropbox, iCloud Drive, Box, MEGA and similar folders (see below). |
| Copies to keep | After each successful backup, only the newest N copies are kept and older ones are deleted. `0` keeps everything. |
| Schedule | **Manual**, **Weekly** (tick the days and a time) or **Once** (a date and time). |
| Enabled | A disabled plan never runs on its own. |

Notes:
- Times are in the **server's** time zone (the `TZ` setting).
- If the server was down at the scheduled time, the backup runs once when it restarts. A plan is never queued twice while a job for it is still waiting or running.
- Editing a plan never triggers an immediate backup.

### Cloud-synchronised folders
With *Skip folders synchronised with cloud storage*, the agent detects the sync folders of every user profile (OneDrive, iCloud Drive, Dropbox, Box, the Google Drive drive, MEGA, pCloud, Nextcloud...) and does not enter them. The job message says how many were skipped. Detection is best effort. With OneDrive "Known Folder Backup", Desktop, Documents and Pictures live inside OneDrive and are therefore skipped. Files that are cloud placeholders (not downloaded) are always skipped.

## Jobs
Every backup, restore and clean-up the server hands out. A job that is running shows its phase, the current file, files and bytes, percentage and time left, refreshed every second. When it finishes, the message summarises where the time went, for example:

`scan 2 s, hash 12 s (3,400 files), file list 1 s, upload 40 s (3,400 files, 850 MB) | image updated copy, finished in 9 s`

Statuses: **Queued**, **Running**, **Finalizing** (the server is completing the image), **Success**, **Failed**, **Cancelled**.

### Cancelling a backup
Click **Cancel backup** on a running job (or the icon on a queued one), or use the taskbar tool on the PC. After you confirm, the backup stops and the unfinished image and its records are deleted. The job stays in the history as *Cancelled*. Restores cannot be cancelled.

### Cleaning the history
Finished jobs (success, failed or cancelled) can be deleted one by one, by selection or all at once. This only removes history lines: backups and their images are not affected.

## Restore
Backups are grouped by device, with the number of backups and the space they use.

- **Browse / restore files** opens a file browser in a popup (or a tab if your browser blocks popups). Open folders to load their content, tick files and folders (a ticked folder restores everything inside it), choose the destination folder on the PC and click **Restore selected**. Files land under `<destination>\<drive>\...` with their original dates.
- **Restore all** restores a whole file backup.
- **Delete** removes a backup for good: its image and its records. It is refused while a restore of that backup, or a backup of the same plan, is waiting or running.

Restores are streamed from the server to the agent: the PC must be online.

For a full machine backup, you can browse and restore single files the same way, but there is no "Restore all": use the recovery USB key (see [Full machine backups](Full-Machine-Backups)).
