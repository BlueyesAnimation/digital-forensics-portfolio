# Correlating SQLite WAL artefacts and assessing tool effects

In this self-directed Android 13 laboratory investigation, I cross-checked
SQLite WAL frames, a historical record and filesystem timestamps. After
SQLite opened a disposable working copy, the main database changed and
the WAL and SHM files disappeared. The acquired files retained their
recorded SHA-256 hashes.

[Download the full laboratory report (.docx, Portuguese)](./Relatorio_Modulo_5_Android_DFIR.docx?raw=true)
