# RNA-seq tutorial / cheatsheet / protocol

> Imperial College, 29/11/2019\
> Crisanti Lab, Nace Kranjc

## Operating system

It's going to be much easier to go through the tutorial and run your analysis if your operating system is macOS or Linux. For Windows users, it's recommended to install Linux Bash Shell. You can follow the instructions here: <https://www.fosslinux.com/20686/how-to-run-ubuntu-using-the-windows-subsystem-for-linux.htm>

## 1) Conda environment setup

We will first need to install conda and create an environment, which will allow us to install all the tools and packages required to run the analysis.

> Conda is an open-source, cross-platform, language-agnostic package manager and environment management system.

Miniconda is a small, bootstrap version that includes only conda, Python, the packages they depend on, and a small number of other useful packages.

1) Go to: <https://docs.conda.io/en/latest/miniconda.html.>

2) Download installer for your operating system from the list. Select Miniconda 3 (Python 3.7) version. Mac users - select the `pkg` version not `bash`.

3) Install Miniconda

4) Create a working directory (work dir) somewhere on your computer called `rnaseq_tutorial/`.

5) Open the Terminal and move to the work dir you've just created. If you need to refresh your memory of bash commands:
    - <https://www.educative.io/blog/bash-shell-command-cheat-sheet>
    - <https://www.unr.edu/research-computing/the-grid/using-the-grid/bash-commands>

    Hint: use `cd`

6) By typing `conda` in the Terminal you can test if conda is successfully installed on your computer. If nothing happens, reopen the Terminal and try again.

7) Download the following file to your work dir <https://raw.githubusercontent.com/nkran/rnaseq_tutorial/master/rnaseq_environment.yaml> (ctrl+s)

    The file contains instructions for conda how to set up an environment and which packages need to be installed. The requirements file was pre-compiled.

    We are going to install the following packages and their dependencies:

    - Trimmomatic
    - FastQC
    - Hisat2
    - Kallisto
    - featureCounts
    - DESeq2
    - Sleuth

8) Create environment from the downloaded `rnaseq_environment.yml`:

    ```bash
    conda env create -f rnaseq_environment.yml
    ```

9) Activate environment:

    ```bash
    conda activate rnaseq
     ```

10) You should now see `(rnaseq)` instead of `(base)` in your command line. Something like this:

    ```bash
    (rnaseq) [~/imperial/rnaseq_tutorial] nace$
    ```

11) Test if the packages were installed successfully:

    ```bash
    conda list
    ```

    The output should be:

    ```output
    # packages in environment at /Users/nace/opt/miniconda3/envs/rnaseq:
    #
    # Name Version Build Channel
    _r-mutex 1.0.1 anacondar_1 conda-forge
    appnope 0.1.0 py36_1000 conda-forge
    attrs 19.3.0 py_0 conda-forge
    backcall 0.1.0 py_0 conda-forge
    bash-kernel 0.7.2 pypi_0 pypi
    bioconductor-annotate 1.64.0 r36_0 bioconda
    bioconductor-annotationdbi 1.48.0 r36_0 bioconda
    bioconductor-biobase 2.46.0 r36h01d97ff_0 bioconda
    bioconductor-biocgenerics 0.32.0 r36_0 bioconda
    bioconductor-biocparallel 1.20.0 r36h6de7cb9_0 bioconda
    bioconductor-delayedarray 0.12.0 r36h01d97ff_0 bioconda
    bioconductor-deseq2 1.26.0 r36h6de7cb9_0 bioconda
    ...
    ```

12) Ok, we're now all set to begin.

## 2) Sequencing quality check

At the beginning we first need to ensure that the quality of obtained reads from the sequencing is good enough to be used in the analysis. This step is not specific to RNA-seq analysis and should be performed before starting any analysis dealing with short sequencing reads.

Quality control report can be generated with FastQC tool (https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

1) Open FastQC:

    ```bash
    fastqc
    ```

2) Run FastQC from the command line:

    ```bash
    fastqc data/reads/raw/male_carcass_1_1.fastq.gz
    ```

    This command will create a QC report for a single read file in the same folder as the read file.

    To find out about other options of running FastQC you can use help command:

    ```bash
    fastqc -h
    ```

    Out:

    ```output
    fastqc [-o output dir] [--(no)extract] [-f fastq|bam|sam]
           [-c contaminant file] seqfile1 .. seqfileN
    ```

    Argument `-h` tells us about all available options and how to use them. For example, if we want to save the report into a separate folder to keep our folder with reads nice and tidy, we can specify argument `-o `. The argument `-h` works with most of the command line tools.

    ```bash
    fastqc -o data/reads/qc/ data/reads/raw/male_carcass_1_1.fastq.gz
    ```

    In case we want to run FastQC on multiple files with a single comand we can use the wildcard character `*` when specifying the input file. It allows all the files ending in `.fastq.gz` in folder `data/reads/raw/` to be specified and used in as input files.

    ```bash
    fastqc -o data/reads/qc/ data/reads/raw/*.fastq.gz
    ```

