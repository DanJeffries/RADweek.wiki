Here are a few useful scripts to use in the process of running RADdata through our pipeline.

### Getting the data

First, you want to download fastq.gz from the GTF archive . . . we do this with wget. First, copy all of the URLs from the GTF website into a text file on the cluster (or wherever you are working). We then loop over the text file (`URLs.txt`) with a little bash one-liner and use `wget` to pull down each file. 

`for i in $(cat URLs.txt); do wget $i; done`