# Running Stacks at Lausanne: common practice and useful scripts

Here are a few useful scripts to use in the process of running RADdata through Stacks on the Lausanne infrastructure.

Note that this is a more-than-brief overview of the possibilities available when using Stacks, and covers most common use cases only. Before running the pipeline you should read the papers linked to in [Resources](https://github.com/DanJeffries/RADweek/wiki/Resources) and read the manual for each step, linked to in the headers below.

### Getting the data

First, you want to download fastq.gz from the GTF archive . . . we do this with wget. First, copy all of the URLs from the GTF website into a text file on the cluster (or wherever you are working). We then loop over the text file (`URLs.txt`) with a little bash one-liner and use `wget` to pull down each file. 

`for i in $(cat URLs.txt); do wget $i; done`

### Demultiplexing samples

To demultiplex, you need the raw data fastq files (normally gzipped), and a file with the format:

Barcode_1 "tab" Sample_1_name  
Barcode_2 "tab" Sample_2_name  
Barcode_3 "tab" Sample_3_name  
....

We use the [process_radtags](http://catchenlab.life.illinois.edu/stacks/comp/process_radtags.php) script from Stacks. Essentially it checks all reads for the unique barcode and the cut site, and then puts them into a file corresponding to each sample. An example command is below:

`process_radtags -p . -i gzfastq -b barcodes.txt -o demultiplexed/ -cqr -e sbfI > Process_radtags.log 2>&1 &`

where:  
`-i` is the input file type  
`-b` is the barcode file  
`-o` is the output directory  
`-cqr` are the flags for removing low quality reads  
`-e` is to specify the enzyme  

and the `> Process_radtags.log 2>&1 &` tells the program to write both STDOUT and STDERR to a log file.

This step will be slightly different for PE data, see the manual for details on how to deal with this.

### Running [Ustacks](http://catchenlab.life.illinois.edu/stacks/comp/ustacks.php)

Ustacks clusters reads in each sample into loci, based on the parameters you give it - it is one of the most important steps in the pipeline, so it is worth considering carefully which values you use for each parameter. The most important two parameters are probably `-M` and `-m` which correspond to the mismatch allowed between two alleles of the same locus, and the minimum coverage for a stack to be retained respecitively. 

Ustacks must be run independently for each sample, and each run is independent of the others, so they can be run in parallel to save time. If using a cluster, we can submit each sample as an independent job, and save a huge amount of time. 

So, if using the LSF cluster at UNIL, we need to make BSUB scripts for each sample, containing the Ustacks command. There is a script here: `/home/djeffrie/myscripts/parallel_Ustacks.sh` which needs the directory containing the fastq files and a number from which to start allocating sample ID's. This script will make a bsub script for each sample, and put them in the bsub_scripts folder where the fastqs are located. So run it like this:

`sh /home/djeffrie/myscripts/parallel_Ustacks.sh /FULL/path/to/fastqs 1`

<b>NOTE: Sample IDs must be unique, having the same ID in two samples of the same catalog will screw up the pipeline and you will have to start again from this step, so be very careful if you ever run Ustacks on samples in more than one batch! The ID 0 cannot be used. </b>

You can then submit all the scripts to the LSF clustering queues. The queues will then take care of running things in parallel across the cluster, and queue jobs appropriately. 

You can submit all the bsub scripts like this

`for i in *script.sh; do bsub < $i; done` 

(run this command in the same directory as the bsub scripts)

So that will submit all scripts to the cluster. You then just have to wait (hopefully not too long).

### Running [Cstacks](http://catchenlab.life.illinois.edu/stacks/comp/cstacks.php)

The Cstacks step essentially finds homologous loci across all samples. It produces a catalog of all loci found in all samples, and lists which samples have data for every locus. It initialises the catalog by just adding the first sample, it then searches the loci of a second sample against the first. Where a locus from sample 2 matches a locus that is already in the catalog from sample 1 (within the distance specified by the mismatch parameter `-n`) it adds the information to that existing locus. If a sample 2 locus does not match anything already in the catalog, it is added to the catalog as a new locus. This process is then repeated for every sample in the dataset. 

The Cstacks command line format is a little annoying, so here is a script to make it automatically. You need the Ustacks outputs, a file containing a list of all the samples in the dataset (which you can make using a one liner, something like this: `ls *fq* | cut -f1 -d'.'  > sample_list.txt`, and you need to tell it what value to use for the mismatch parameter `-n`, and how many threads to use (`-p`). Here is how to run the Cstacks script maker. . . 

`python ~/myscripts/RADscriptmakers/Cstacks_script_maker.py  /FULL/path/to/Ustacks_outputs/ /FULL/path/to/write_catalog_to/ /FULL/path/to/sample_list <n_value> <p_value>` 

So this will create a script called `Cstacks_script.sh`. You can then run this like so:

`sh Cstacks_script.sh > cstacks.log 2>&1 &` 

(remembering to capture all outputs to the log file).

Note that this step is not as easily parallelised as the Ustacks step. So it will run for quite a long time. It is best to start it and let it run overnight, but it may take 24-48 hrs for large datasets. The genetic diversity within the dataset also affects the running time. At UNIL, it is best to run this step on dee-serv04 if possible, as there are no queue time limits.

### Running [Sstacks](http://catchenlab.life.illinois.edu/stacks/comp/sstacks.php)

Sstacks is the quickest and simplest step of the pipeline. It simply searches the samples back against the catalog that we just made with Cstacks. Like the Ustacks step, Sstacks is run independently for each sample, which again means that we can submit each sample to the cluster as a separate job, making it a highly parrallelisable step! The process is the same as with Ustacks, we use a script to make a bsub script for each sample, and submit them all at the same time. Run the script-maker script like this:

`sh /home/djeffrie/myscripts/parallel_Sstacks.sh /FULL/path/to/stacks_outputs`

It will make a folder called `Sstacks_bsub_scripts` and fill it with bsub scripts for each sample. We can then move into this directory, and submit the jobs with a for loop like so:

`for i in *script.sh; do bsub < $i; done`

For each sample, Sstacks will add a 5th file to the directory where the other stacks outputs are, a `*matches.tsv.gz` file, which records which catalog locus the loci from that individual sample match to and some genotype information. We should now have 5 files for every sample - it is worth checking this because unless you look through the bsub logs for each job (which will take a very long time), you won't know if Sstacks failed for some reason in some samples. A quick way to check is to run this one liner, which just counts the number of files for each sample prefix:

ls *tsv.gz | cut -f1 -d'.' | uniq -c | less

You should see something like this:

```
5   sample_1
5   sample_2
5   sample_3
3   batch_1
5   sample_4
...

```

Where `batch_1` is the prefix of the catalog, which only has 3 files. 


### Running [Populations](http://catchenlab.life.illinois.edu/stacks/comp/populations.php)

Populations is the step where all the interesting stuff happens (hopefully) and is capable of giving you outputs for a large number of applications in a lot of formats. 

Essentially what we do in populations is filter the catalog for loci which are present in a certain number of samples, and fit some quality checking filters like minimum depth of coverage, and genotype patterns which tell them apart from artifacts. 

Running just the command `populations` will give you the help (or see the populations website linked above). You will see that there are lots of options. So here are the ones most important for us to consider:

```
-P  path to the stacks outputs from the steps above.
-O  path to write populations outputs to
-M  path to the popmap file - very important, has all samples to be included in the populations analyses and the populations that they correspond to. These population assignments will be used to calculate F-statistics so it is very important to get them right
-b  batch ID, just use the same one as throughout previous steps 

## Filtering loci
-p  The minimum number of populations that a RADtag has to be present in for it to be included in the final SNP dataset
-r  The minimum proportion of individuals in a population that a RADtag must be present in for it to be counted for that population. 

    NOTE: the -r filter is performed before the -p filter in the algorithm

-m  The minimum read depth for a locus (2n)
--min_maf The lower threshold for the minor allele frequency (good for getting rid of contamination etc).
--max_obs_het  The maximum proportion of samples (across all populations) that a locus can be heterozygous in (good for removing over-merged loci like paralogs)
-B  If you already know that you do not want to include some loci, put their catalog IDs in a list and submit using this flag. These loci will then not be used in the populations analyses
-W  If you know which loci you DO want to include, put their IDs in a list and submit using this flag. ONLY those loci will be used, none of the other filters (-p, -r, --min_maf, --max_obs_het) will be applied.

## Output options

--vcf  Variant call format (VCF). Can be easily filtered further using something like VCF tools.
--plink  PLINK format, taken by many popgen programs. 
....
```

There are plenty more options, including the ability to calculate Fstats, p-values etc. Take a look at the manual for these.

I tend to run populations on the front end of one of the dee-servers (dee-serv04 or dee-serv06 usually). It doesn't take very long and you are likely going to have to run it several times to tweak your filtering parameters, so its easier to do this on a frontend. 


## Post-Stacks analyses

What comes next really depends on the questions behind the data. But one thing that is always worth doing is looking at the amount of missing data in your samples, the amount of heterozygosity, and the read coverage across samples. In many cases there will be one or two samples which have lower coverages and thus, a lot of missing data. In such cases, it is often best to remove these samples as they can cause quite a few loci to be filtered for bot being present in enough samples. You can retrieve, in some cases, over 1000 extra loci just by removing a few bad samples. 

To facilitate this process, I wrote a python script to generate some summary plots from the VCF file from populations. 

run
`python home/djeffrie/myscripts/RADweek/Summary_plotter.py`
to see help information. An example command might look like this:

`python ~/myscripts/RADweek/Summary_plotter.py /scratch/beegfs/monthly/djeffrie/RADseq_datasets/Yberica/Stacks/Populations_all/batch_1.vcf 1111 False` 

This will generate an output like the one below. Download from [here](https://github.com/DanJeffries/RADweek/blob/master/Summary_plotter_example.png) to take a closer look:

From top to bottom the plots are:
- Missing data per sample
- N heterozygous loci per sample
- Locus coverage per sample
- Coverage Vs Heterozygosity (per sample bottom left)
- Coverage Vs Heterozygosity (per locus bottom right)

[[https://github.com/DanJeffries/RADweek/blob/master/Summary_plotter_example.png]]

I recommend you run populations several times and either run this script or make plots of your own each time to evaluate how your filtering parameters are behaving and if they are appropriate. 







