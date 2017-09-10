## Read Quality Assessment

Running FastQC on all of the fastq files:

    % fastqc *.fq.gz

.

    Started analysis of GSNO-A_1.fq.gz
    Approx 20% complete for GSNO-A_1.fq.gz
    Approx 40% complete for GSNO-A_1.fq.gz
    Approx 60% complete for GSNO-A_1.fq.gz
    Approx 80% complete for GSNO-A_1.fq.gz
    Analysis complete for GSNO-A_1.fq.gz
    Started analysis of GSNO-A_2.fq.gz
    ...


You can see the files generated as output like so, which lists the files according to their time stamps, and newest files will show up at the bottom of the list:

    % ls -ltr

.

    ...
    -rw-r--r-- 1 transcriptomics workshop 414829 Sep  8 18:24 STND-A_1_fastqc.zip
    -rw-r--r-- 1 transcriptomics workshop 358765 Sep  8 18:24 STND-A_1_fastqc.html
    -rw-r--r-- 1 transcriptomics workshop 289845 Sep  8 18:24 STND-A_2_fastqc.zip
    -rw-r--r-- 1 transcriptomics workshop 272388 Sep  8 18:24 STND-A_2_fastqc.html


This generates an html file containing views into the quality of the reads.  From your apache browser link, visit your workspace_denovo/ directory and view the above html files that were generated.

You should see a report like so:  

<img src="images/fastqc_report.png" width=600 />

## MultiQC - exploring well-organized QC metrics across all data sets

[MultiQC](http://multiqc.info) in useful for exploring quality metrics in bulk across all samples.  Fastqc reports are just one of the data types recognized by MultiQC and you're encouraged to explore it's additional capabilities.

To examine all quality control metrics provided by FastQC for all samples in one report, run MultiQC like so:

    % multiqc .

.

    [INFO   ]         multiqc : This is MultiQC v1.2
    [INFO   ]         multiqc : Template    : default
    [INFO   ]         multiqc : Searching '.'
    Searching 52 files..  [####################################]  100%
    [INFO   ]          fastqc : Found 14 reports
    [INFO   ]         multiqc : Compressing plot data
    [INFO   ]         multiqc : Report      : multiqc_report.html
    [INFO   ]         multiqc : Data        : multiqc_data
    [INFO   ]         multiqc : MultiQC complete


Examine which files were generated as a result:

    %  ls -ltr

.

    ...
    -rw-r--r-- 1 transcriptomics workshop 1257173 Sep  8 18:56 multiqc_report.html
    drwxr-xr-x 2 transcriptomics workshop    4096 Sep  8 18:56 multiqc_data


>View the 'multiqc_report.html' via your web browser. Are there any RNA-Seq samples that appear aberrant?

<img src="images/MultiQC.png">



## Quality trimming

In the event that quality trimming is required, we recommend using the Trimmomatic software. According to MacManes (2014), light trimming of reads at or below Phred=5 scores can improve upon the final transcriptome assembly.  For example purposes, simply to demonstrate the effects of trimming on this high quality data set, we'll restrict it to the high value of 36, which should remove those initial bases with quality values < 36 and we should see the results of this in a subsequent run of fastqc on the trimmed reads.

Just to get some experience in running Trimmomatic, try executing it on our sample data as follows:

      % java -jar $TRINITY_HOME/trinity-plugins/Trimmomatic/trimmomatic.jar \
          PE -phred33 GSNO-C_1.fq.gz GSNO-C_2.fq.gz   \
          GSNO-C_1.P.qtrim GSNO-C_1.U.qtrim \
          GSNO-C_2.P.qtrim  GSNO-C_2.U.qtrim \
          SLIDINGWINDOW:4:5 LEADING:36 TRAILING:36 MINLEN:25

.


    TrimmomaticPE: Started with arguments:
    -phred33 GSNO-C_1.fq.gz GSNO-C_2.fq.gz GSNO-C_1.P.qtrim GSNO-C_1.U.qtrim GSNO-C_2.P.qtrim GSNO-C_2.U.qtrim SLIDINGWINDOW:4:5 LEADING:5 TRAILING:5 MINLEN:25
    Multiple cores found: Using 2 threads
    Input Read Pairs: 5555 Both Surviving: 4094 (73.70%) Forward Only Surviving: 1461 (26.30%) Reverse Only Surviving: 0 (0.00%) Dropped: 0 (0.00%)
    TrimmomaticPE: Completed successfully


## Running FastQC on the quality-trimmed reads
Normally, after quality trimming, you would confirm the improved read quality statistics by running FASTQC on the quality-trimmed reads.  For example:

    % fastqc *.P.qtrim

and examine the fastqc reports for the quality-trimmed fastq files.

<img src="images/fastqc_report_postTrimming.png" width=600 />


Note, in the context of running Trinity, it is not necessary that you manually run quality trimming on all of your reads.  Instead, there are options available in Trinity to include automated trimmomatic trimming as shown above (Trinity parameter --trimmomatic).



## Resources to examine: 

*	FASTQC website: http://www.bioinformatics.babraham.ac.uk/projects/fastqc/  and manual
*	Trimmomatic website: http://www.usadellab.org/cms/?page=trimmomatic and manual.
*	MacManes (2014) “On the optimal trimming of high-throughput mRNA sequence data.	http://www.ncbi.nlm.nih.gov/pubmed/?term=24567737
*   MultiQC website: http://multiqc.info 

