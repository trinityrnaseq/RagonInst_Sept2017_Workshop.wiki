# Tuxedo2

The [Tuxedo2 protocol](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5032908/) involves first aligning reads to the genome using hisat2, followed by transcript reconstruction using StringTie.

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


Examine the contents of the bam file using 'samtools':

    %  samtools view alignments.hisat2.bam | head

.

    ERR188245.78785_HWI-ST661:130:C037KACXX:6:1101:8916:31520	137	minigenome	2183	60	4S71M	=	2183	0	GTACGCCTGTAATCCCAGTGACTTGGGAGGCTGAGGCAGGAGAATCGCTTGAACCCGGGAGGCGGAGGTTGCAGT	C@@FFFFFHHHHHJJJJJGHHIJJJJIIJJJJIIJJIIIJEGHJIIIIIJFGGIJJEHFABDBDD;BB2?CBCC@	AS:i:-14	XN:i:0	XM:i:2	XO:i:0	XG:i:0	NM:i:2	MD:Z:14C0T55	YT:Z:UP	NH:i:1
    ERR188245.78785_HWI-ST661:130:C037KACXX:6:1101:8916:31520	69	minigenome	2183	0	*	=	2183	0	GGATAATCATGTTCTTGATACACATTTCCTTTTTTTTTGAGATGGAGTCTCGCTGTTGCCCAGGCTGGAGTACAG	CCCFFFFFHHHHHJJJJIJJJJJJJJJJJJJJJJJJJJBC@FCHCCGC==E9@EAEH:@DFFDDDEDDABCDDDE	YT:Z:UP
    ERR188245.525513_HWI-ST661:130:C037KACXX:6:1101:18753:196335	73	minigenome	2183	60	1S74M	=	2183	0	CGCCTGTAATCCCAGTGACTTGGGAGGCTGAGGCAGGAGAATCGCTTGAACCCGGGAGGCGGAGGTTGCAGTGAG	CCCFFFFFHHHHHJJHIJJJJJJJIJJIJIIJJIJJJGGIJGGGGGICFHIJJIIHEDDBDDBBD<AC?CD:AAC	AS:i:-12	XN:i:0	XM:i:2	XO:i:0	XG:i:0	NM:i:2	MD:Z:14C0T58	YT:Z:UP	NH:i:1
    ERR188245.525513_HWI-ST661:130:C037KACXX:6:1101:18753:196335	133	minigenome	2183	0	*	=	2183	0	CGCCAACTCTTCTATATAATCAGTTTGATGATCTGAATTAGAAAATACCCCTGGATAATCATGTTCTTGATACAC	C@CFFFFFHHHHHJJJJJJJJIJHJJJJJJJJJJGIIGIIJJJJJCIJJJHIJJJJIJJJJJJJJJJIJJJJJIJ	YT:Z:UP
    ERR188401.42420_HWI-ST0814:100:D0BT5ACXX:4:1101:20732:26752	69	minigenome	2183	0	*	=	2183	0	ATCAAGCCAGCCTGACCAACATGGTGAAACCCCATCTGTACTAAACATAAAAAAATTAGCCTGGCATGGTGGTGT	@CCFFFFFHHHHHJJJIJJIJJJJHGIIJIIJJJIJJJHFHIIJICHIJIJJIIIJGICEHGHFFFFEE;CD@?B	YT:Z:UP
    ERR188401.66672_HWI-ST0814:100:D0BT5ACXX:4:1101:3195:41421	73	minigenome	2183	60	75M	=	2183	0	GCCTGTAATCCCAGTGACTTGGGAGGCTGAGGCAGGAGAATCGCTTGAACCCGGGAGGCGGAGGTTGCAGTGAGC	CCCFFFFFHHHHHJFHJJJJJJJIJJJJJIJJJJIJIIIIGAFDHIGIIIIJJJHEBD?BDBBD8?CD@CACACD	AS:i:-10	XN:i:0	XM:i:2	XO:i:0	XG:i:0	NM:i:2	MD:Z:14C0T59	YT:Z:UP	NH:i:1
    ERR188401.66672_HWI-ST0814:100:D0BT5ACXX:4:1101:3195:41421	133	minigenome	2183	0	*	=	2183	0	TTTTGAGATGGAGTCTCGCTGTTGCCCAGGCTGGAGTACAGTGGCGCGATCTTAGCTCACTGCAACCTCCGCCTC	CCCFFFFFHHHHHJJJIJJIJHJJJJJJJJJIEBHIBFHIIECHIJJGIGHIIJJHHHEHFFFFFFFEEDDDDDD	YT:Z:UP
    ERR188401.42420_HWI-ST0814:100:D0BT5ACXX:4:1101:20732:26752	153	minigenome	2183	60	1S74M	=	2183	0	CGCCTGTAATCCCAGTGACTTGGGAGGCTGAGGCAGGAGAATCGCTTGAACCCGGGAGGCGGAGGTTGCAGTGAG	DDEEDCEEFFFFHHGHECFJIGIGFJHIIHGIGJJJIHGJJIJJJJJJHGJIJJJJJJJJJJHGHHHFFFFFCCC	AS:i:-11	XN:i:0	XM:i:2	XO:i:0	XG:i:0	NM:i:2	MD:Z:14C0T58	YT:Z:UP	NH:i:1
    ERR188428.130590_HWI-ST0814:100:D0BT5ACXX:4:1101:14424:73163	69	minigenome	2185	0	*	=	2185	0	AAAAAATTAATGTGTATCCAGGACATTTTAAAAACCTGTACACAGTGTTTATTGTGGTTAGGAAGCAATTTCCCA	CCCFFFFFHHHHHJIIJJJJJIJJJJJJJJJJJIHIJJJIJJJIJGGGIJJJJJIJJJJJJJJJJJJJJIHGHHG	YT:Z:UP
    ERR188428.130590_HWI-ST0814:100:D0BT5ACXX:4:1101:14424:73163	153	minigenome	2185	60	73M2S	=	2185	0	CTGTAATCCCAGTGACTTGGGAGGCTGAGGCAGGAGAATCGCTTGAACCCGGGAGGCGGAGGTTGCAGTGAGCGG	DDDDDEDDEFFFFFFFHHHHJJIJIJIIJJJJJJJJJJJJJJJJHF@IJJJJJJJJJJJJJJHHGHHFFFFFCCC	AS:i:-12	XN:i:0	XM:i:2	XO:i:0	XG:i:0	NM:i:2	MD:Z:12C0T59	YT:Z:UP	NH:i:1


