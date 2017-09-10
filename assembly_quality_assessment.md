## Evaluating the assembly

There are several ways to quantitatively as well as qualitatively assess the overall quality of the assembly, and we outline many of these methods at our [Trinity wiki](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Assembly-Quality-Assessment).  


For convenience, create a symbolic link to the Trinity.fasta file from within your workspace_denovo/ directory:

    %  ln -s trinity_out_dir/Trinity.fasta


### Assembly Statistics that are *NOT* very useful

You can count the number of assembled transcripts by using 'grep' to retrieve only the FASTA header lines and piping that output into 'wc' (word count utility) with the '-l' parameter to just count the number of lines.

    % grep '>' Trinity.fasta | wc -l

>How many were assembled?

It's useful to know how many transcript contigs were assembled, but it's not very informative.  The deeper you sequence, the more transcript contigs you will be able to reconstruct.  It's not unusual to assemble over a million transcript contigs with very deep data sets and complex transcriptomes, but as you'll see below (in the section containing the more informative guide to assembly assessment) a fraction of the transcripts generally best represent the input RNA-Seq reads.


#### Examine assembly stats

Capture some basic statistics about the Trinity assembly:

     % $TRINITY_HOME/util/TrinityStats.pl Trinity.fasta

.

    ################################
    ## Counts of transcripts, etc.
    ################################
    Total trinity 'genes':	388 
    Total trinity transcripts:	399
    Percent GC: 44.71

    ########################################
    Stats based on ALL transcript contigs:
    ########################################
    
    Contig N10: 807
    Contig N20: 624
    Contig N30: 505
    Contig N40: 429
    Contig N50: 375
    
    Median contig length: 303
    Average contig: 358.85
    Total assembled bases: 143182
    
    
    #####################################################
    ## Stats based on ONLY LONGEST ISOFORM per 'GENE':
    #####################################################
    
    Contig N10: 800
    Contig N20: 624
    Contig N30: 498
    Contig N40: 428
    Contig N50: 370
    
    Median contig length: 299
    Average contig: 355.56
    Total assembled bases: 137959


The total number of reconstructed transcripts should match up identically to what we counted earlier with our simple 'grep | wc' command.  The total number of 'genes' is also reported - and simply involves counting up the number of unique transcript identifier prefixes (without the _i isoform numbers).  When the 'gene' and 'transcript' identifiers differ, it's due to transcripts being reported as alternative isoforms for the same gene.  In our tiny example data set, we unfortunately do not reconstruct any alternative isoforms, and note that alternative splicing in this yeast species may be fairly rare. Tackling an insect or mammal transcriptome would be expected to yield many alternative isoforms.

You'll also see 'Contig N50' values reported.  You'll remmeber from the earlier lectures on genome assembly that the 'N50 statistic indica
tes that at least half of the assembled bases are in contigs of at least that contig length'.  We extend the N50 statistic to provide N40,
 N30, etc. statistics with similar meaning. As the N-value is decreased, the corresponding length will increase.  

Most of this is not quantitatively useful, and the values are only reported for historical reasons - it's simply what everyone used to do in the early days of transcriptome assembly. The N50 statistic in RNA-Seq assembly can be easily biased in the following ways:

* Overzealous reconstruction of long alternatively spliced isoforms: If an assembler tends to generate many different 'versions' of splicing for a gene, such as in a combinatorial way, and those isoforms tend to have long sequence lengths, the N50 value will be skewed towards a higher value.

* Highly sensitive reconstruction of lowly expressed isoforms:  If an assembler is able to reconstruct transcript contigs for those transcirpts that are very lowly expressed, these contigs will tend to be short and numerous, biasing the N50 value towards lower values.  As one sequences deeper, there will be more evidence (reads) available to enable reconstruction of these short lowly expressed transcripts, and so deeper sequencing can also provide a downward skew of the N50 value.


### Assembly statistics that are *MORE* useful

We now move into the section containing more meaningful metrics for evaluating your transcriptome assembly.


#### Representation of reads

