# Intro to Genome-guided RNA-Seq Assembly

To make use of a genome sequence as a reference for reconstructing transcripts, we'll use the Tuxedo2 suite of tools, including Hisat2 for genome-read mappings and StringTie for transcript isoform reconstruction based on the read alignments.  We'll also explore using Trinity in genome-guided mode, performing a de novo assembly for reads aligned and clustered along the reference genome.

The data set that we'll be leveraging for this application are human RNA-Seq data corresponding to a subset of genes on the human X chromosome, all based on data provided as part of the Tuxedo2 protocol paper.

>This excercise provides a quick introduction to the Tuxedo2 toolkit and leverages only a single small pair of fastq files and a 'miniaturized' version of the X chromosome containing ~100 genes.  For more detailed exploration of genome-guided assembly, you are encouraged to read the Tuxedo2 protocol paper and leverage the complete data sets involving multiple sample replicates.

>We could have used the earlier C. glabrata data for this exercise, but the C. glabrata genome is relatively boring with respect to gene structure, as there are few genes with introns.  The human genome is arguably more exciting with most genes containing introns and alternative splicing of isoforms is prevalent.  (No offense to C. glabrata researchers).

## Data Overview

>All data are available for download on GitHub at <https://github.com/trinityrnaseq/RagonInst_Sept2017_Workshop/tree/master/data/mini_humanX>

The data sets we'll use for genome-guided assembly are located on our Amazon VM at:

    % ls ~/workshop_materials/transcriptomics/mini_humanX/

.

    minigenome.fa  minigenome.gtf  reads_1.fq.gz  reads_2.fq.gz


where we have a 'minigenome.fa' genome fasta file and corresponding 'minigenome.gtf' file providing the corresponding gene structure annotations.  A single pair of fastq files is provided as 'reads_1.fq.gz' and 'reads_2.fq.gz'.

>How many reads are there?


## Setting up your workspace

In your home directory, create a new workspace called 'workspace_GG' (with the 'GG' short for genome-guided).

    %  cd ~  # change to home directory

    %  mkdir workspace_GG

    %  cd workspace_GG

Create symbolic links (shortcuts) to our reference genome, annotation, and read files:

    %  ln -s ~/workshop_materials/transcriptomics/mini_humanX/* .


Verify that the links show up in your workspace:

    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  9 01:43 reads_2.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/mini_humanX/reads_2.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  9 01:43 reads_1.fq.gz -> /home/transcriptomics/workshop_materials/transcriptomics/mini_humanX/reads_1.fq.gz
    lrwxrwxrwx 1 transcriptomics workshop 83 Sep  9 01:43 minigenome.gtf -> /home/transcriptomics/workshop_materials/transcriptomics/mini_humanX/minigenome.gtf
    lrwxrwxrwx 1 transcriptomics workshop 82 Sep  9 01:43 minigenome.fa -> /home/transcriptomics/workshop_materials/transcriptomics/mini_humanX/minigenome.fa



At this point, you're familiar with FASTA (.fa) files and FASTQ (.fq) files.  The .gtf file provides the genome annotation and it's formatted like so:

    % head minigenome.gtf

.

    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_172246";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform b precursor"; orig_coord_info "chrX,NM_172246,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_172245";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform a precursor"; orig_coord_info "chrX,NM_172245,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_006140";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform a precursor"; orig_coord_info "chrX,NM_006140,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_001161529";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform a precursor"; orig_coord_info "chrX,NM_001161529,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_001161532";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform h"; orig_coord_info "chrX,NM_001161532,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_001161531";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform g precursor"; orig_coord_info "chrX,NM_001161531,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_172249";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform e precursor"; orig_coord_info "chrX,NM_172249,1268800,1268879,+";
    minigenome	hg38_refGene	exon	1001	1080	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NR_027760";  gene_name "CSF2RA"; orig_coord_info "chrX,NR_027760,1268800,1268879,+";
    minigenome	hg38_refGene	exon	3651	3738	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_172246";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform b precursor"; orig_coord_info "chrX,NM_172246,1274755,1274842,+";
    minigenome	hg38_refGene	exon	3651	3714	0.000000	+	.	gene_id "CSF2RA"; transcript_id "CSF2RA^NM_172245";  gene_name "CSF2RA"; product "granulocyte-macrophage colony-stimulating factor receptor subunit alpha isoform a precursor"; orig_coord_info "chrX,NM_172245,1274755,1274818,+";

[GTF](http://www.ensembl.org/info/website/upload/gff.html) format is a popular way to store genome feature annotations.


