##Intro

This site describes a number of shell scripts that we have developed to run a variant calling pipeline for population-level resequencing data, which includes [GATK's HaplotypeCaller](http://www.broadinstitute.org/gatk/), [FreeBayes](https://github.com/ekg/freebayes), and  [Samtools](http://samtools.sourceforge.net) [mpileup](http://samtools.sourceforge.net/mpileup.shtml). The pipeline is tailored for use with [Abel](http://www.uio.no/english/services/it/research/hpc/abel/) in the sense that it triggers a large number of slurm scripts in parallel in order to efficiently use Abel's parallel computing power. The aim is to be able to start the entire pipeline with just a number of clicks, but this is still work in progress. Here's what we've got so far.

##Preparation 

In order to allow the greatest extent of automatization, the pipeline expects standardized names for input sequence files according to the format ``SAMPLE_LIBRARY_REP.fastq.gz``, where ``SAMPLE`` should be an identifier for the sampled individual, ``LIBRARY`` should be an identifier for the DNA library extracted from that individual, and ``REP`` should be an identifier for the mate pair replicate. These three identifiers should be separated with underscores, and there should be no additional underscores in the filename (but can be in the path). All fastq.gz files should sit in the same directory somewhere on ``/work/users/``. For example, ``/work/users/michaelm/aqua_genome/Working/analysis/data/`` looks like this:

	$ ls -l /work/users/michaelm/aqua_genome/Working/analysis/data/
	-rwx------ 1 michaelm users 1855831335 Jul 30 13:47 L01Y007_L001_R1.fastq.gz
	-rwx------ 1 michaelm users 1856424663 Jul 30 13:47 L01Y007_L001_R2.fastq.gz
	-rwx------ 1 michaelm users 1837673868 Jul 30 13:47 L01Y007_L002_R1.fastq.gz
	-rwx------ 1 michaelm users 1839282994 Jul 30 13:47 L01Y007_L002_R2.fastq.gz
	-rwx------ 1 michaelm users 1277786926 Jul 30 13:47 L01Y009_L001_R1.fastq.gz
	-rwx------ 1 michaelm users 1278239970 Jul 30 13:47 L01Y009_L001_R2.fastq.gz
	-rwx------ 1 michaelm users 1266669523 Jul 30 13:47 L01Y009_L002_R1.fastq.gz
	-rwx------ 1 michaelm users 1267661234 Jul 30 13:47 L01Y009_L002_R2.fastq.gz
	-rwx------ 1 michaelm users 1397131138 Jul 30 13:47 L01Y013_L001_R1.fastq.gz
	-rwx------ 1 michaelm users 1397796506 Jul 30 13:47 L01Y013_L001_R2.fastq.gz
	...

In this case, two libraries were prepared for each sample, and mate pairs were sequenced. If you should have for each sample only a single library, or for each library only one sequence file, you should still use file names according to the `SAMPLE_LIBRARY_REP.fastq.gz`, but you could just use the same identifier for all `REP's`, or for each `LIBRARY`, like this:

	$ ls -l /work/users/michaelm/aqua_genome/Working/analysis/data/
	-rwx------ 1 michaelm users 1855831335 Jul 30 13:47 L01Y007_L001_R1.fastq.gz
	-rwx------ 1 michaelm users 1277786926 Jul 30 13:47 L01Y009_L001_R1.fastq.gz
	-rwx------ 1 michaelm users 1397131138 Jul 30 13:47 L01Y013_L001_R1.fastq.gz
	...

By running the pipeline, all `fastq.gz` files in the specified directory will be analysed, so make sure to remove `fastq.gz` files from the directory if they should not be analysed. Of course, we also need a reference genome fasta file that may sit somewhere else. The collection of pipeline scripts are sitting in `/projects/cees/scripts/variant_calling/`:

	$ ls -l /projects/cees/scripts/variant_calling/
	-rw-r--r-- 1 michaelm seq454  4048 Aug  2 19:28 freebayes1.sh
	-rwxr-xr-x 1 michaelm seq454   960 Aug  1 17:28 freebayes1.start
	-rw-r--r-- 1 michaelm seq454  4513 Aug  2 23:44 freebayes2.sh
	-rwxr-xr-x 1 michaelm seq454  1344 Aug  2 20:51 freebayes2.start
	-rw-r--r-- 1 michaelm seq454  2478 Aug  2 23:57 freebayes3.sh
	-rwxr-xr-x 1 michaelm seq454   730 Aug  1 19:18 freebayes3.start
	-rw-r--r-- 1 michaelm seq454  2681 Aug 26 18:57 gatk1.sh
	-rwxr-xr-x 1 michaelm seq454  1141 Aug  3 00:10 gatk1.start
	-rw-r--r-- 1 michaelm seq454  3077 Aug 26 18:58 gatk2.sh
	-rwxr-xr-x 1 michaelm seq454   937 Aug  1 19:38 gatk2.start
	-rw-r--r-- 1 michaelm seq454 10594 Aug 25 15:51 map.sh
	-rwxr-xr-x 1 michaelm seq454  1792 Aug  3 00:10 map.start
	-rw-r--r-- 1 michaelm seq454  9275 Aug 26 11:33 merge.sh
	-rwxr-xr-x 1 michaelm seq454  2311 Aug  3 00:10 merge.start
	...

The easiest way to use these scripts is by loading the variant_calling module:
`$ module load variant_calling`.
 
##Reference genome indexing: prepare.sh
 
The reference genome will need to be indexed for mapping with [bwa](http://bio-bwa.sourceforge.net), for [picard-tools](http://picard.sourceforge.net), and for [GATK](http://www.broadinstitute.org/gatk/), and all this is automatically done with scripts `prepare.sh` and its wrapper script `prepare.start`. If you've loaded the variant_calling module as described above, you can start `prepare.sh` by typing:

	$ prepare.start NOTUR_ACCOUNT REFERENCE

where `NOTUR_ACCOUNT` should be replaced by the Notur account number to which Abel should bill the needed CPU hours. If you're not sure which Notur account you're on, just type `projects`. Also, `REFERENCE` should be replaced by the reference genome file in fasta format (something like `../../../Reference/GenomeScaffolds_with_remaining_large_contigs.fasta`). Index files will be written to the same directory as the reference genome fasta file, and script output will be recorded in file `prepare.out`, which will be written just where you started the script. The output of programs started `prepare.sh` will be written to file `prepare.log`, which will be written in the same directory as `prepare.out`.

##Mapping with bwa: map.sh 

Once the reference is fully indexed, the next step is to map reads for each library against the reference genome. This is done by script `map.sh`, which uses bwa mem for mapping, and is started in parallel for each libary with `map.start`. If mate pair data is available for some or all libraries, these will be used jointly by bwa mem. You can then start parallel mapping by typing

	$ map.start NOTUR_ACCOUNT REFERENCE DATA_DIR
	
Here, the first two arguments, `NOTUR_ACCOUNT` and `REFERENCE` are used in the same way as for `prepare.start` (see above), but a third argument is needed: `DATA_DIR` should be replaced by the name of the directory that holds all `fastq.gz` files to be analysed. Depending on how many `fastq.gz` files you have in your data directory, this script may trigger a (very) large number of parallel runs of `map.sh` at the same time. If things get out of control, you can always monitor your current Abel runs by typing

	$ squeue -u USERNAME

where `USERNAME` should be replaced with your user name. If you need to cancel current runs, you can do that with

	$ scancel RUN_ID

Subsequent to mapping with bwa mem, this script will also perform coordinate sorting with samtools, duplicate marking with picard-tools, indel realignment with GATK, and read group addition based on the standardized input file names, once again using picard-tools. It will write files in format `SAMPLE_LIBRARY.sorted.dedup.realn.rgadd.bam` (plus the corresponding index files `SAMPLE_LIBRARY.sorted.dedup.realn.rgadd.bam.bai`) to the specified data directory, and run report files will be saved as `map.SAMPLE_LIBRARY.out` and `map.SAMPLE_LIBRARY.log` just where you started the run.

##Merging per-library bam files: merge.sh 

This step is only really needed if you have data for more than one library per individual, however, you should still run it even if you only have a single library. The script `merge.sh` combines multiple libraries per individual with picard-tools, and then does a new round of samtools sorting, picard-tools deduplication, and GATK indel realignment on the merged file. Once again, `merge.sh` can be started in parallel for all samples, using the wrapper script `merge.start`. The output files will be named `SAMPLE.merged.sorted.dedup.realn.bam` and saved to the data directory (together with index files named `SAMPLE.merged.sorted.dedup.realn.bam.bai`). The reason why you should still run `merge.start`, even if you have only a single library is that downscream scripts within this pipeline expect files named `SAMPLE.merged.sorted.dedup.realn.bam` in that directory. As a solution, `merge.start` detects whether multiple libraries are present for each individual, and where that is not the case, it simply copies the file from `SAMPLE_LIBRARY.sorted.dedup.realn.rgadd.bam `to `SAMPLE.merged.sorted.dedup.realn.bam` (and `SAMPLE_LIBRARY.sorted.dedup.realn.rgadd.bam.bai` to `SAMPLE.merged.sorted.dedup.realn.bam.bai`), without submitting jobs to the Abel queue at all. Just like `map.start`, you start `merge.start` with

	$ merge.start NOTUR_ACCOUNT REFERENCE DATA_DIR

Run report files will be named `merge.SAMPLE.out` and `merge.SAMPLE.log`, and saved to the directory, in which you started the script.