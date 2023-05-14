# Reads preprocessing (FASTQC) 

The raw data for this study was obtained from the SRA repository, NCBI. Since the sequence data is huge and is computationally challenging to download, trimmed DNA reads and untrimmed RNA reads were provided in fastq format. Quality checks were performed for both DNA and RNA before and after trimming to assess the effects of trimming. Running FastQC provides researchers with a fair understanding of the read quality, allowing them to carefully design downstream experiments. Starting with good quality data is essential for gene assembly and contig annotation. 

***
Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/01_fastqc.sh)

`fastqc SRR4342137.1.T-forward-P.fastq.gz SRR4342137.2.T-reverse-P.fastq.gz`

Input:  

* file.fastq.gz  # Both the forward and reverse sequences

Output: 

* file.fastqc.zip
* file.fastqc.html
***

# Reads preprocessing (Trimmomatic)
Quality control of RNA reads is crucial to obtain high quality reads for downstream analysis. In order to achieve this, I used Trimmomatic tool to remove adapter sequences and filter out low quality bases, as well as to trim low quality regions of the reads using the sliding window parameter. The removal of low quality bases and adapter sequences enabled us to obtain high quality reads for further analysis, which is crucial for accurate gene expression quantification and annotation of contigs.
***
Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/02_trimmomatic.sh)

`trimmomatic PE SRR4342137.1.fastq.gz SRR4342137.2.fastq.gz SRR4342137.1.T-forward-P.fastq.gz SRR4342137.1.T-forward-uP.fastq.gz SRR4342137.2.T-reverse-P.fastq.gz SRR4342137.2.T-reverse-uP.fastq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36 ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10`

Input : 

* RNA reads of both forward and reverse sequences in fastq.gz format

Parameters: Refer to the [manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

* LEADING:3
* TRAILING:3
* SLIDINGWINDOW:4:15
* MINLEN:36
* Adapters: ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10

Output:

* Trimmed RNA reads in fastq.gz format
***

# Metagenome assembly (MEGAHIT)

Using megahit we can reconstruct genomes from mixed microbial communities. It uses k-mer strategy to construct contigs from overlapping reads, which can then be further scaffolded into larger sequences. Here, trimmed DNA sequences are scaffolded into larger metagenome assembly of all the uncultivated bacteria.

***
Command : [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/03_megahit.sh)

`megahit --kmin-1pass --k-list 59,79,99 -1 SRR4342129_1.paired.trimmed.fastq.gz -2 SRR4342129_2.paired.trimmed.fastq.gz -o SRR4342129_megahit_outfile`

Input:

* trimmed_DNA_file.fastq.gz #both forward and reverse

Parameters:

* --kmin-1pass # to reduce computational capacity
* --k-list 59,79,99 # k-mer loops 

Output:

* -o final.contig.fa

***

# Assembly Evaluation (MetaQuast)

Meta Genome Quality Assessment Tool used for evaluating the quality of a metagenomic assembly. Since our samples are unclutivated and we have no reference genome to map to hence the output files produce only Icarus.html file that allows you to visualize the size and arrangement of contigs in the genome assembly.

***
Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/04_metaquast.sh)

`metaquast.py --max-ref-num 0 ~/final.contigs.fa -o ~/MetaQuast/meta29`

Input:

* Output of megahit - DNA_final.contig.fa

Parameters:

* --max-ref-num 0 # when there is no reference available

Output:

* report.pdf
* icarus.html

***

# Binning (Metabat)

Metabat clusters the contigs into genome bins based on sequence composition and coverage across multiple samples.
***
Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/05_metabat.sh)

`metabat2 -i ~/DNA_final.contig.fa -o ~/out_dir -bam ~/file.bam`

Input:

* Output of megahit -DNA_final.contig.fa
* bam file of Output of megahit

Output:

* bins containing fa files

***

# Bin Evaluation (CheckM)

To check for quality and completeness of microbial genome bins. Each bin generated from checkm contains hmmer.tree file that provides a phylogenetic tree that shows the evolutionary relationships between the identified marker genes and their homologs in other organisms.
***
Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/06_checkm.sh)

`checkm lineage_wf --reduced_tree -t 4 -x fa ~/MetaBat/bins29 ~/CheckM_29_results`

Input:

* bin directory

Parameter:

*-reduced-tree #generates a reduced version of the tree file for faster loading and processing.

# Functional Annotation (Prokka)

To identify the roles of these microorganisms, it is crucial to determine the expression levels of their genes, which first requires identifying which genes are present in their genomes. As we have already assembled and binned the DNA reads, the next step is to predict the regions of the genome that potentially contain protein coding regions or CDS. This can be achieved through various methods. Using prokka it is possible to identify genes and protein coding regions (CDS) in the assembled and binned DNA reads.
***
Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/tree/main)

`prokka --prefix $bin_1 ~/home/supraja/Genome_project/DNA_data/MetaBat/bins29/bin_1.fa --outdir ~/Prokka29/bin_1`

Input:

* Fasta files of metabat bins

Output:

* .gff files containing annotations

***

Output:

* concatenated fasta file
* hmmer 

***

# Phylogenetic placement of bins (Phylophlan)
* In order to derive the evolutionary relations of the environmental samples and metagenomes to identify the microbial diversity we use phylophlan. It identifies the marker genes present in the input data and aligns them to a reference alignment of the same genes. From these alignments, PhyloPhlAn constructs a phylogenetic tree that represents the evolutionary relationships among the microbial taxa present in the input data.
***
Commands: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/08_phylophlan.sh#L49)

`phylophlan -i input/metagenome -d phylophlan --diversity high -f $configs/supermatrix_aa.cfg`

Input:

* .faa file from prokka output

Output:

* nwk.tree

***

# RNA Mapping (BWA)

In BWA (Burrows-Wheeler Aligner), the latest version of BWA-MEM was used to map low-divergent sequences against a large reference genome. It is mainly used for mapping short-read Illumina data to a reference genome or a set of contigs.

***

Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/09_bwa_mapping.sh)

`bwa mem $bin_dir_29 $rna_dir_37/SRR4342137.1.T-forward-P.fastq.gz $rna_dir_37/SRR4342137.2.T-reverse-P.fastq.gz | \`
    `samtools view -u -b - > $out_dir1/$bin_name.bam`

Input:

* bins from metabat output
* RNA trimmed contigs

Output:

* .bam file 

***
# Counting reads (HTseq)

Command: [Script](https://github.com/Supraja-SP/Genome-Analysis/blob/main/10_htseq.sh)

`htseq-count -f bam -r pos -t CDS -i ID --stranded=no ${bin} <(sed '/^##FASTA/Q' ${prokka_bin29}/${bin_dir_name}/${bin_dir_name}.gff) > ${out_dir}/${bin_dir_name}_counts.out`

Input:

* .sorted.bam file of megahit assembly
* .gff annotation file from prokka output

Output:

* CDS counts of the assembly file.counts

***