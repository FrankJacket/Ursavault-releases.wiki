# Full machine backups

A **Full machine** plan makes an image of every internal disk of the PC, so the whole computer (Windows, programs, settings, files) can be rebuilt on the same PC with a new disk, or on another PC.

## What the agent does
1. Reads the disk layout and takes a **VSS snapshot** of every NTFS volume that has a drive letter, so the PC can be used during the backup.
2. Sends each internal disk to the server: the partition table and boot area, the EFI and recovery partitions as they are, and only the **used clusters** of the NTFS volumes. Empty blocks are not sent.
3. The server writes one VHDX per disk and, before accepting the backup, opens every image like a mounted drive to check it. A backup that fails this check is rejected.

Result on the server: `backups/<HOST NAME>/<date>_v<n>_machine/` with `disk0.vhdx`, `disk1.vhdx`... Each image can be mounted on Windows to copy files out, or attached to a Hyper-V VM to test. Each backup also holds `disk0.blocks` (hashes used by the next incremental backup).

## Limits
- After a first full image, the next runs are **incremental at block level**: the agent still reads the used space, but only sends the 1 MiB blocks that changed. The server starts from a copy of the previous image and updates it, so every backup is still a complete image that you can mount or delete on its own.
- Disk space: with a backup folder on **Btrfs, XFS or ZFS 2.2+** (Linux server), unchanged blocks are shared between copies and cost nothing. On other file systems each copy takes the full used space: set **Copies to keep** according to your disk space.
- A new full image is written when the previous one is missing or has grown much larger than its data, the disk size changed, or the agent is older.
- Supported: internal GPT or MBR disks with 512-byte sectors. Skipped, and reported in the job message: USB disks, Storage Spaces, dynamic disks and 4K-native disks.
- Non-NTFS partitions, the EFI partition and recovery partitions are copied as they are, without a snapshot: fine when quiet, only crash-consistent when busy.
- **BitLocker** volumes are captured decrypted. A restored disk is not BitLocker-protected until you turn it on again.
- The snapshots of several volumes are taken one after the other, not at the same instant.

## Getting single files back
On the **Restore** page, **Browse / restore files** on a full machine backup opens the volumes (`C:`, ...) read from the images. Tick files or folders and restore them to a running PC. Hidden and system items are listed. Links, cloud placeholders, permissions and empty folders are not restored.

## Recovering a whole PC (USB key)
A bootable Windows PE USB key restores a full machine backup onto a PC: the same PC with a new disk, or another PC. You start the PC from the key, choose the backup and a target disk for each backed-up disk, and type `ERASE` to confirm. The key then streams the images back, adapts the partition table to the target disk, and rebuilds the boot files.

Things to know:
- The target disk is **erased completely**.
- Start the PC in the same firmware mode as the original: UEFI for GPT disks, legacy for MBR disks.
- A new PC may need storage or network drivers added to the key.
- After the first start, turn BitLocker back on, extend the last volume if the disk is larger, and expect Windows to ask for reactivation on new hardware.
- Restoring takes roughly one hour per 400 GB at 1 Gb/s.
- The recovery tool has been tested by the author with the published ISO. Hardware varies, so try a first recovery on a spare disk or in a virtual machine before you depend on it.

### Making the key
The [`recovery-iso-latest` release](https://github.com/FrankJacket/Ursavault-releases/releases/tag/recovery-iso-latest) provides `Ursavault-Recovery.iso`, a generic Windows PE image that contains no server address and no key. Nothing needs to be installed except [Rufus](https://rufus.ie):
1. In Rufus, select the ISO, choose partition scheme **MBR** and file system **FAT32**, then start. This erases the USB key.
2. On the key, create `\Ursavault\recovery.json` with your `ServerUrl` and `EnrollmentKey`. You can also skip this: the tool asks for them at start and saves them on the key.
3. Network or storage drivers that Windows PE lacks go in `\Ursavault\Drivers\WinPE` on the key.

Balena Etcher does not work for this: it writes the image read-only and the key does not start on UEFI PCs. The ISO uses a US keyboard layout. For another layout, or drivers built into the image, build the key with `Build-RecoveryMedia.ps1` (it needs the Windows ADK and its Windows PE add-on); see the repository README.
