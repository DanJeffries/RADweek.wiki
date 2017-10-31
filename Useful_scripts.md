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

We use the "process_radtags" script from Stacks to do this, see [here](http://catchenlab.life.illinois.edu/stacks/comp/process_radtags.php). Essentially it checks all reads for the unique barcode and the cut site, and then puts them into a file corresponding to each sample. An example command is below:

`process_radtags -p . -i gzfastq -b barcodes.txt -o demultiplexed/ -cqr -e sbfI > Process_radtags.log 2>&1 &`

where `-i` is the input file type  
`-b` is the barcode file  
`-o` is the output directory  
`cqr` are the flags for removing low quality reads  
`-e` is to specify the enzyme  

and the `> Process_radtags.log 2>&1 &` tells the program to write both STDOUT and STDERR to a log file.

### Running Ustacks

Ustacks clusters reads in