3) Reports are now in `data/reads/qc/`. More info about each category from the report can be found here: https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf

4) To trimm the reads with low quality scores and filter out reads withouth pairs run Trimmomatic based on the following pattern:

    ```bash
    trimmomatic PE -phred33 <inputFile1> <inputFile2> <outputFile1P> <outputFile1U> <outputFile2P> <outputFile2U> <trimmer1>
    ```

    `<trimmer1>` argument tells trimmomatic how stringent we want to be when removing trimming reads. For example:
    `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36` will perform the following:
    - Remove adapters (ILLUMINACLIP:TruSeq3-PE.fa:2:30:10) - don't forget to change the absolute path to FASTA file (adapter sequences come with trimmomatic installation, see bellow)
    - Remove leading low quality or N bases (below quality 3) (LEADING:3)
    - Remove trailing low quality or N bases (below quality 3) (TRAILING:3)
    - Scan the read with a 4-base wide sliding window, cutting when the average quality per base drops below 15 (SLIDINGWINDOW:4:15)
    - Drop reads below the 36 bases long (MINLEN:36)
    
    Applied to our case:

    ```bash
    trimmomatic PE -phred33 data/reads/raw/male_carcass_1_1.fastq.gz \
                        data/reads/raw/male_carcass_1_2.fastq.gz \
                        data/reads/trimmed/male_carcass_1_1.p.fastq.gz \
                        data/reads/trimmed/male_carcass_1_1.u.fastq.gz \
                        data/reads/trimmed/male_carcass_1_2.p.fastq.gz \
                        data/reads/trimmed/male_carcass_1_2.u.fastq.gz \
                        ILLUMINACLIP:<absolute path to conda installation dir>/opt/miniconda3/envs/rnaseq/share/trimmomatic/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
    ```

    A command can be broken into multiple lines with `\` to improve the code legibility.

    As we need to run Trimmomatic for several samples, we can write a bash script that will execute all the commands consequently. Open a text editor and save the script as `run_trimming.sh`:

    ```bash
    #!/bin/bash

    # male_carcass_1
    trimmomatic PE -phred33 data/reads/raw/male_carcass_1_1.fastq.gz \
                        data/reads/raw/male_carcass_1_2.fastq.gz \
                        data/reads/trimmed/male_carcass_1_1.p.fastq.gz \
                        data/reads/trimmed/male_carcass_1_1.u.fastq.gz \
                        data/reads/trimmed/male_carcass_1_2.p.fastq.gz \
                        data/reads/trimmed/male_carcass_1_2.u.fastq.gz \
                        ILLUMINACLIP:/Users/nace/opt/miniconda3/envs/rnaseq/share/trimmomatic/adapters/TruSeq3-PE.fa:2:30:10 \
                        LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

    # male_carcass_2
    ...

    # male_rt_1
    ...
    ```

    Run the script:

    ```bash
    sh run_trimming.sh
    ```

## 2) Read alignment - Hisat2

Filtered and paired reads need to be aligned to a reference genome before the quantification and abundance estimation. We are going to use *Anopheles gambiae* AgamP4 reference genome. AgamP4 reference genome comes in FASTA file format, one sequence per chromosome. All resources for *An. gambiae* can be found on VectorBase (<https://www.vectorbase.org/)>

1) Build the reference genome index that is needed for Hisat2  aligner:

    ```bash
    hisat2-build data/ref/AgamP4.fa data/ref/AgamP4
    ```

2) Align the reads to the reference genome:

    ```bash
    hisat2 -x data/ref/AgamP4 -1 data/reads/trimmed/male_carcass_1_1.p.fastq.gz -2 data/reads/trimmed/male_carcass_1_2.p.fastq.gz -S results/alignments/male_rt_1.sam
    ```

3) SAM (Sequence Alignment Map) file needs to be converted to BAM (binary version of SAM) and then sorted by chromosome location and indexed. We can use Samtools to manipulate SAM and BAM files:

    ```bash
    samtools view -bS results/alignments/male_rt_1.sam > results/alignments/male_rt_1.bam
    samtools sort -o results/alignments/male_rt_1.sorted.bam results/alignments/male_rt_1.bam
    samtools index results/alignments/male_rt_1.sorted.bam
    ```

    Or we can redirect the output from Hisat2 to samtools sort and save some time and resources:

    ```bash
    hisat2 -x data/ref/AgamP4 -1 data/reads/trimmed/male_carcass_1_1.p.fastq.gz -2 data/reads/trimmed/male_carcass_1_2.p.fastq.gz | samtools sort -O BAM -o results/alignments/male_rt_1.sorted.bam -
    samtools index results/alignments/male_rt_1.sorted.bam
    ```

4) Write a bash script which will produce sorted BAM files for all samples.

## 3) Quantification

We are going to use FeatureCounts tool to count the aligned reads overlapping genes. Since the reference genome (in FASTA) doesn't contain information about the location and the structure of genes, we will need to use AgamP4 genome annotation. Genome annotations usually come in either GTF or GFF3 file formats. They both contain the same information but they differ in format structure.

- For example - annotation structure in GTF for gene AGAP004678:

    ```gtf
    2L    VectorBase    gene            203779    205293    .    +    .    gene_id "AGAP004678";
    2L    VectorBase    transcript      203779    205293    .    +    .    gene_id "AGAP004678"; transcript_id "AGAP004678-RA";
    2L    VectorBase    exon            203779    203924    .    +    .    gene_id "AGAP004678"; transcript_id "AGAP004678-RA"; exon_number "1";
    2L    VectorBase    CDS             203866    203924    .    +    0    gene_id "AGAP004678"; transcript_id "AGAP004678-RA"; exon_number "1";
    2L    VectorBase    start_codon     203866    203868    .    +    0    gene_id "AGAP004678"; transcript_id "AGAP004678-RA"; exon_number "1";
    2L    VectorBase    exon            203981    205293    .    +    .    gene_id "AGAP004678"; transcript_id "AGAP004678-RA"; exon_number "2";
    2L    VectorBase    CDS             203981    204953    .    +    1    gene_id "AGAP004678"; transcript_id "AGAP004678-RA"; exon_number "2";
    2L    VectorBase    stop_codon      204954    204956    .    +    0    gene_id "AGAP004678"; transcript_id "AGAP004678-RA"; exon_number "2";
    2L    VectorBase    five_prime_utr  203779    203865    .    +    .    gene_id "AGAP004678"; transcript_id "AGAP004678-RA";
    2L    VectorBase    three_prime_utr 204957    205293    .    +    .    gene_id "AGAP004678"; transcript_id "AGAP004678-RA";
    ```

- And GFF3 format for the same gene:

    ```gff3
    2L  VectorBase    gene             203779  205293 .   +  .  ID=AGAP004678;biotype=protein_coding;version=1
    2L  VectorBase    mRNA             203779  205293 .   +  .  ID=AGAP004678-RA;Parent=AGAP004678;Dbxref=Celera_Pep:EBI640,Celera_Pep:agCP1935,Celera_Trans:EBI640,Celera_Trans:agCT44104,RefSeq:XM_314623.2,RefSeq:XP_314623.2,STRING:7165.AGAP004678-PA,UniParc:UPI00002432FD,UniProtKB:Q7Q8P2,NCBI_GP:EAA10029.2;Ontology_term=GO:0046872;biotype=protein_coding;version=1
    2L  VectorBase    five_prime_UTR   203779  203865 .   +  .  Parent=AGAP004678-RA
    2L  VectorBase    exon             203779  203924 .   +  .  Parent=AGAP004678-RA;Name=AGAP004678-RA-E1;constitutive=1;rank=1
    2L  VectorBase    CDS              203866  203924 .   +  0  ID=AGAP004678-PA;Parent=AGAP004678-RA;protein_id=AGAP004678-PA
    2L  VectorBase    CDS              203981  204956 .   +  1  ID=AGAP004678-PA;Parent=AGAP004678-RA;protein_id=AGAP004678-PA
    2L  VectorBase    exon             203981  205293 .   +  .  Parent=AGAP004678-RA;Name=AGAP004678-RA-E2;constitutive=1;rank=2
    2L  VectorBase    three_prime_UTR  204957  205293 .   +  .  Parent=AGAP004678-RA
    ```

1) To count the reads alligning to a specific genomic feature (exon, CDS, gene, 3' UTR, etc.) use `featureCounts` command:

    ```bash
    featureCounts -t exon -g gene_id -a data/ref/AgamP4.11.annotation.gtf -p -o results/rnaseq_counts.txt \
        results/alignments/male_rt_1.sorted.bam \
        results/alignments/male_rt_2.sorted.bam \
        results/alignments/male_rt_3.sorted.bam \
        results/alignments/female_rt_1.sorted.bam \
        results/alignments/female_rt_2.sorted.bam \
        results/alignments/female_rt_3.sorted.bam \
        results/alignments/male_carcass_1.sorted.bam \
        results/alignments/male_carcass_2.sorted.bam \
        results/alignments/male_carcass_3.sorted.bam \
        results/alignments/female_carcass_1.sorted.bam \
        results/alignments/female_carcass_2.sorted.bam \
        results/alignments/female_carcass_3.sorted.bam
    ```

## 4) Normalisation and differential expression

### 4.1) DESeq2

We're going to use DESeq2 package for normalisation and differential expression. Since DESeq2 is not a command line tool but an R package, we'll need to write an R script to import and analyse the read counts obtained in the previous step.

A very useful tool for writing and executing R scripts is RStudio. RStudio is an integrated development environment for R and can be used for free (<https://rstudio.com/>). You can also run an R script in the command line with `RScript path/to/your/script.R`.

The magic script:

```R
library(DESeq2)
library(dplyr)
library(GenomicFeatures)
# Import & pre-process ----------------------------------------------------

