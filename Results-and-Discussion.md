# Reads preprocessing (FASTQC) 

### 1. What is the structure of a FASTQ file?

```@SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101```
```TCTGTTTTGAGTTTTTTATTCCTCGATGCCGTGTAGTTTCGCTTTTTACCACCCTTGTACTCACATGTGCATTCCGAGCATTCCAAGTGAATTGTCTCTCT```
```+SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101```
```BCCFDFFFHHHHHJJJJJJJIJJJJJJJJJJDHHIIJJJJJJJJJJJJJICGIIIJIHGHHHHHFFFFFFEEEEEEDDDDDDDEEDDCDDEFEDDEDDDDD```

* First line - Header - which starts with the "@" symbol and includes information about the read. In this case, the header is "@SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101".
* Second line - DNA sequence - which consists of a string of letters that represent the nucleotides (A, C, G, and T). In this case, the sequence is "TCTGTTTTGAGTTTTTTATTCCTCGATGCCGTGTAGTTTCGCTTTTTACCACCCTTGTACTCACATGTGCATTCCGAGCATTCCAAGTGAATTGTCTCTCT".
* Third line - Separator line - which starts with the "+" symbol and may optionally include the same header information as the first line. In this case, the separator line is "+SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101".
* Fourth line - Quality scores - which represent the confidence in each base call in the DNA sequence. Quality scores are typically represented as ASCII characters, with higher scores indicating higher confidence. In this case, the quality scores are "BCCFDFFFHHHHHJJJJJJJIJJJJJJJJJJDHHIIJJJJJJJJJJJJJICGIIIJIHGHHHHHFFFFFFEEEEEEDDDDDDDEEDDCDDEFEDDEDDDDD"

### 2. How is the quality of the data stored in the FASTQ files? How are paired reads identified?

### Data storage
The fastqc data is obtained in html format containing the summary report of per base statistics. The file contains sequences and phred scores assigned to each of them in ASCII characters. Since the data is paired - second line containing the DNA sequence would have reverse reads, containing the same headers in the same order. For example: SRR4342129_1-forward and SRR4342129_2-reverse are paired reads.

### FASTQC data:
* The below image is "Per base sequence quality" result obtained from fastqc.html which provides measure of the accuracy of the base call at each position in the sequence, indicating the probability that the base call is correct. The higher the Phred score, the lower the error probability and the greater the confidence in the base call. 


### DNA trimmed result:
The reads are of good quality since the score is higher than 30 and the base calls lie in green are with high confidence. Example: SRR4342129
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/9325d7f1-81ca-47b6-a9fe-111d6830005d)

### RNA untrimmed result:
The quality scores appear to drop going from the beginning toward the end of the reads, this maybe due to phasing or signal decay in the Illumina sequencing. Example: SRR4342137

![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/8f55aa0e-adb3-4005-9da8-cdb3f3b522db)

### RNA trimmed result:
The reads have been trimmed and adapter sequences and the low quality reads have been filtered out, hence the quality is improved. Example: SRR4342137
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/b78f4516-7378-45f5-ade3-604684985808)

### 3. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

* The issues such as adapter contamination, sequence duplication, low base quality scores will cause hinderance in downstream analysis. They might arise due to:
* Contamination by sequencing adapters: Sequencing adapters are used to speed up the sequencing process, but occasionally, during library preparation, they can ligate to genomic DNA or cDNA fragments, resulting in adapter contamination in the sequencing data. 
* Sequences that are overrepresented in the sequencing data may be the result of PCR artifacts or contamination with foreign DNA or RNA.
* Sequence duplication can influence subsequent analyses, such as variant calling or transcript quantification, when it occurs in high numbers during PCR amplification or sequencing.
* Base calls of low quality can be an indication of problems with the sequencing chemistry, depth, or sequencing errors.

# Reads preprocessing (Trimmomatic)
