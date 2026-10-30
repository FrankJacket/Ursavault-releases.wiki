# How backups work

## A file backup, step by step
1. **The agent asks for work.** The server has a job waiting (started by hand or by the schedule).
2. **Scan.** The agent lists the files of the chosen folders.
3. **Fingerprints.** It computes a SHA-256 fingerprint of each file whose size or date changed since last time. Unchanged files are not read again.
4. **File list.** It sends the complete list (path, size, date, fingerprint) to the server.
5. **Upload.** The server tells the agent which contents it does not already have, and the agent sends only those. Small files (up to 4 MB) travel in bundles, one request for many files. Larger files travel one by one. The server checks each content's fingerprint as it arrives, so a file that changed while it was being read is never stored wrongly.
6. **Finishing.** The server completes the image: it adds the files that needed no upload (a renamed file, a duplicate), removes the files that are gone and registers the backup.

The work follows the **amount of change**, not the size of the data: a second backup of a large, mostly unchanged folder is quick.

## Where the data goes
Each backup is **one VHDX image** (a virtual disk with an NTFS volume) on the server, in `<data>/backups/<HOST NAME>/<date>_v<number>.vhdx`. The catalog (`backup.db`, SQLite) only holds the list of devices, plans, jobs, backups and their file lists.

- Every image is a **complete, independent snapshot**: deleting one never affects the others.
- Nothing is written to a temporary folder: the server writes into the image while the data arrives, so a backup needs no extra disk space for staging.
- There is **no deduplication between backups**: N copies take about N times the size of the data. *Copies to keep* is what controls disk use.
- An image is at most 2 TB.
- If the server is restarted during a backup, that backup fails and has to be run again. A backup whose agent is silent for 12 hours is abandoned.

### Opening an image yourself
The images are ordinary files. On Windows, double-click one to mount it, or:

```powershell
Mount-DiskImage -ImagePath <file.vhdx> -Access ReadOnly
```

On Linux: `qemu-nbd --read-only --connect=/dev/nbd0 <file>` then `mount -o ro /dev/nbd0p1 /mnt`. This means your data is never locked inside BearBackup.

## What is not backed up
- Files that are locked or unreadable at the time are skipped and counted in the job message.
- Links (junctions, symbolic links), cloud placeholders and Windows-compressed system files hold no content of their own and are skipped.
- Permissions (ACLs) and alternate data streams are not restored.

## Tuning the speed
- Use `HashThreads = 1` on a mechanical disk.
- Raise `UploadThreads` on a fast network with many large files.
- The job message shows the time of each phase, which tells you where to look.
