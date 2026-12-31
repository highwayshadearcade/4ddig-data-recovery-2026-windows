<p align="center"><img src="screenshots/logo.png" alt="Tenorshare 4DDiG 11.1.7 logo" width="96"></p>
<h1 align="center">Tenorshare 4DDiG 11.1.7</h1>
<p align="center">Windows data recovery app that scans drives, USB sticks, memory cards and NAS shares for deleted or formatted files, with free preview before you pay</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-Apache-2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-11.1.7-informational">
</p>

<p align="center">
  <a href="https://software-expert.cv/download_4ddig-data-recovery-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

Tenorshare 4DDiG is Windows data recovery software, and the vendor lists version 11.1.7 as its current release, dated December 2026. The program aims at one job: find files that were deleted, formatted away, lost to a bad partition table or left behind by a crashed system, then write them out somewhere safe. The vendor counts more than 2000 file types in its recovery list and names the sources it reads: internal and external hard drives, SSDs, USB sticks, SD cards, NAS shares, encrypted drives, the Recycle Bin and cloud storage. NAS recovery covers hardware from Synology, QNAP, ASUSTOR and Buffalo, which the vendor added in this release.

The first window is a device picker titled Select a location to start searching. Local drives sit at the top as tiles with capacity and file system printed on them, and the Specialized Data Recovery column below offers Recycle Bin, Select Folder, Windows Backup, Crashed PC, NAS, Desktop and Disk Image entries. A scan can be a quick pass or an advanced one; when it finishes, the results window lists files in a tree by category (Photos, Videos, Documents, Audio, Archives, Emails and so on) with columns for type, size, modified date and path, plus filters and a preview pane so you can check a file before restoring it. Everything runs read-only, so the scan does not write to the disk you are trying to rescue. The free version scans and previews everything and restores up to 2 GB; past that a licence is needed. This page covers the Windows edition: requirements, features, workflow, two real screenshots of the device picker and the scan results, and a short FAQ. The buttons above lead to our own download page.

## Screenshots

![Tenorshare 4DDiG main window asking to select a location, with local drive tiles and the Specialized Data Recovery column](screenshots/4ddig-2026-main-window.png)

![Tenorshare 4DDiG scan results after an advanced scan, listing recovered files by type with size, modified time and path](screenshots/4ddig-2026-scan-results.png)

<p align="center">
  <a href="https://software-expert.cv/download_4ddig-data-recovery-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **Recovery from drives, cards and NAS:** Scans internal and external HDDs, SSDs, USB flash drives, SD and memory cards, encrypted volumes, NAS shares from Synology, QNAP, ASUSTOR and Buffalo, and the Recycle Bin.
- **2000+ file types:** Photos, videos, documents, audio, archives, emails and other formats are sorted into categories in the results tree with filters for type, date and size.
- **Free scan and preview:** Scanning and previewing cost nothing, and the free tier restores up to 2 GB, so you can open a file and confirm it is intact before buying a licence.
- **Read-only recovery:** The vendor states the tool scans and copies in read-only mode, so the scan does not overwrite or modify data on the affected drive.
- **Crashed PC and Windows Backup paths:** Specialized entries for Crashed PC, Windows Backup and Disk Image let you point the tool at a backup image or a machine that will not boot from its own disk.
- **Partition and formatted volume recovery:** The scanning engine rebuilds the file list from raw sectors when the file system is missing, which covers formatted drives, deleted partitions and RAW volumes.
- **AI-assisted recovery in 11.1.7:** The release notes for 11.1.7 list AI-powered recovery for photos, videos and documents on top of the standard scan engine.
- **Repair toolbox:** A separate File Repair section in the same suite fixes damaged photos, videos and documents, and the vendor also ships partition manager and duplicate-file tools.

## How it works

1. Press a download button on this page and save the installer from the landing page, then run it. The setup is small and installs to the system drive.
2. Open 4DDiG. The main window lists local drives and devices; if the disk is missing from Explorer, use the Refresh button and the drive-not-showing-up help link under the list.
3. Pick the drive, the Recycle Bin, or one of the specialized entries (Crashed PC, NAS, Disk Image), then start the scan. The advanced scan takes longer and digs through sectors when the file system is damaged.
4. When the scan ends, browse the tree by file type, filter by date or size, and click any file to preview it before restoring anything.
5. Select the files you want and choose an output folder on a different drive, so the recovered data is not written back over the space it came from.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 11, 10, 8 or 7 (Windows 7 is supported up to version 11.0.7), 32-bit and 64-bit | Windows 11 x64 |
| Processor | 1 GHz or faster, 32-bit or 64-bit | Multi-core Intel or AMD CPU |
| Memory (RAM) | 512 MB | 4 GB or more for deep scans of large drives |
| Disk Space | 200 MB free for the program | A separate drive with room for the recovered files |
| File Systems | NTFS, FAT32, FAT16, exFAT, EXT4, EXT3, EXT2, HFS and HFS+ | NTFS for internal Windows drives |
| Other | Administrator rights for scanning physical disks and reading system areas | Second disk or USB drive to restore files onto |

## Compatibility

- Windows 11, 10, 8 and 7 in 32-bit and 64-bit builds, with Windows 7 supported up to version 11.0.7
- File systems: NTFS, FAT32, FAT16, exFAT, EXT4, EXT3, EXT2, HFS and HFS+
- Storage types: internal and external hard drives, SSDs, USB flash drives, SD cards, phones and cameras via drive letter, NAS shares and disk images
- NAS vendors named in 11.1.7: Synology, QNAP, ASUSTOR and Buffalo
- Interface translated into 16 languages, including English, German, French, Spanish, Portuguese, Russian, Japanese, Korean, Arabic, Turkish, Dutch, Indonesian, Thai and both Chinese scripts

## FAQ

<details>
<summary>Where do the download buttons take me?</summary>

To our own download page for 4DDiG. The vendor hosts the installer on its download server. This page is an independent reference and is not the official store.

</details>

<details>
<summary>Which version does this page describe?</summary>

Version 11.1.7, dated December 2026 on the vendor's product page. Windows 7 machines are limited to version 11.0.7.

</details>

<details>
<summary>Is 4DDiG free?</summary>

Scanning and previewing are free. The free tier also restores up to 2 GB of data. Recovering more than that needs a paid licence.

</details>

<details>
<summary>Will scanning damage the drive?</summary>

The vendor states the scan runs in read-only mode and does not modify or overwrite the source data. Files should still be restored to a different disk than the one being scanned.

</details>

<details>
<summary>Can it recover files after a drive was formatted?</summary>

Yes, that is one of the listed scenarios. A deep scan reads the storage directly when the file system is gone. The chance of success drops as new data is written over the old clusters, so stop using the drive first.

</details>

<details>
<summary>Does it work with SD cards and USB sticks?</summary>

Yes. Removable media appear in the drive list like internal disks, and deleted or formatted cards are listed among the supported recovery cases.

</details>

<details>
<summary>What about NAS recovery?</summary>

Version 11.1.7 adds NAS recovery and names Synology, QNAP, ASUSTOR and Buffalo. The NAS has to be reachable from the Windows machine running 4DDiG.

</details>

<details>
<summary>What are the system requirements?</summary>

Windows 11, 10, 8 or 7 in 32-bit or 64-bit builds, a 1 GHz processor, 512 MB of RAM, 200 MB of free disk space and administrator rights for disk access.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cv/download_4ddig-data-recovery-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the Apache-2.0 License. Copyright (c) 2026 Nikita Volkov.
