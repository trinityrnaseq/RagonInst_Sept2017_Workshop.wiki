# Running Trinity

When running Trinity on a set of RNA-Seq data involving multiple samples and replicates per sample, we aim to build a single assembly containing all reads.  Because Trinity requires a lot of RAM and can take hours to days to run on large data sets, we're only going to run Trinity here on a small set of data as a way of getting the 'Trinity experience'.  For downstream analysis (further below), you'll use a Trinity assembly provided to you that is based on having assembled all the reads and took 2 hours to complete.  Your assembly will take ~10 minutes or so.

Trinity can be executed on a single set of reads or on many sets of reads. In the case where there are many samples and replicates, it's easiest to run Trinity using a 'samples' file that describes the individual read sets and relationships among them (ie. different replicates for individual sample types - such as experimental conditions or tissue types).

We provided a samples file for use with the C. glabrata data, called 'samples.txt'.

View the contents of this file like so:

    % cat samples.txt

.

    GSNO	GSNO-A	GSNO-A_1.fq.gz	GSNO-A_2.fq.gz
    GSNO	GSNO-B	GSNO-B_1.fq.gz	GSNO-B_2.fq.gz
    GSNO	GSNO-C	GSNO-C_1.fq.gz	GSNO-C_2.fq.gz
    STND	STND-A	STND-A_1.fq.gz	STND-A_2.fq.gz
    STND	STND-B	STND-B_1.fq.gz	STND-B_2.fq.gz
    STND	STND-C	STND-C_1.fq.gz	STND-C_2.fq.gz


Now run Trinity to assemble those reads:

    % Trinity --seqType fq  --samples_file samples.txt  --CPU 2 --max_memory 2G 


.

    ______  ____   ____  ____   ____  ______  __ __
    |      ||    \ |    ||    \ |    ||      ||  |  |
    |      ||  D  ) |  | |  _  | |  | |      ||  |  |
    |_|  |_||    /  |  | |  |  | |  | |_|  |_||  ~  |
      |  |  |    \  |  | |  |  | |  |   |  |  |___, |
      |  |  |  .  \ |  | |  |  | |  |   |  |  |     |
      |__|  |__|\_||____||__|__||____|  |__|  |____/

    Left read files: $VAR1 = [
              'GSNO-A_1.fq.gz',
              'GSNO-B_1.fq.gz',
              'GSNO-C_1.fq.gz',
              'STND-A_1.fq.gz',
              'STND-B_1.fq.gz',
              'STND-C_1.fq.gz'
            ];
    Right read files: $VAR1 = [
               'GSNO-A_2.fq.gz',
               'GSNO-B_2.fq.gz',
               'GSNO-C_2.fq.gz',
               'STND-A_2.fq.gz',
               'STND-B_2.fq.gz',
               'STND-C_2.fq.gz'
        ];

    ...


Running Trinity on this data set may take ~10 minutes.  You'll see it progress through the various stages, starting with Jellyfish to generate the k-mer catalog, then followed by Inchworm to assemble 'draft' contigs, Chrysalis to cluster the contigs and build de Bruijn graphs, and finally Butterfly for tracing paths through the graphs and reconstructing the final isoform sequences. 

Running a typical Trinity job requires ~1 hour and ~1G RAM per ~1 million PE reads. You'd normally run it on a high-memory machine and let it churn for hours or days.

The assembled transcripts will be found at 'trinity_out_dir/Trinity.fasta'.

Just to look at the top few lines of the assembled transcript fasta file, you can run:

    % head test_trinity_outdir/Trinity.fasta 

and you can see the Fasta-formatted Trinity output:

    >TRINITY_DN0_c0_g1_i1 len=397 path=[741:0-396] [-1, 741, -2]
    GCACACTACCGTTCTGTATTGAACAACAGTGAGGTTGTTGACAAGATCGAGCGTTATGTG
    AAGTCGTACAGCCCTGTTACAGTGGACACATCTAAGCAGTTGGGTGCTATTGCGTCCTTC
    GAGAAGTTGGCGTTGGAGAATGCCAAGGAGACCGAGGAGATTGTCTCCAAGGAACTAAAG
    GCTTTGAAGGAGACGTTGGCTAACATAGAGTCTGCTAGACCATTTGACCAGTTGACTGTT
    GACGAGTTGGTCAAGGCTAAGCCAGAGATCGACGAAAGAGTCGCGGAGTTGGTTAAGAAC
    GGTAAGTGGGAAATCCCATCGTACTACCAGAAGTTCGGCAACATGTCTGTTATGTGAGGT
    GCCCCTTGATAATTTTGAAGTTTACAGAATCTCAACT
    >TRINITY_DN0_c0_g2_i1 len=206 path=[1:0-205] [-1, 1, -2]
    GAACGGTAGTGTGCAAAATCAACCTCAACTGGCTGTTGCTCTAACTCAAACAGCTGTCTA


>Note, the sequences you see will likely be different, as the order of sequences in the output is not deterministic.

The FASTA sequence header for each of the transcripts contains the identifier for the transcript (eg. 'TRINITY_DN889_c0_g1_i1'), the length of the transcript, and then some information about how the path was reconstructed by the software by traversing nodes within the graph. 
 

It is often the case that multiple isoforms will be reconstructed for the same 'gene'.  Here, the 'gene' identifier corresponds to the prefix of the transcript identifier, such as 'TRINITY_DN506_c0_g1', and the different isoforms for that 'gene' will contain different isoform numbers in the suffix of the identifier (eg. TRINITY_DN506_c0_g1_i1 and TRINITY_DN506_c0_g1_i2 would be two different isoform sequences reconstructed for the single gene TRINITY_DN506_c0_g1).  It is useful to perform certain downstream analyses, such as differential expression, at both the 'gene' and at the 'isoform' level.



## Using Bandage

The Bandage software provides a graphical interface for navigating the structures of assemblies and can be useful for exploring complex transcript isoform structures.

Try downloading Bandage from <https://rrwick.github.io/Bandage/>, and loading and viewing your Trinity.fasta file.