>What do the different fields represent? Which is the sam flag?

>Use the <https://broadinstitute.github.io/picard/explain-flags.html> utility to decipher the different flag values

<img src="images/DecodingSamFlags.png">

### Examine read alignments in [IGV](http://software.broadinstitute.org/software/igv/)

Before we can view the alignments, we need to index the bam file like so:

    %  samtools index alignments.hisat2.bam

    (which creates an alignments.hisat2.bam.bai index file)

Also, we need to index the minigenome.fa file like so:

    % samtools faidx minigenome.fa

     (which creates a minigenome.fa.fai index file)

Download the following files onto your laptop:

    minigenome.fa
    minigenome.fa.fai
    minigenome.gtf
    alignments.hisat2.bam
    alignments.hisat2.bam.bai

>Load the minigenome.fa file into IGV via the 'Genomes->Load genome from file' menu option.

>Load the alignments.hisat2.bam and minigenome.gtf via 'File->Load from file' menu option.

<img src="images/IGV_minigenome.png">


## Transcript reconstruction from read alignments using StringTie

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

>Download and load the stringtie.gtf file into IGV.  How do the stringtie transcript structures compare to the reference transcripts?

### Notes on using StringTie on typical data sets involving multiple biological replicates.

*  if/when you have multiple biological replicates, run Hisat2/StringTie on each biological replicate separately to generate replicate-specific GTF files, then use 'stringtie merge' to merge the multiple gtf files into a single final gtf file.

*  consider including the reference annotation gtf file as a guide to help with transcript reconstruction.  (ie. stringtie -G reference.gtf ...).  If new isoforms are evident in the read alignments, they'll be integrated into the reference transcript annotations to generate a new comprehensive transcript set that includes the original annotations.



