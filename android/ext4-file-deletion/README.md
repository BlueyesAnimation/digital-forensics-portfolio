# Investigating file deletion and residual data on Android ext4

In this self-directed Android 13 laboratory investigation, I compared
directory entries, inode metadata and the allocation bitmap before and
after deleting a test file. The bitmap marked the block as free after
deletion, while a byte-by-byte comparison showed that the 4,096 bytes
at that address remained unchanged across both acquisitions.

[Download the full laboratory report (.docx, Portuguese)](./Relatorio_Modulo_1_EXT4_Analise_Forense.docx?raw=true)
