**Aim of the project**
***
The aim of the paper is to replicate a subset of the dataset investigating the metabolic potential and roles of uncultivated bacterioplankton lineages in the northern Gulf of Mexico (nGOM) "dead zone" using a shotgun metagenomic and metatranscriptomic approach. This study aims to identity the bacterial metabolism in the dead zone by re-analyzing the data by using appropriate bioinformatics tools and softwares. 

**Type of analyses to perform**
***

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Supraja/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Supraja/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl68
	{mso-number-format:"Short Date";
	border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



S/No | Analysis | Importance | Software | Time | Date
-- | -- | -- | -- | -- | --
1 | Raw data filtering | The data from   the SRA repository will remove adapter sequences, low quality bases, and   reads below a certain length threshold. The output will be a set of high   quality reads. | Trimmomatic or FastQC | 45m - 1hr | 31-03-2023
2 | Metagenome assembly | Megahit,   Trinity, or Quast will be used to assemble the high quality reads into   contigs | Megahit | 4hr - 6hr | 13-04-2023
3 | Binning | Metabat will   be used to cluster contigs into genomic bins | Metabat | 30m - 1hr | 14-04-2023
4 | Evaluation of   assembly and bins | Quality check of   assembly and bins to assess the completeness and contamination of the genomic   bins and assign them to taxonomic units using CheckM. | CheckM/Quast | 45m - 2hr | 18-04-2023
5 | Basic phylogenetic   placement of bins | Basic phylogenetic   placement of bins (Taxonomic ID) using Phylophlan/BWA. | Phylophlan/BWA | 1hr - 2hr | 25-04-2023
6 | Functional annotation | Functional annotation   and identification of genes using Braker. | Braker | 6hr - 8hr | 26-04-2023
7 | Analysis of activity   (expression level) of different bins | Analysis of   activity (expression level) of different bins using R-programming | BWA | 4hr - 6hr | 02-05-2023



</body>

</html>

**Extra Analysis**
***
* Abundance of different organisms/bins.
* Refine taxonomic ID of assembled genomes.
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chosen gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc).
* Comparisons across bins (pathways, expression of certain genes groups, etc).
* Comparative genomics of bins
* Ortholog gene clustering of bins

**Datatypes for the Software**
***

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Supraja/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Supraja/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl64
	{border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



Software | Input data | Output Data
-- | -- | --
Trimmomatic   or FastQC | Untrimmed RNA-fastq | HTML report
Megahit | fastq | fasta
Metabat | fasta | fasta
CheckM/Quast | fasta | report-files
Phylophlan/BWA | fasta/fastq | Alignment   in SAM format
Braker/Prokka | Unannotated bins | Annotated bins
BWA | Annotated bins | BAM files



</body>

</html>

**Data Organization**
***
[Data Organisation](https://tree.nathanfriend.io/?s=(%27options!(%27fancy!Zue~fullPjhE~ZailLgSlashE~rootDotE)~T(%27T%27Genoq%20Analysis9PreprocessLg%20of%20ReadsVDI827DIXI847R6D_QC_K9Metagenomic%20AssemblyVD5827D5X5847R5K9BLnLgVSummary*27BLned_report.htmlFz%20FZeW0diagram%27%3AF0%3A%7D9Use%20Ldentjion*to%20LdicjWfilWandFfolderFnestLg.*JYou%20can%20evenFJusW0JmarkdownF0Jbullets%27%3A%27)~version!%271%27)*900%20%2056d_qgahit%2Fqtabj_6NA_Zimq7.%208Hypoxic*9z0E!falsW*0I6d_QC_J-%20KOxicLinTsource!V*17WeFXK*37RZtrjatqmez%5Cn%01zqjZXWVTLKJIFE987650*)


**Summary of the Paper**
***
The authors recovered multiple high-quality, nearly complete genomes from three bacterioplankton lineages, Marine Group II Euryarchaeota, SAR406, and SAR202, as well as candidate phyla usually associated with anoxic environments. They report active metabolism in all groups, including prevalent aerobic respiration, with concurrent expression of genes for nitrate reduction in SAR406 and SAR202, and dissimilatory nitrite reduction to ammonia and sulfur reduction by SAR406. They also report a variety of active heterotrophic carbon processing mechanisms, including degradation of complex carbohydrate compounds by SAR406, SAR202, ACD39, and PAUC34f. Overall, this study provides insights into the metabolic roles of uncultivated bacterioplankton lineages in the breakdown of complex organic matter in the nGOM during periods of low dissolved oxygen.

***
