# Reads preprocessing (FASTQC) 

**1. What is the structure of a FASTQ file?**

```@SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101```
```TCTGTTTTGAGTTTTTTATTCCTCGATGCCGTGTAGTTTCGCTTTTTACCACCCTTGTACTCACATGTGCATTCCGAGCATTCCAAGTGAATTGTCTCTCT```
```+SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101```
```BCCFDFFFHHHHHJJJJJJJIJJJJJJJJJJDHHIIJJJJJJJJJJJJJICGIIIJIHGHHHHHFFFFFFEEEEEEDDDDDDDEEDDCDDEFEDDEDDDDD```

* First line - Header - which starts with the "@" symbol and includes information about the read. In this case, the header is "@SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101".
* Second line - DNA sequence - which consists of a string of letters that represent the nucleotides (A, C, G, and T). In this case, the sequence is "TCTGTTTTGAGTTTTTTATTCCTCGATGCCGTGTAGTTTCGCTTTTTACCACCCTTGTACTCACATGTGCATTCCGAGCATTCCAAGTGAATTGTCTCTCT".
* Third line - Separator line - which starts with the "+" symbol and may optionally include the same header information as the first line. In this case, the separator line is "+SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101".
* Fourth line - Quality scores - which represent the confidence in each base call in the DNA sequence. Quality scores are typically represented as ASCII characters, with higher scores indicating higher confidence. In this case, the quality scores are "BCCFDFFFHHHHHJJJJJJJIJJJJJJJJJJDHHIIJJJJJJJJJJJJJICGIIIJIHGHHHHHFFFFFFEEEEEEDDDDDDDEEDDCDDEFEDDEDDDDD"

**2. How is the quality of the data stored in the FASTQ files? How are paired reads identified?**

**Data storage**
* The fastqc data is obtained in html format containing the summary report of per base statistics. The file contains sequences and phred scores assigned to each of them in ASCII characters. 
* Since the data is paired - second line containing the DNA sequence would have reverse reads, containing the same headers in the same order. For example: SRR4342129_1-forward and SRR4342129_2-reverse are paired reads.

**FASTQC data:**
* The below image is "Per base sequence quality" result obtained from fastqc.html which provides measure of the accuracy of the base call at each position in the sequence, indicating the probability that the base call is correct. The higher the Phred score, the lower the error probability and the greater the confidence in the base call. 

**DNA trimmed result:**
The reads are of good quality since the score is higher than 30 and the base calls lie in green are with high confidence. Example: SRR4342129

![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/9325d7f1-81ca-47b6-a9fe-111d6830005d)

**RNA untrimmed result:**
The quality scores appear to drop going from the beginning toward the end of the reads, this maybe due to phasing or signal decay in the Illumina sequencing. Example: SRR4342137

![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/8f55aa0e-adb3-4005-9da8-cdb3f3b522db)

**RNA trimmed result:**
The reads have been trimmed and adapter sequences and the low quality reads have been filtered out, hence the quality is improved. Example: SRR4342137
![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/b78f4516-7378-45f5-ade3-604684985808)

**3. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

* The issues such as adapter contamination, sequence duplication, low base quality scores will cause hinderance in downstream analysis. They might arise due to:
* Contamination by sequencing adapters: Sequencing adapters are used to speed up the sequencing process, but occasionally, during library preparation, they can ligate to genomic DNA or cDNA fragments, resulting in adapter contamination in the sequencing data. 
* Sequences that are overrepresented in the sequencing data may be the result of PCR artifacts or contamination with foreign DNA or RNA.
* Sequence duplication can influence subsequent analyses, such as variant calling or transcript quantification, when it occurs in high numbers during PCR amplification or sequencing.
* Base calls of low quality can be an indication of problems with the sequencing chemistry, depth, or sequencing errors.

# Reads preprocessing (Trimmomatic)

**1. How many reads have been discarded after trimming?**

|     RNA Reads      |SRR4342137|SRR4342139|
|--------------------|----------|----------|
| Input read pairs   |1304686   |1213040   |
| Trimmed reads      |793925    |666644    |
| Discarded reads    |510761    |546396    | 

