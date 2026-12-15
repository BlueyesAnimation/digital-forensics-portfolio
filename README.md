# Digital Forensics Portfolio

I am Carlos Gaspar Esteves Veloso. This portfolio presents 19 self-directed digital forensics laboratory investigations across Windows, NTFS and Android.

The index summarises each investigation in English. The full laboratory reports are written in Portuguese.

## Contents

- [Windows and NTFS](#windows-and-ntfs)
- [Android](#android)

## Windows and NTFS

### [Investigating NTFS MACB timestamps and indicators of timestomping](./windows/macb-timestamps/README.md)

Compared ordinary file operations with a controlled timestamp change. Reconciled local and UTC times and assessed discrepancies between the two NTFS timestamp sets.

### [Reconstructing a file lifecycle with the NTFS USN Journal](./windows/usn-journal/README.md)

Reconstructed the creation, rename, modification and deletion of a test file from NTFS change records. Correlated the entry and sequence references to follow the same object across its change of name.

### [Analysing Windows authentication events with Log Parser](./windows/event-log-forensics/README.md)

Queried Windows Security EVTX records to filter successful logons, group events by account and interpret logon type and loopback addresses. Distinguished event counts from distinct sessions.

### [Correlating LNK files and Jump Lists after file deletion](./windows/lnk-jump-lists/README.md)

Matched a surviving shortcut to a Notepad Jump List entry using the target path, volume serial number and NTFS reference. Compared timestamp representations across two parsers and documented an unresolved difference.

### [Investigating Windows persistence artefacts and process creation](./windows/persistence-artefacts/README.md)

Examined Windows autostart entries with Autoruns and correlated Registry artefacts with observed process creation in a controlled laboratory. Assessed the evidence needed to determine whether an entry warrants further investigation.

### [Reconstructing deletion metadata from the Windows Recycle Bin](./windows/recycle-bin/README.md)

Interpreted a Recycle Bin metadata record to identify a CSV file’s former path, size and recorded deletion time. Correlated the per-user folder with a Windows account SID while preserving the limits of attribution.

### [Reconstructing historical folder references with Windows ShellBags](./windows/shellbags/README.md)

Parsed live Registry ShellBags to examine references to an unavailable drive, directories within a ZIP archive and folders absent from their recorded paths. Compared historical artefacts with the current filesystem state.

### [Finding residual directory entries in NTFS $I30 index slack](./windows/ntfs-i30-index/README.md)

Exported and parsed an NTFS directory index and compared active entries with two residual records in index slack. Identified metadata consistent with the earlier presence of a deleted test file.

### [Interpreting Windows SRUM application resource telemetry](./windows/srum/README.md)

Extracted the SRUM database and its associated Registry hive, parsed seven CSV outputs and interpreted background resource use for a Windows process. Assessed the scope of aggregated SRUM telemetry during forensic triage.

## Android

### [Investigating file deletion and residual data on Android ext4](./android/ext4-file-deletion/README.md)

Compared two emulator states to trace changes to a directory entry, inode and allocation bitmap. Verified that the bytes of one freed block remained identical.

### [Analysing SQLite WAL and checkpoint behaviour on Android](./android/sqlite-wal-checkpoint/README.md)

Compared the isolated database with the database and its sidecar files. Traced the change from one visible record to three after a controlled checkpoint.

### [Examining a deleted SQLite record in a historical WAL page](./android/sqlite-deleted-record/README.md)

Located a deleted test record in a historical page and validated its fields in a reconstructed working copy. Rechecked the hashes of the acquired artefacts.

### [Assessing an Android laboratory app with OWASP references](./android/owasp-app-assessment/README.md)

Reviewed the debug APK, manifest, signing, storage and component configuration. Recorded the scope and limits of the checks against OWASP mobile security guidance.

### [Correlating SQLite WAL artefacts and assessing tool effects](./android/sqlite-wal-timeline/README.md)

Cross-checked WAL structure, historical records and filesystem timestamps. Documented changes caused by opening a disposable copy and their implications for forensic interpretation.

### [Correlating Android Logcat, package metadata and UsageStats](./android/system-artefacts/)

Reconstructed controlled activity transitions and compared installation metadata, an acquired APK and usage events. Documented the time and process-attribution limits.

### [Tracing Android SharedPreferences in private app storage](./android/shared-preferences/README.md)

Compared a test preference across installation, launch and controlled interaction. Verified the resulting XML changes against Logcat, binary comparisons and hashes.

### [Reconstructing Android notification activity](./android/notification-activity/README.md)

Correlated a notification’s publication, alert, visibility and cancellation using a common event key. Compared the event log with the active notification list.

### [Correlating Android network traffic and Chrome artefacts](./android/network-traffic/README.md)

Compared DNS and TLS evidence with browser history and per-app network accounting. Assessed what the encrypted traffic and aggregate counters could support.

### [Integrating Android UsageStats, browser and network evidence](./android/integrated-usagestats/README.md)

Decoded UsageStats protobuf records and identified 22 selected events without individual timestamps. Used the browser and network sources to contextualise the activity timeline.
