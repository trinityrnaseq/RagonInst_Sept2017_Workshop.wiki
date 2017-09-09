# Tuxedo2

The Tuxedo2 protocol involves first aligning reads to the genome using hisat2, followed by transcript reconstruction using StringTie.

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