# Import data from featureCounts - first for populations
countdata <- read.table("results/rnaseq_counts.txt", header=TRUE, row.names=1)

# Remove first five columns (chr, start, end, strand, length)
countdata <- countdata[,6:length(countdata)]

# Remove .bam or .sam from filenames
clean_colnames <- function(countdata) {
#   colnames(countdata) <- gsub("\\.[sb]am$", "", colnames(countdata))
  colnames(countdata) <- gsub("\\.2L\\.sorted\\.bam$", "", colnames(countdata))
  colnames(countdata) <- gsub("results\\.alignments_hisat2\\.2L\\.", "", colnames(countdata))

  return(countdata)
}

# Apply the function to clean colnames
countdata <- clean_colnames(countdata)

# Descriptive vector with sample conditions/tissues - order should follow the columns in counts data
sampleConditions = c("male_rt", "male_rt", "male_rt",
                     "female_rt", "female_rt", "female_rt",
                     "male_carcass", "male_carcass", "male_carcass",
                     "female_carcass", "female_carcass", "female_carcass")

# Analysis with DESeq2 ----------------------------------------------------

# Create a coldata frame and instantiate the DESeqDataSet. See ?DESeqDataSetFromMatrix
(coldata <- data.frame(row.names=colnames(countdata), sampleConditions))
dds <- DESeqDataSetFromMatrix(countData=countdata, colData=coldata, design=~sampleConditions)

