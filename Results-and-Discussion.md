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

* Since the data is paired - second file is created with the reverse reads, containing the same headers in the same order.

### 2. How is the quality of the data stored in the FASTQ files? How are paired reads identified?

### FASTQC data:
The below image is "Per base sequence quality" result which provides information about the confidence level of the base calls in a DNA or RNA sequencing experiment. It is a measure of the accuracy of the base call at each position in the sequence, indicating the probability that the base call is correct. Per base sequence quality is reported as a Phred score, which is a logarithmic measure of the error probability. The higher the Phred score, the lower the error probability and the greater the confidence in the base call. 

### DNA trimmed result:
The reads are of good quality since the score is higher than 30 and the base calls lie in green are with high confidence. Example: SRR4342129
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/9325d7f1-81ca-47b6-a9fe-111d6830005d)

### RNA untrimmed result:
The reads are not of good quality since at the end of the sequence the base call decreases drastically.
Example: SRR4342137
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/8f55aa0e-adb3-4005-9da8-cdb3f3b522db)

### RNA trimmed result:
The reads have been trimmed and adapter sequences have been removed hence the quality is improved and is of good quality. Example: SRR4342137
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/b78f4516-7378-45f5-ade3-604684985808)

