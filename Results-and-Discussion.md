## Reads preprocessing (FASTQC)

1. What is the structure of a FASTQ file?

* First line - Header - which starts with the "@" symbol and includes information about the read. In this case, the header is "@SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101".

* Second line - DNA sequence - which consists of a string of letters that represent the nucleotides (A, C, G, and T). In this case, the sequence is "TCTGTTTTGAGTTTTTTATTCCTCGATGCCGTGTAGTTTCGCTTTTTACCACCCTTGTACTCACATGTGCATTCCGAGCATTCCAAGTGAATTGTCTCTCT".

* Third line - Separator line - which starts with the "+" symbol and may optionally include the same header information as the first line. In this case, the separator line is "+SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101".

* Fourth line - Quality scores - which represent the confidence in each base call in the DNA sequence. Quality scores are typically represented as ASCII characters, with higher scores indicating higher confidence. In this case, the quality scores are "BCCFDFFFHHHHHJJJJJJJIJJJJJJJJJJDHHIIJJJJJJJJJJJJJICGIIIJIHGHHHHHFFFFFFEEEEEEDDDDDDDEEDDCDDEFEDDEDDDDD"
***

***
