Investigating NTFS MACB timestamps and indicators of timestomping
Windows and NTFS digital forensics laboratory · Carlos Gaspar Esteves Veloso
Investigation question
How do ordinary file operations and a controlled timestamp change affect the evidence available to an NTFS investigator? I compared four test files to see which timestamp patterns could be explained by known operations and what additional context the Master File Table (MFT) could provide.
Method
1. I created and edited a text file in Windows using PowerShell. I then copied it using Windows Explorer and PowerShell and compared the timestamps shown in the lab records.
2. I used a fourth test file to observe the effects of a controlled timestamp change. This gave me a known operation against which to interpret the resulting metadata.
3. I used FTK Imager to obtain a laboratory copy of the $MFT. I parsed that copy with analyzeMFT, exported the results to CSV and inspected the test-file records in Timeline Explorer.
4. I compared the timestamps in $STANDARD_INFORMATION ($SI) and $FILE_NAME ($FN). I checked the Windows time zone in PowerShell and reviewed the timestamp conversion in the analyzeMFT source code before comparing local times with UTC.
The MACB fields considered were content modification (M), last access (A), change to the MFT record (C) and creation (B). The file-operation table records B, M and A. The parsed MFT view also shows entry-time columns.
Findings
Ordinary file operations
Operation	Creation (B)	Modification (M)	Last access (A)
Create the original	11:23	11:23	11:23
Edit its contents	11:23	11:29	11:29
Copy with Windows Explorer	11:40	11:29	11:40
Copy with PowerShell	11:47	11:29	11:47


Local times on 17 October 2026, transcribed from the lab report at minute precision.

Both copies had a modification time earlier than their creation time. Each copy had a new creation time and retained the source file's modification time. The known copy operations explain the apparently unusual order of events.
Controlled timestamp change
The fourth file initially showed a creation time of 11:52 on 17 October 2026. After the controlled change, the recorded creation and modification times both showed 12:00 on 15 June 2024 in the local-time view. The reported last-access value remained at 11:52 on 17 October 2026.

The parsed MFT view showed that the creation and modification dates in $SI reflected the June 2024 change, while those fields in $FN still showed October 2026. The archived screenshot truncates several cells, so the comparison uses the visible dates. The laboratory sequence provides the context linking this discrepancy to the controlled change.
Time-zone reconciliation
The lab report records a pair of timestamps for the fourth file at 11:52 local time and 10:52 UTC. The Windows time-zone setting and the UTC conversion used by analyzeMFT account for the one-hour difference on that date. Comparing values on a common time basis avoids treating a display difference as a discrepancy in the underlying evidence.
Forensic interpretation and limitations
A modification time earlier than creation can result from copying. A discrepancy between $SI and $FN can justify further investigation. In a case with an unknown history, I would examine the surrounding file operations and corroborating artefacts before attributing intent.

The cause of the last-access result remained unresolved. The lab documents extraction and analysis of the MFT artefact. It does not document full-volume imaging or hash verification. The results describe the behaviour observed in this Windows laboratory exercise.
Skills demonstrated
Skill	Evidence from the investigation
Controlled forensic testing	Compared creation, editing and copying with a deliberate change on a separate test file.
NTFS artefact interpretation	Compared creation and modification dates across $SI and $FN in parsed MFT records.
Timeline interpretation	Reconciled local and UTC representations before comparing the recorded times.
Evidence assessment	Explained a plausible benign timestamp pattern and recorded an unresolved last-access result.

[Download the full laboratory report (.docx, Portuguese)](./Análise de MACB Timestamps e deteção de manipulação temporal.docx?raw=true)
