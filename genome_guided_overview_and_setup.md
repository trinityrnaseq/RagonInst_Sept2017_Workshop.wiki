# Genome-guided RNA-Seq Assembly

To make use of a genome sequence as a reference for reconstructing transcripts, we'll use the Tuxedo2 suite of tools, including Hisat2 for genome-read mappings and StringTie for transcript isoform reconstruction based on the read alignments.

The data set that we'll be leveraging for this application are human RNA-Seq data corresponding to a subset of genes on the human X chromosome, all based on data provided as part of the Tuxedo2 protocol paper.

>This excercise provides a quick introduction to the Tuxedo2 toolkit and leverages only a single small pair of fastq files and a 'miniaturized' version of the X chromosome containing ~100 genes.  For more detailed exploration of genome-guided assembly, you are encouraged to read the Tuxedo2 protocol paper and leverage the complete data sets involving multiple sample replicates.

>We could have used the earlier C. glabrata data for this exercise, but the C. glabrata genome is relatively boring with respect to gene structure, as there are few genes with introns.  The human genome is arguably more exciting with most genes containing introns and alternative splicing of isoforms is prevalent.  (No offense to C. glabrata researchers).

## Data Overview

The data sets we'll use for genome-guided assembly are located at:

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

GTF format is a popular way to store genome feature annotations.


## Aligning reads to the genome using Hisat2

Before we can align reads to the genome, we must index for use with hisat2.  This involves a few operations:

Extract splice sites from intron-containing transcript structures:

    % hisat2_extract_splice_sites.py minigenome.gtf > minigenome.gtf.ss

Extract the exon records:

    % hisat2_extract_exons.py  minigenome.gtf > minigenome.gtf.exons

Now build the hisat2 index of the genome, leveraging the splice sites and exon data extracted above:

    % hisat2-build --exon minigenome.gtf.exons --ss minigenome.gtf.ss minigenome.fa minigenome.fa



After the genome index has been created, we're ready to align reads to the genome.  The native output from hisat2 is SAM and so we pipe this into samtools to convert to BAM and coordinate-sort the output.

    % hisat2 --dta -x minigenome.fa --max-intronlen 5000 \
        -1 reads_1.fq.gz -2 reads_2.fq.gz \
        | samtools view -Sb \
        | samtools sort -o alignments.hisat2.bam

The above command limits the intron length to 5k only because our 'minigenome' was constructed to limit intron lengths to a max of 5kb.  The minigenome is far more dense than the true human X chromosome.

>Examine the reads aligned to the genome using IGV. Download the minigenome.fa and .gtf files along with alignments.hisat2.bam file.   Don't forget to first index the .bam (to .bai) and .fa (to .fai) files before loading into IGV.  (Do you remember the indexing commands for .bam and .fa files?  hint: use 'samtools')


## Transcript reconstruction using StringTie

StringTie reconstructs transcripts from the aligned reads, leveraging the .bam file as input, and generating a GTF file containing transcript structures as output.

    % stringtie -o stringtie.gtf alignments.hisat2.bam


Examine the stringtie.gtf output:

    % head stringtie.gtf

.

    # stringtie -o stringtie.gtf alignments.hisat2.bam
    # StringTie version 1.3.3b
    minigenome	StringTie	transcript	47357	81576	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; cov "9.282775"; FPKM "3105.945557"; TPM "5972.818848";
    minigenome	StringTie	exon	47357	47707	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "1"; cov "3.742170";
    minigenome	StringTie	exon	52409	52531	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "2"; cov "9.910584";
    minigenome	StringTie	exon	53825	53968	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "3"; cov "14.663727";
    minigenome	StringTie	exon	54834	54966	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "4"; cov "15.149121";
    minigenome	StringTie	exon	57510	57694	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "5"; cov "14.646185";
    minigenome	StringTie	exon	61377	61539	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "6"; cov "8.676278";
    minigenome	StringTie	exon	63586	63973	1000	-	.	gene_id "STRG.1"; transcript_id "STRG.1.1"; exon_number "7"; cov "9.924885";


Notice that in addition to reconstructing transcripts, StringTie also provides expression values in TPM and FPKM values along with read coverage stats for the transcript and individual exons.

>Load the stringtie.gtf file into IGV.  How do the stringtie transcript structures compare to the reference transcripts?