A high quality transcriptome assembly is expected to have strong representation of the reads input to the assembler.  By aligning the RNA-Seq reads back to the transcriptome assembly, we can quantify read representation.  In Trinity, we have a script that will count the number of reads that are found as properly paired alignments in addition to those that align to separate contigs (improperly paired), in addition to those cases where only one of the paired reads (the left or the right read of the pair) aligns to a contig.  Run the following, first using bowtie2 to generate alignments and then counting the number of reads according to alignment configurations:

>Note, for the sake of time and compute resources, we'll run this on the small set of reads we extracted earlier, but normally you would run this on each of your sets of reads.


First build a bowtie2 index for the Trinity assembly:

    % bowtie2-build Trinity.fasta Trinity.fasta


Next align the reads to the Trinity assembly and generate a readname-sorted bam file:

    % bowtie2 --local --no-unal -x trinity_out_dir/Trinity.fasta \
        -q -1 STND-A_1.fq.gz -2 STND-A_2.fq.gz | \
        samtools view -Sb | samtools sort -o bowtie2.bam

.


    3933 reads; of these:
      3933 (100.00%) were paired; of these:
        759 (19.30%) aligned concordantly 0 times
       2994 (76.13%) aligned concordantly exactly 1 time
        180 (4.58%) aligned concordantly >1 times
       ----
       759 pairs aligned concordantly 0 times; of these:
        46 (6.06%) aligned discordantly 1 time
       ----
       713 pairs aligned 0 times concordantly or discordantly; of these:
         1426 mates make up the pairs; of these:
           735 (51.54%) aligned 0 times
           682 (47.83%) aligned exactly 1 time
             9 (0.63%) aligned >1 times
    90.66% overall alignment rate




Generally, in a high quality assembly, you would expect to see at least ~70% and at least ~70% of the reads to exist as proper pairs. If you find a large number of 'improper_pairs', it generally indicates that both paired reads align to the assembly, but they align to different transcript contigs - which is usually the sign of a fractured assembly. In that case, deeper sequencing and assembly of more reads would be expected to lead to major improvements here.


### Using IGV to examine read support for assembled transcripts

Every assembled transcript is only as valid as the reads that support it.  If you ever want to examine the read support for one of your favorite transcripts, you could do this using the IGV browser.

