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

### FASTQC data of DNA trimmed:
The below image is "Per base sequence quality" result which allows  
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/9325d7f1-81ca-47b6-a9fe-111d6830005d)
