# Analysing SQLite WAL and checkpoint behaviour on Android

In this self-directed Android 13 laboratory investigation, I compared the
main SQLite database with the database and its WAL and SHM files. Before
a controlled checkpoint, the main file alone showed one record and the
full set showed three. After the checkpoint, all three records were
visible in the main file alone.

[Download the full laboratory report (.docx, Portuguese)](./Relatorio_Modulo_2_DFIR_SQLite_WAL_Checkpoint%281%29.docx?raw=true)
