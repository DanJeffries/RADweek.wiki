Here are a few useful scripts to use in the process of running RADdata through our pipeline.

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

where `-i` is the input file type  
`-b` is the barcode file  
`-o` is the output directory  
`cqr` are the flags for removing low quality reads  
`-e` is to specify the enzyme  

and the `> Process_radtags.log 2>&1 &` tells the program to write both STDOUT and STDERR to a log file.

### Running [Ustacks](http://catchenlab.life.illinois.edu/stacks/comp/ustacks.php)

Ustacks clusters reads in each sample into loci, based on the parameters you give it - it is one of the most important steps in the pipeline, so it is worth considering carefully which values you use for each parameter. The most important two parameters are probably `-M` and `-m` which correspond to the mismatch allowed between two alleles of the same locus, and the minimum coverage for a stack to be retained respecitively. 

Ustacks must be run independently for each sample, and each run is independent of the others, so they can be run in parallel to save time. If using a cluster, we can submit each sample as an independent job, and save a huge amount of time. 

So, if using the LSF cluster at UNIL, we need to make BSUB scripts for each sample, containing the Ustacks command. There is a script here: `/home/djeffrie/myscripts/parallel_Ustacks.sh` which needs the directory containing the fastq files and a number from which to start allocating sample ID's. This script will make a bsub script for each sample, and put them in the bsub_scripts folder where the fastqs are located. So run it like this:

`sh /home/djeffrie/myscripts/parallel_Ustacks.sh /FULL/path/to/fastqs 1`

You can then submit all the scripts to the LSF clustering queues. The queues will then take care of running things in parallel across the cluster, and queue jobs appropriately. 

You can submit all the bsub scripts like this

`for i in *script.sh; do bsub < $i; done` 

(run this command in the same directory as the bsub scripts)

So that will submit all scripts to the cluster. You then just have to wait (hopefully not too long).

### Running [Cstacks](http://catchenlab.life.illinois.edu/stacks/comp/cstacks.php)

The Cstacks step essentially finds homologous loci across all samples. It produces a catalog of all loci found in all samples, and lists which samples have data for every locus. It initialises the catalog by just adding the first sample, it then searches the loci of a second sample against the first. Where a locus from sample 2 matches a locus that is already in the catalog from sample 1 (within the distance specified by the mismatch parameter `-n`, it adds the information to that existing locus. If a sample 2 locus does not match anything already in the catalog, it is added to the catalog as a new locus. This process is then repeated for every sample in the dataset. 

The Cstacks command line format is a little annoying, so here is a script to make it automatically. You need the Ustacks outputs, a file containing a list of all the samples in the dataset, and you need to tell it what value to use for the mismatch parameter `-n`, and how many threads to use (`-p`). Here is how to run the Cstacks script maker. . . 

`python ~/myscripts/RADscriptmakers/Cstacks_script_maker.py  /FULL/path/to/Ustacks_outputs/ /FULL/path/to/write_catalog_to/ /FULL/path/to/sample_list <n_value> <p_value>` 

So this will create a script called `Cstacks_script.sh`. You can then run this like so:

`sh Cstacks_script.sh > cstacks.log 2>&1 &` 

(remembering to capture all outputs to the log file).

Note that this step is not as easily parallelised as the Ustacks step. So it will run for quite a long time. It is best to start it and let it run overnight, but it may take 24-48 hrs for large datasets. The genetic diversity within the dataset also affects the running time. At UNIL, it is best to run this step on dee-serv04 if possible, as there are no queue time limits.

### Running [Sstacks](http://catchenlab.life.illinois.edu/stacks/comp/sstacks.php)