# Run the DESeq pipeline
dds <- DESeq(dds)

# Gene lengths ------------------------------
# Obtain gene lengths from the annotation file - needed for FPKM calculation
txdb <- makeTxDbFromGFF("data/ref/AgamP4.12.annotation.gtf", format="gtf")
exons.list.per.gene <- exonsBy(txdb,by="gene")
exonic.gene.sizes <- lapply(exons.list.per.gene, function(x) {sum(width(reduce(x)))})
ex.gene.sizes <- as.data.frame(exonic.gene.sizes)
mcols(dds)$basepairs=t(ex.gene.sizes)
#  -----------------------------------------

# Save table with FPKM values
fpkm(dds) %>% write.table(file = 'results/expression_table.tab', col.names = T, row.names = T, quote = F)

# ---- Calculate differential expression between two conditions
res.male.carcass_rt <- results(dds, contrast=c("sampleConditions","male_carcass","male_rt"))
res.male.carcass_rt %>% write.table(file = 'results/DE_male_carcass_rt.tab', col.names = T, row.names = T, quote = F)
```

---
Voilà!

### 4.2) Kallisto

>kallisto is a program for quantifying abundances of transcripts from bulk and single-cell RNA-Seq data, or more generally of target sequences using high-throughput sequencing reads. It is based on the novel idea of *pseudoalignment* for rapidly determining the compatibility of reads with targets, without the need for alignment.

... and it's blazingly fast! A suitable alternative to Hisat2 + featureCounts step.

1) Kallisto doesn't require a reference genome, however we need to provide a transcriptome for our organism and index it.

    ```bash
    kallisto index -i data/ref/AgamP4.12.transcriptome.idx data/ref/AgamP4.12.transcriptome.fa
    ```

2) We can now quatify the transcript abundance for each pair of reads.

   ```bash
    kallisto quant --index=data/ref/AgamP4.12.transcriptome.idx \
    --output-dir=results/kallisto_quant/male_carcass_1 \
    data/reads/trimmed/male_carcass_1_1.p.fastq.gz \
    data/reads/trimmed/male_carcass_1_2.p.fastq.gz
   ```

   A folder with results will be crated for each sample.

   ```bash
   cd results/kallisto_quant/male_carcass_1/
   ```

   ```output
   -rw-r--r--  1 nace  staff   167K 28 Nov 20:06 abundance.h5
   -rw-r--r--  1 nace  staff   512K 28 Nov 20:06 abundance.tsv
   -rw-r--r--  1 nace  staff   472B 28 Nov 20:06 run_info.json
   ```


## Other resources

- <https://www.bioconductor.org/help/course-materials/2016/CSAMA/lab-3-rnaseq/rnaseq_gene_CSAMA2016.html>
- <https://github.com/crazyhottommy/RNA-seq-analysis>