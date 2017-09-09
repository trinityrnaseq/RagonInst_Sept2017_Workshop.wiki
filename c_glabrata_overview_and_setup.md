# NGS read quality assessment and De novo Transcriptome assembly

The following details the steps involved in:

*   Read quality assessment and quality trimming
*   Generating a Trinity de novo RNA-Seq assembly
*   Quantifying transcript expression levels
*   Evaluating the quality of the Trinity assembly

## Data Overview

For this course we will be using the data from this paper : [“Defining the transcriptomic landscape of Candida glabrata by RNA-Seq”.  Linde et al. Nucleic Acids Res. 2015](http://www.ncbi.nlm.nih.gov/pubmed/?term=25586221)

The data exist on this directory:

    % ls ~/workshop_materials/transcriptomics/C_glabrata/

.

    GSNO-A_1.fq.gz  GSNO-B_1.fq.gz  GSNO-C_1.fq.gz  
    GSNO-A_2.fq.gz  GSNO-B_2.fq.gz  GSNO-C_2.fq.gz
    
    STND-A_1.fq.gz  STND-B_1.fq.gz  STND-C_1.fq.gz
    STND-A_2.fq.gz  STND-B_2.fq.gz  STND-C_2.fq.gz

    samples.txt	mini_sprot.pep  

These are paired-end rna-seq data corresponding to 2 conditions for growing Candida glabrata:  Standard media and growth conditions (STND), and nitrosative challenge (GSNO).  A small number of reads were sampled from the original data sets (containing >20M PE reads each).  Each of the three samples has three biological replicates.

In addition to the reads, we have a couple of additional files that will be of use and will be described later below.

## Setting up your workspace

Before we begin any data processing, create a 'workspace_denovo' directory in your home area, and change to that directory like so:

    % mkdir workspace_denovo
    % cd workspace_denovo

>Note, we're calling this 'workspace_denovo' because it'll store data and results from our exploration of Trinity de novo assembly.  Later, we'll create a different workspace for our genome-guided assembly efforts.

Next, create shortcuts (symbolic links) to these fastq files for the sake of convenience:

    % ln -s ~/workshop_materials/transcriptomics/C_glabrata/* .

You can verify that the shortcuts were made by listing the files in long-mode:

    % ls -l 

.

    total 56
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 GSNO-A_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/GSNO-A_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 GSNO-A_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/GSNO-A_2.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 GSNO-B_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/GSNO-B_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 GSNO-B_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/GSNO-B_2.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 GSNO-C_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/GSNO-C_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 GSNO-C_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/GSNO-C_2.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 mini_sprot.pep -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/mini_sprot.pep
    lrwxrwxrwx 1 transcriptomics workshop 79 Sep  8 17:58 samples.txt -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/samples.txt
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 STND-A_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/STND-A_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 STND-A_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/STND-A_2.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 STND-B_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/STND-B_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 STND-B_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/STND-B_2.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 STND-C_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/STND-C_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  8 17:58 STND-C_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/C_glabrata/STND-C_2.fq.gz


For the genome-free de novo assembly part of the workshop, we will be using these fastq files.


## Environment Setup

For convenience, we'll use a pre-set TRINITY_HOME environmental variable that points to the directory where Trinity is installed: 

    % echo $TRINITY_HOME

.

    /home/transcriptomics/software/.source/trinityrnaseq




