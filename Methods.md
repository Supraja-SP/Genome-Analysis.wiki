## Reads Preprocessing (Trimmomatic)
The raw data for this study was obtained from the SRA repository, NCBI. Since the sequence data is huge and is computationally challenging to download, trimmed DNA reads and untrimmed RNA reads were provided in fastq format. To begin the analysis quality check needs to be performed on raw reads and then subjected to trimming to remove the adapter sequences added by Illumina sequencing.

Input:
* RNA reads of both forward and reverse sequences in fastq.gz format

Parameters: Refer to the [manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
* LEADING:3
* TRAILING:3
* SLIDINGWINDOW:4:15
* MINLEN:36
* ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10

Output:
* Trimmed RNA reads in fastq.gz format