Try setting up IGV on your machine by visiting [the IGV website](http://software.broadinstitute.org/software/igv/download) and clicking on oen of the Java Web Start icons in the middle of the page.  For most of you, the 'Launch with 2GB' webstart button should be appropriate.

In order to view the bam file in IGV, it needs to first be indexed.  

Index the bam file (generating a corresponding .bai file) like so:

    %  samtools index  bowtie2.bam

also index the fasta file (generating a corresponding .fai file) using a different command:

    % samtools faidx trinity_out_dir/Trinity.fasta

Download the following data files from your apache link for viewing locally in IGV:

*  Trinity.fasta  (in the workspace_denovo/trinity_out_dir/)
*  Trinity.fasta.fai  
*  bowtie2.coordSorted.bam  (in workspace_denovo/)
*  bowtie2.coordSorted.bam.bai 

>Note, if you do not find each of the files listed in your apache browser, try refreshing the page to get a fresh view.  Right-click each of the files and 'save as' to download them to your computer.

Load in the 'Trinity.fasta' file as a 'genome' via the IGV 'Genomes'->'Load Genome from File' menu.

Load in the 'bowtie2.coordSorted.bam' file via the IGV 'File'->'Load from File' menu. (Again, be sure this is the coordinate-sorted version and NOT the name-sorted version.)


Take some time to familiarize yourself with IGV. Look at a few transcripts and consider the read support. View the reads as pairs to examine the paired-read linkages.

From your earlier expression data (counts matrix), try finding a highly expressed transcript and view alignments to it within IGV.

<img src="images/IGV_view.png" width=600 />


#### Assess number of full-length coding transcripts

Another very useful metric in evaluating your assembly is to assess the number of fully reconstructed coding transcripts.  This can be done by performing a BLASTX search of your assembled transcript sequences to a high quality database of protein sequences, such as provided by [SWISSPROT](http://www.uniprot.org/).  Searching a large protein database using BLASTX can take a while - longer than we want during this workshop, so instead, we'll search the mini-version of SWISSPROT that comes installed in our data/ directory 'mini_sprot.pep':

Take a look at the protein database:

    %  less mini_sprot.pep

>press 'q' to quit out of the 'less' utility

Before we can perform a blast search against this protein database, we must first index it using the 'makeblastdb' utility:

    % makeblastdb -in mini_sprot.pep -dbtype prot

Now we can perform a blast search.  The 'blastx' utility in the BLAST suite of search tools uses a nucleotide sequence as a query and searches for matches against a protein database examining each of the six possible reading frames in the transcript sequence.

    % blastx -query trinity_out_dir/Trinity.fasta -db mini_sprot.pep \
        -out blastx.outfmt6 -evalue 1e-20 \
        -num_threads 2 -max_target_seqs 1 -outfmt 6

The above blastx command will have generated an output file 'blastx.outfmt6', storing only the single best matching protein given the E-value threshold of 1e-20.  By running another script in the Trinity suite, we can compute the length representation of best matching SWISSPROT matches like so:

Examine the format of the blastx output file:

    % head blastx.outfmt6

.

    # Fields: query id, subject id, % identity, alignment length, mismatches, gap opens, q. start, q. end, s. start, s. end, evalue, bit score

        (query)             (db-hit) (per-id)                           (E-value)
    TRINITY_DN0_c0_g1_i1	ATP7_KLULA	66.10	118	40	0	1	354	57	174	1e-54	 167
    TRINITY_DN0_c0_g2_i1	ATP7_KLULA	80.00	60	12	0	182	3	1	60	2e-29	99.8
    TRINITY_DN11_c0_g1_i1	RS13_YEAST	97.35	151	4	0	496	44	1	151	1e-103	 293
    TRINITY_DN12_c0_g1_i1	ADH1_YEAST	93.41	91	6	0	59	331	81	171	4e-58	 180
    TRINITY_DN12_c0_g2_i1	ADH1_YEAST	88.71	62	7	0	188	3	2	63	2e-38	 127
    TRINITY_DN13_c0_g1_i1	HSP75_CANGA	100.00	94	0	0	283	2	492	585	3e-44	 146
    TRINITY_DN14_c0_g1_i1	RS24B_YEAST	95.90	122	5	0	367	2	1	122	7e-69	 202
    TRINITY_DN15_c0_g1_i1	RL21A_YEAST	93.88	147	9	0	442	2	1	147	4e-100	 283
    TRINITY_DN17_c0_g1_i1	PUT4_YEAST	84.85	66	10	0	199	2	365	430	3e-33	 115
    TRINITY_DN19_c0_g1_i1	CCPR_CANGA	100.00	151	0	0	455	3	78	228	1e-113	 325


Based on the length of the transcript match in comparison to the length of the swissprot protein sequence, we can identify and count those transcripts that are considered full-length or nearly full-length.  The following script tabulates the counts of transcripts according to bins of percent protein length covered: 


    ${TRINITY_HOME}//util/analyze_blastPlus_topHit_coverage.pl blastx.outfmt6 \
       trinity_out_dir/Trinity.fasta mini_sprot.pep \
       | column -t 

.

    #hit_pct_cov_bin  count_in_bin  >bin_below
    100               79            79
    90                18            97
    80                12            109
    70                18            127
    60                9             136
    50                18            154
    40                24            178
    30                29            207
    20                34            241
    10                5             246


The above table lists bins of percent length coverage of the best matching protein sequence along with counts of proteins found within that bin.  For example, 79 proteins are matched by more than 90% of their length up to 100% of their length.  There are 18 matched by more than 80% and up to 90% of their length.

The third column provides a running total, indicating that 97 transcripts match more than 80% of their length, and 109 transcripts match more than 70% of their length, etc.

>In typical RNA-Seq data sets, these numbers of nearly full-length transcripts measure in the thousands.  The small numbers above are due to us tackling a very small data set for demonstration purposes only.

The count of full-length transcripts is going to be dependent on how good the assembly is in addition to the depth of sequencing, but should saturate at higher levels of sequencing.  Performing this full-length transcript analysis using assemblies at different read depths and plotting the number of full-length transcripts as a function of sequencing depth will give you an idea of whether or not you've sequenced deeply enough or you should consider doing more RNA-Seq to capture more transcripts and obtain a better (more complete) assembly.


We'll explore some additional metrics that are useful in assessing the assembly quality below, but they require that we estimate expression values for our transcripts, so we'll tackle that first.


### Another look at assembly quality statistics: ExN50

Although we outline above several of the reasons for why the contig N50 statistic is not a useful metric of assembly quality, below we describe the use of an alternative statistic - the ExN50 value, which we assert is more useful in assessing the quality of the transcriptome assembly. The ExN50 indicates the N50 contig statistic (as earlier) but restricted to the top most highly expressed transcripts.


Before we're able to compute the ExN50 statistic, we need to quantitate expression values for our transcripts in each of our samples.  For quantitation, we're going to use the 'salmon' software.  The Trinity software suite includes a utility that will run salmon on each of the samples as listed in our 'samples.txt' file:

    % util/align_and_estimate_abundance.pl --seqType fq
        --samples_file samples.txt \
        --transcripts trinity_out_dir/Trinity.fasta \
        --est_method salmon \
        --trinity_mode \
        --prep_reference 


The above command iterated through each of the samples listed in the 'samples.txt' file and executed salmon to quantify expression based on each set of paired reads.  Examine the new contents of your directory:

    % ls -ltr

.

    ...
    drwxr-xr-x   9 bhaas  CHARLES\Domain Users     306 Sep  8 20:04 GSNO-B
    drwxr-xr-x   9 bhaas  CHARLES\Domain Users     306 Sep  8 20:04 GSNO-A
    drwxr-xr-x   9 bhaas  CHARLES\Domain Users     306 Sep  8 20:04 STND-A
    drwxr-xr-x   9 bhaas  CHARLES\Domain Users     306 Sep  8 20:04 GSNO-C
    drwxr-xr-x   9 bhaas  CHARLES\Domain Users     306 Sep  8 20:04 STND-C
    drwxr-xr-x   9 bhaas  CHARLES\Domain Users     306 Sep  8 20:04 STND-B


As shown above, you should find a separate subdirectory for each of your samples.  Inspect the contents of one of them:

    %  ls -ltr GSNO-B

Within you should find 'quant.sf' and 'quant.sf.genes', corresponding to the transcript and gene-level expression quantitations.  The format of the transcript 'quant.sf' file is like so:

    % head GSNO-B/quant.sf | column -t 

.

    Name                   Length  EffectiveLength  TPM      NumReads
    TRINITY_DN0_c0_g1_i1   397     264.012          0        0
    TRINITY_DN0_c0_g2_i1   206     75.8316          834.956  1
    TRINITY_DN1_c0_g1_i1   258     125.699          503.71   1
    TRINITY_DN10_c0_g1_i1  285     152.255          415.855  1
    TRINITY_DN11_c0_g1_i1  525     392.012          4522.44  28
    TRINITY_DN12_c0_g1_i1  333     200.122          316.387  1
    TRINITY_DN12_c0_g2_i1  233     101.189          1877.17  3
    TRINITY_DN13_c0_g1_i1  283     150.256          2949.72  7
    TRINITY_DN14_c0_g1_i1  416     283.012          11633.6  52



The 'NumReads' column provides the count of reads that are assigned to the corresponding transcript, and the 'TPM' column provides the normalized expression value as 'transcripts per million'.

In the following steps, we'll create matrix files containing the counts and expression values as transcripts vs. samples.  To do this, we first create a list of the 'quant.sf' files corresponding to our samples:

    % ls -1 */quant.sf | tee quant_files.txt

.

    GSNO-A/quant.sf
    GSNO-B/quant.sf
    GSNO-C/quant.sf
    STND-A/quant.sf
    STND-B/quant.sf
    STND-C/quant.sf


>The linux 'tee' utility writes to a file as well as to the terminal.

Now build an expression matrix like so:

    % ${TRINITY_HOME}/util/abundance_estimates_to_matrix.pl \
        --est_method salmon \
        --quant_files quant_files.txt \
        --name_sample_by_basedir


Check to see the new output files generated (hint:  'ls -ltr').   You should find an expression matrix 'salmon.TMM.EXPR.matrix' and a counts matrix 'salmon.counts.matrix'.

Examine the top of the counts matrix:

    %  head -n20 salmon.counts.matrix

.

        GSNO-A	GSNO-B	GSNO-C	STND-A	STND-B	STND-C
    TRINITY_DN38_c0_g2_i1	0	0	1	4	1	3
    TRINITY_DN36_c0_g1_i1	4	1	1	0	1	3
    TRINITY_DN204_c0_g1_i1	5	1	3	1	3	4
    TRINITY_DN20_c0_g2_i1	13	14	12	2	0	2
    TRINITY_DN39_c0_g1_i1	3	2	1	8	2	3
    TRINITY_DN163_c0_g1_i1	6	6	7	8	8	1
    TRINITY_DN24_c0_g1_i1	4	1	10	0	1	0
    TRINITY_DN211_c0_g1_i1	0	1	0	3	3	0
    TRINITY_DN334_c0_g1_i1	1	3	2	0	1	2
    TRINITY_DN131_c0_g1_i1	7	7	5	2	0	0
    TRINITY_DN69_c0_g2_i1	2	3	1	5	3	1
    TRINITY_DN38_c0_g1_i1	0	0	0	5	5	3
    TRINITY_DN245_c0_g1_i1	48	49	55	17	8	9
    TRINITY_DN17_c0_g1_i1	1	1	0	5	4	9
    TRINITY_DN247_c0_g1_i1	0	0	0	9	6	4
    TRINITY_DN36_c0_g2_i1	3	4	5	4	1	2
    TRINITY_DN292_c0_g1_i1	8	4	3	0	0	3
    TRINITY_DN4_c0_g1_i1	1	0	0	4	2	6
    TRINITY_DN32_c0_g1_i1	10.1834	9.41059	11.755	4	1	1.31355


Why might some values be showing up as having fractional values?


Now that we have our expression matrix, we can examine our assembly ExN50 statistics:


Compute the ExN50 values like so:

    % $TRINITY_HOME/util/misc/contig_ExN50_statistic.pl Trinity_trans.TMM.EXPR.matrix \
         Trinity.fasta > ExN50.stats

View the contents of the above output file:

    % cat ExN50.stats  | column -t

.

    E	ExN50	num_transcripts
    1	247	1 
    3	328	2 
    5	247	3 
    6	328	4
    7	258	5
    8	328	6
    9	328	7
    10	328	8
    ...
    35	434	49
    36	434	52
    37	434	54
    38	446	56
    39	443	59
    40	443	61
    41	434	64
    42	434	67
    ...
    92	385	325
    93	380	334
    94	376	343
    95	376	353
    96	375	363
    97	375	373
    98	375	384
    100	375	399


The N50 based on all expressed transcript contigs (E100) is 375, but we find the peak N50 when excluding the most lowly expressed transcripts.  The peak ExN50 can vary considerably depending on the assembly, and it can often be an indicator of the quality of the assembly.


Try plotting the ExN50 statistics:

    % $TRINITY_HOME/util/misc/plot_ExN50_statistic.Rscript ExN50.stats

The above command will generate a pdf file 'ExN50.stats.plot.pdf' containing the plot of N50 contig length vs. percent of expression data. View the pdf file within your browser via the apache link.

<img src="images/ExN50-Cglabrata_small.png" width=300>

The above ExN50 plot is not terribly meaningful because this small demo data set is far from representative of a typical rna-seq data set.  An ExN50 plot for a larger sampling of these C. glabrata rna-seq data provides the following plot:

<img src="images/ExN50_plot.png" width=600 />


As you can see, the N50 value will tend to peak at a value higher than that computed using the entire data set.  With a high quality transcriptome assembly, the N50 value tends to peak at ~90% or higher amount of the expression data for a high quality assembly. Reporting the ExN50 contig length and corresponding Ex transcript count are more meaningful than reporting statistics based on the entire set of assembled transcripts.

Other examples of ExN50 plots based on assemblies varying the number of input reads are available here:

<https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome%20Contig%20Nx%20and%20ExN50%20stats>

You can see that as you sequence deeper, you'll end up with an assembly that has an ExN50 peak that approaches the use of ~90% or more of the expression data.