**2. How can this affect your future analyses and results?**
* Quantitatively there would significant reduction in the sequencing depth since most of the reads would be trimmed and this might have affect on expression studies
* In situations where gene expression levels are low, sequencing may or may not capture them, and the captured reads may have low confidence intervals. Consequently, during trimming, such reads may be identified as noise or low quality and subsequently discarded.

**3. How is the quality of your data after trimming?**
* Trimming the sequences eliminates low-quality read and adapter sequences while improving the quality of the read as a whole. 

**4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?**
* Reduce read contamination and noise in the data, according to the [manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) 
* LEADING: Cut bases off the start of a read, if below a threshold quality
* TRAILING: Cut bases off the end of a read, if below a threshold quality
* SLIDINGWINDOW: Performs a sliding window trimming approach. It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold.

# Metagenome assembly (MEGAHIT)
**1. What information can you get from the plots and reports given by the assembler (if you get any)?**
* A de Bruijn graph can be constructed for metagenome sequence by choosing an iterative k-mer steps and its split the original sequence into k-mer components. The graph is connected by pairing of k-mers with overlaps between the first k-1 nucleotides and the last k-1 nucleotides.
* Convert the k-mer file `~/intermediate_contigs` from fasta to fastg by using  `megahit_toolkit contig2fastg 99 k99.contigs.fa > k99.fastg` command that would be used to develop a graph in [Bandage](https://github.com/rrwick/Bandage)

**2.What intermediate steps generate informative output about the assembly?**
* k-mer strategy - designed for metagenomics assembly to recover low coverage sequence. 
* De Bruijn graphs - To comprehend the assembly process and spot potential problems, develop and visualize .
* Contig statistics - N50 value, number of contigs assembled, sizes of the min and max contigs, total number of bases.
* For example: SRR4342129 - `223007 contigs, total 149147075 bp, min 200 bp, max 131551 bp, avg 668 bp, N50 699 bp`

**3.How many contigs do you expect? How many do you obtain?**
* 223007 contigs - SRR4342129
* 216789 contigs - SRR4342133

**4.What is the difference between a ‘contig’ and a ‘unitig’?**
* A contig is a contiguous stretch of assembled DNA sequence that is derived from a single DNA fragment while a unitig is a sequence that spans a repeat region and can only be found once in the final assembly.

**5.What is the difference between a ‘contig’ and a ‘scaffold’?**
* A contig is a contiguous stretch of assembled DNA sequence without any gaps. A scaffold, on the other hand, is a set of contigs that are ordered and oriented based on paired-end or mate-pair information. A scaffold may contain gaps between the contigs, which are represented by N's in the sequence.

**6.What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**
* K-mers are contiguous sequences of length k that are obtained from the input reads that determines the level of complexity that the assembler can handle. 
* A small k-mer size (e.g., 21) will result in a more complex assembly and may not be able to resolve repeat regions, 
* Larger k-mer size (e.g., 91) will simplify the assembly but may miss small variations or errors in the data. 
* The optimal k-mer size depends on the size and complexity of the genome or metagenome being assembled, and the sequencing depth.

**7.Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
* The assemblers will include modules that applies k-mer based read error correction strategy by utilizing the de Bruijn graph algorithm. 
* It identifies and corrects errors in the input reads, such as single nucleotide errors and small insertions or deletions, before the assembly step. The corrected reads are then used as input for the assembly module of MegaHit.

**8.How different do different assemblers perform for the same data?**
* Due to variations in the techniques and algorithms each assembler employs, multiple assemblers may perform differently on the same data.

**9.Can you see any other letter apart from AGTC in your assembly? If so, what are those?**
* No I cannot see other letters, meaning the assembly has processed read correction and there are no ambiguities or missing base.

# Assembly Evaluation (MetaQuast)
|Assembly:SRR4342129|final.contigs|
|:----|:----|
|# contigs (>= 0 bp)|223007|
|# contigs (>= 1000 bp)|27107|
|# contigs (>= 5000 bp)|1117|
|# contigs (>= 10000 bp)|235|
|# contigs (>= 25000 bp)|26|
|# contigs (>= 50000 bp)|8|
|Total length (>= 0 bp)|149147075|
|Total length (>= 1000 bp)|53543017|
|Total length (>= 5000 bp)|9907516|
|Total length (>= 10000 bp)|4121323|
|Total length (>= 25000 bp)|1233552|
|Total length (>= 50000 bp)|631329|
|# contigs|98270|
|Largest contig|131551|
|Total length|101182384|
|GC (%)|46.87|
|N50|1059|
|N75|686|
|L50|24239|
|L75|54487|
|# N's per 100 kbp|0|

**1.What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**
* N50 and N90 are metrics are useful in evaluating the quality of an assembly because they indicate the length of the longest contigs and the proportion of the assembly that they cover. 
* N50 - length of the shortest contig that covers 50% of the total assembly length
* N90 - length of the shortest contig that covers 90% of the total assembly length. 
* Different measures are useful for different purposes such as completeness is a measure of the proportion of the genome that is present in the assembly, while the number of ORFs (Open Reading Frames) provides an indication of the gene content of the assembly, we cannot completely rely on type of method.

**2.How does your assembly compare with the reference assembly? What can have caused the differences?**
* Since our data is limited to a subset of the original dataset used in the article we have lesser number of contigs. 
* The article had obtained 28080 contigs above 3 kbp and the largest contig was under 495 kbp, while the largest contig obtained in our project is smaller than the largest contig in the primary assembly.

**3.Why do you think your assembly is better/worse than the public one?**
* Our assembly is more fragmented compared to the assembly mentioned in the [article](https://doi.org/10.1128/mBio.01017-17) and the fine-tuning parameters used for the assembling the contigs and the quality of raw reads has will cause the assembly to look inferior, but its not a bad assembly.

**4.When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. - Is this expected? - Does that mean your assembly is bad? Why?**
* Yes, it is predicted that not all contigs in a metagenomic assembly will map to the reference genomes, because any unknown or uncharacterized organisms or strains that may be present in the sample being sequenced can be excluded from the reference databases.

# Binning (Metabat)

|bin name|# contigs|
|:----|:----|
|bins_29_1|67|
|bins_29_2|229|
|bins_29_3|391|
|bins_29_4|387|
|bins_29_5|493|
|bins_29_6|1266|
|bins_29_8|58|
|bins_29_9|135|
|bins_29_10|171|
|bins_29_11|221|
|bins_29_12|231|
|Total contigs|3649|

**1.Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

* The contig coverage is the average number of reads that cover a particular nucleotide position in the contig.
* The Tetranucleotide frequency is the frequency of each combination of four nucleotides in the contig. 
* These two features are suitable to use because they can distinguish between contigs that belong to different genomes, which have different coverage and tetranucleotide frequencies.

**2.Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.**

|Contigs  |SRR4342129|
|:----|:----|
|Bins|3649|
|Metagenome|98270|
|Not binned|94621|

**3.Do the numbers add up? Is this expected? What does it mean?**

* Low sequencing coverage and Short contig length: The assembly was started with small dataset, and most of the contigs are less than 1kbp, hence metabat failed to confidently assign the contigs to genome bins.

* Complexity of the metagenome: Metagenomes are complex and moreover it contains genome of uncultivated bacteria which may be highly complex and may have overlaps, hence with different species and strains involved its difficult to accurately bin contigs based on coverage and composition alone.

# Bin Evaluation (CheckM)

The below information was obtained by running commands:

`checkm analyze /home/supraja/Genome_project/DNA_data/CheckM/CheckM_29_results/lineage.ms \
/home/supraja/Genome_project/DNA_data/MetaBat/bins29/bins_fa_files -x .fa \
/home/supraja/Genome_project/DNA_data/CheckM/analyse`

The below table can be fetched from `/home/supraja/Genome_project/DNA_data/CheckM/analyse/storage/bin_stats.tree.tsv` and the complete table for [SRR4342129](https://github.com/Supraja-SP/Genome-Analysis/blob/main/bin_29_stat.tsv) and [SRR4342133](https://github.com/Supraja-SP/Genome-Analysis/blob/main/bin_33_stat.tsv).

Example result for SRR4342129:

|bins of SRR4342129|Genome size|# contigs|N50 (contigs)|# scaffolds|N50 (scaffolds)|
|:----|:----|:----|:----|:----|:----|
|bins_29_1|227768|67|3265|67|3265|
|bins_29_2|1345474|229|6907|229|6907|
|bins_29_3|2244890|391|6267|391|6267|
|bins_29_4|1899168|387|5096|387|5096|
|bins_29_5|2369902|493|5109|493|5109|
|bins_29_6|5225122|1266|4091|1266|4091|
|bins_29_8|1469638|58|36784|58|36784|
|bins_29_9|451935|135|3190|135|3190|
|bins_29_10|825364|171|5053|171|5053|
|bins_29_11|1025444|221|4830|221|4830|
|bins_29_12|988886|231|4391|231|4391|

`checkm qa /home/supraja/Genome_project/DNA_data/CheckM/CheckM_29_results/lineage.ms \
/home/supraja/Genome_project/DNA_data/CheckM/analyse`

The complete qa table generated below can be found [here](https://github.com/Supraja-SP/Genome-Analysis/blob/main/bin29_qa.tsv)

|Bin Id|Marker lineage|Completeness|Contamination|Strain heterogeneity|
|:----|:----|:----|:----|:----|
|bins_29_6|root (UID1)|100|343.16|3.94|
|bins_29_10|k__Archaea (UID2)|94.21|83.82|38.61|
|bins_29_8|p__Euryarchaeota (UID3)|82.8|0|0|
|bins_29_3|k__Archaea (UID2)|80.61|58.46|58.62|
|bins_29_4|k__Bacteria (UID2565)|74.29|1.43|25|
|bins_29_5|k__Bacteria (UID1453)|65.73|3.58|33.33|
|bins_29_11|o__Actinomycetales (UID1663)|48.91|1.51|80|
|bins_29_12|o__Actinomycetales (UID1663)|48.83|2.07|40|
|bins_29_2|k__Bacteria (UID203)|32.76|0|0|
|bins_29_7|k__Bacteria (UID1453)|29.52|0.46|66.67|
|bins_29_9|k__Bacteria (UID203)|16.46|0|0|
|bins_29_1|root (UID1)|4.17|0|0|

The below graph can be obtained by using the [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/bin29_qa_plot.sh)

![bin_qa_plot](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/29bff72a-1428-4130-bf16-25f170a71779)

Example result for SRR4342133:

`checkm analyze /home/supraja/Genome_project/DNA_data/CheckM/CheckM_33_results/lineage.ms \
/home/supraja/Genome_project/DNA_data/MetaBat/bins33/bins_fa_files -x .fa \
/home/supraja/Genome_project/DNA_data/CheckM/analyse`

We will obtain bins and storage as two directories. Then run:

`checkm qa /home/supraja/Genome_project/DNA_data/CheckM/CheckM_33_results/lineage.ms /home/supraja/Genome_project/DNA_data/CheckM/CheckM_33_results/analyse`

The complete table generated below can be found [here](https://github.com/Supraja-SP/Genome-Analysis/blob/main/bin33_qa.tsv)

|Bin Id|Marker lineage|Completeness|Contamination|Strain heterogeneity|
|:----|:----|:----|:----|:----|
|bins_33_1|k__Bacteria (UID203)|100|281.69|3.12|
|bins_33_4|c__Gammaproteobacteria (UID4274)|99.18|1.35|14.29|
|bins_33_8|k__Bacteria (UID2565)|96.48|0|0|
|bins_33_12|k__Bacteria (UID203)|94.83|115.14|45.12|
|bins_33_7|k__Bacteria (UID2495)|94.51|0|0|
|bins_33_11|k__Bacteria (UID3187)|90.92|2.14|0|
|bins_33_21|k__Archaea (UID2)|87.86|101.99|36.09|
|bins_33_9|k__Bacteria (UID2495)|84.15|0.55|100|
|bins_33_19|k__Bacteria (UID203)|79.94|8.15|3.85|
|bins_33_20|o__Actinomycetales (UID1663)|72.76|1.62|50|
|bins_33_22|p__Euryarchaeota (UID3)|67.6|1.6|25|
|bins_33_2|o__Actinomycetales (UID1696)|67.1|15.37|9.62|
|bins_33_13|k__Bacteria (UID2565)|65.55|3.45|66.67|
|bins_33_14|k__Bacteria (UID3187)|58.94|15.28|18.52|
|bins_33_5|k__Bacteria (UID203)|38.79|3.45|50|
|bins_33_17|p__Euryarchaeota (UID3)|36.75|1.26|100|
|bins_33_10|k__Bacteria (UID203)|26.57|0|0|
|bins_33_3|k__Bacteria (UID203)|24.76|0|0|
|bins_33_15|k__Bacteria (UID203)|23.43|0|0|
|bins_33_18|p__Actinobacteria (UID1454)|19.45|0|0|
|bins_33_6|k__Archaea (UID2)|16.82|0|0|
|bins_33_16|k__Bacteria (UID203)|14.66|0|0|

The below graph can be obtained by using the [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/bin33_qa_plot.sh)

![bin_qa_plot](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/de24b029-b769-4bd2-b197-5f34fc704e1b)

**1.How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**
* CheckM calculates genome completion by comparing existing marker genes in the genome with a collection of conserved marker genes in a set of bacterial and archaeal genomes.
* Completeness score - percentage of these conserved marker genes that are present in the genome.
* Contamination score - percentage of marker genes that were found in multiple copies or in other genomes.
* While marker gene set is not universal, upto some extend it will reflect the completeness of the genome.

**2.What is the difference between the estimates of “contamination” and “heterogeneity”?**
* The heterogeneity score depicts how much genetic variation there is within the genome, whereas the contamination score reveals how much DNA from external sources may be present in the genome.

**3.How precise are the taxonomic ID’s you initially got?**
* Not precise at all, since these IDs are provided based on similarity between genomes of other species, for uncultivated bacterial species it is problematic and especially if they are unrelated species.

**4.Is it useful to have a rough ID of your assembled genome? Why?**
* It might provide some insights into potential functions and ecological roles of the organism, and also help with functional annotation.

# Functional Annotation (Prokka)

The functional annotations would be performed by prokka on the features recognised by checkm. Each feature ID is mapped to unique gene identifier, this gene ID is called locus tag which is used to track that gene across different versions or strains of the genome. These files would be generated by prokka by assigning a functional importance to the locus tag, under `bin_file_name.tbl format `of the prokka bin directory and each bin is assigned one locus tag. For example:

|Bins of |locus_tag|
|:----|:----|
|bins_29_1:|KPBKCAAB|
|bins_29_2:|ILNJHNOP|
|bins_29_3:|MLLLPHKH|
|bins_29_4:|AHEGAGGJ|
|bins_29_5:|CGHKEPMB|
|bins_29_6:|MAODGAFC|
|bins_29_7:|AFIEMFFH|
|bins_29_8:|FCHMCKAB|
|bins_29_9:|ILHEFNHJ_|
|bins_29_10:|KPBKCAAB|
|bins_29_11:|BLAPMHIJ|
|bins_29_12:|IEGCGHNC|

The table below is just a glimpse of the information stored in bins with features and CDs locus tag mentioned along with one of its function. This information below can be obtained in `bin_file_name.tbl format`.

|bins |Feature|Start|End|Type|EC_number|gene|locus_tag|product|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|bins_29_8:|k99_1536|1403|639|CDS|2.1.1.163|menG|FCHMCKAB_00001|Demethylmenaquinone methyltransferase|
|bins_29_2:|k99_210|2575|845|CDS|2.7.7.-|dnaG|ILNJHNOP_00001|DNA primase|

**1. What types of features are detected by the software? Which ones are more reliable a priori?**
* The types of features detected by prokka were: ribosomal subunits, CDS, tRNA, rRNA, enzymes and hypothetical regions and CRISPR. In my opinion Non-coding RNA genes, tRNAs, and rRNAs are most reliable features as they are generally conserved across different organisms and can be identified based on specific sequence motifs.

**2.How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

|Bins of SRR4342129|hypothetical|tRNA|rRNA|Enzymes|Total features|
|:----|:----|:----|:----|:----|:----|
|bins_29_1:|1733|60|11|760|2721|
|bins_29_2:|253|21|2|365|757|
|bins_29_3:|1073|37|16|432|1653|
|bins_29_4:|1312|35|34|565|2118|
|bins_29_5:|481|38|35|612|1297|
|bins_29_6:|2558|160|186|2162|5602|
|bins_29_7:|329|22|16|358|783|
|bins_29_8:|769|27|8|379|1264|
|bins_29_9:|232|4|10|136|444|
|bins_29_10:|1733|60|11|760|2721|
|bins_29_11:|482|20|37|427|1100|
|bins_29_12:|492|15|37|348|1013|

|Bins of SRR4342133|Total features|hypothetical|tRNA|rRNA|Enzymes|
|:----|:----|:----|:----|:----|:----|
|bins_33_1:|1293|646|20|16|460|
|bins_33_2:|1868|954|35|47|619|
|bins_33_3:|718|383|9|8|233|
|bins_33_4:|2490|970|66|55|964|
|bins_33_5:|937|327|29|6|453|
|bins_33_6:|438|296|7|2|101|
|bins_33_7:|1544|752|46|23|533|
|bins_33_8:|2781|1538|50|38|905|
|bins_33_9:|2003|1054|44|27|664|
|bins_33_10:|1293|646|20|16|460|
|bins_33_11:|2543|1229|52|45|874|
|bins_33_12:|4519|1811|94|110|1860|
|bins_33_13:|2506|1583|37|31|659|
|bins_33_14:|1323|590|45|43|504|
|bins_33_15:|285|164|5|3|64|
|bins_33_16:|270|204|9|3|50|
|bins_33_17:|651|430|14|4|162|
|bins_33_18:|401|205|10|9|133|
|bins_33_19:|1376|642|34|63|469|
|bins_33_20:|1868|954|35|47|619|
|bins_33_21:|3844|2493|81|16|1046|
|bins_33_22:|1134|701|24|8|330|

* The genome binning process was not accurate, some of the contigs could be misclassified, resulting in missing or incomplete genes since the metagenome was assembled based on uncultivated bacteria's without reference genome.

**2.Why is it more difficult to do the functional annotation in eukaryotic genomes?**
* When compared to prokaryotic genomes, eukaryotic genomes are often bigger and more complex, with a higher percentage of non-coding regions and alternative splicing. This makes it more difficult to recognize and annotate protein-coding genes with accuracy.

**3.How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**
* Based on the table provided, there are 95,512 genes annotated as "hypothetical protein" in SRR4342129 and 111,996 genes annotated as "hypothetical protein" in SRR4342133.
* Comparative genome analysis can be performed to identify putative function of the genes.

**4.How can you evaluate the quality of the obtained functional annotation?**
* The e-value should be kept in mind to evaluate how significant are the results, the lower the e-value the more significant the results are. The quality of functional annotation can be evaluated by assessing the accuracy of the predicted gene functions based on e-value, the lower the e-value the more significant the results are.
* Other annotation softwares such as ab initio annotation and homology based can be further used.

**5.How comparable are the results obtained from two different structural annotation softwares?**
* If we had a reference genome available, it would be possible to compare the results of different structural annotation software by looking at features such as the number of tRNA genes or similar start and end positions of CDS. However, since we are working with a metagenome that lacks a reference genome, comparing different software is not feasible in our case.

# Phylogenetic placement of bins (Phylophlan)

![image](https://github.com/Supraja-SP/Genome-Analysis/assets/129285507/0d663e7b-29ed-4fc7-9088-0c52b6edb75e)

**1. How precise are the taxonomic ID’s you got? How could you improve them? What are the implications of erroneous IDs to the analyses?**

* The quality of the metagenome data and the limitations of the annotation software prevents the taxonomy IDs from being extremely accurate. 
* Cross-validating the results with other annotation databases would be an ideal way of increasing accuracy of the taxonomic IDs. 
* Presence of more data with putative referencing would increase the taxonomy classification's accuracy.
* Erroneous ID leads to incorrect functional predictions and biased biological and ecological interpretations.

# RNA Mapping (BWA)

The of reads mapped from each bin is given below. The RNA reads (SRR4342137) was mapped to DNA (SRR4342129) and RNA reads (SRR4342139) was mapped to DNA (SRR4342133) since these were obtained from similar environmental conditions such as Oxic and hypoxic respectively. For the oxic samples I had obtained 12 bins and for hypoxic samples 22 bins.

|bin name|SRR4342137|%mapped reads|SRR4342139|%mapped reads|
|:----|:----|:----|:----|:----|
|bins_1|795|0.05%|77199|5.79%|
|bins_2|12116|1%|2768|0.21%|
|bins_3|8738|0.55%|3150|0.24%|
|bins_4|12420|0.78%|6735|0.51%|
|bins_5|5434|0.34%|18806|1.41%|
|bins_6|110413|6.95%|660|0.05%|
|bins_7|1067|0.07%|7163|0.54%|
|bins_8|5565|0.35%|1963|0.15%|
|bins_9|3250|0.20%|3197|0.24%|
|bins_10|103804|6.54%|785|0.06%|
|bins_11|1254|0.08%|14381|1.08%|
|bins_12|12817|0.81%|14896|1.12%|
|bins_13|- |- |2285|0.17%|
|bins_14|- |- |6455|0.48%|
|bins_15|- |- |385|0.03%|
|bins_16|- |- |1|0%|
|bins_17|- |- |3012|0.23%|
|bins_18|- |- |129|0.01%|
|bins_19|- |- |8308|0.62%|
|bins_20|- |- |4181|0.31%|
|bins_21|- |- |147366|11.04%|
|bins_22|- |- |5579|0.42%|

**1.What percentage of your reads map back to your contigs? Why do you think that is?**

|File Name|Total Reads|Mapped Reads|% Mapped|Properly Paired Reads|% Properly Paired|
|:----|:----|:----|:----|:----|:----|
|bins_29_1|1587850|795|0.05|716|0.05|
|bins_29_2|1587850|12116|0.76|5730|0.36|
|bins_29_3|1587855|8738|0.55|8366|0.53|
|bins_29_4|1587852|12420|0.78|10516|0.66|
|bins_29_5|1587851|5434|0.34|4566|0.29|
|bins_29_6|1587936|110413|6.95|102854|6.48|
|bins_29_7|1587851|1067|0.07%|1026|0.06%|
|bins_29_8|1587851|5565|0.35%|5336|0.34%|
|bins_29_9|1587851|3250|0.20%|3120|0.20%|
|bins_29_10|1588301|103804|6.54%|97888|6.16%|
|bins_29_11|1587850|1254|0.08%|1202|0.08%|
|bins_29_12|1587851|12817|0.81%|9782|0.62%|

* The assembly's quality and complexity, the reads' own quality, the mapping parameters, and the assembly's overall complexity will all affect the proportion of reads that map back to contigs. 
* An assembly with a larger percentage of reads that map back to contigs is likely to be of higher quality than one with a lower percentage, which might point to contamination or an incomplete assembly.

**2.What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

* Sometimes reads may not map back to the genes in the assembly due to inappropriate binning strategy and sequencing errors or incomplete annotations.
* The Eukaryotic genome are more complex and contains alternative splicing sites and more introns than exons, more junk DNA compared to prokaryotes. 

**3.What percentage of reads map to genes?**

* The depth and quality of the sequencing as well as the quality and completeness of the annotation will determine the proportion of reads that map to genes. A larger proportion of reads mapping to genes may signify better annotation and sequencing, whereas a smaller proportion may imply poorer annotation or sequencing.

**4.How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**

* Reads that do not map to genes may be non-coding areas of the genome, they can arise from insufficient annotation, contamination, or sequencing mistakes. 

**5.What do you interpret from your read coverage differences across the genome?**

* Variations in read coverage across the genome can reveal information about how genes are expressed and regulated. Greater coverage in certain areas may be a sign of increased expression or more active regulation of the corresponding genes.

**6.Do you see big differences between replicates?**

* Replicate differences might reflect biological or technical variance in the samples. 

# Counting reads (HTseq)
**1. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

|Bin|Reads mapping to genes|Percentage of reads mapping to genes|
|:----|:----|:----|
|bins_29_1|0|0|
|bins_29_2|130|0.016418619|
|bins_29_3|195|0.024648662|
|bins_29_4|18|0.00227742|
|bins_29_5|70|0.008825213|
|bins_29_6|1921|0.253355543|
|bins_29_7|57|0.007182867|
|bins_29_8|128|0.016167414|
|bins_29_9|92|0.011601616|
|bins_29_10|982|0.129676337|
|bins_29_11|71|0.008947148|
|bins_29_12|20|0.002521067|



**2. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?**

* The relative abundance of various species or genes in the metagenome can still be usefully determined by the read counts. We can determine functional differences or similarities between the microbial communities by comparing the numbers of individual genes or pathways across various samples or situations.
