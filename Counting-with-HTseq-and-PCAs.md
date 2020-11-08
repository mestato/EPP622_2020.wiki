## HTSeq

Get into the acf, launch a qsub with 2 cores and go to your apricot analysis directory.
```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=1,advres=epp622.13776065
cd /lustre/haven/proj/UTK0138/yourusername/apricot_rnaseq/analysis
ls
mkdir 3_htseq
```

Basic format to run htseq: `htseq-count [options] alignment_file gff_file`

Options:

* --format: type of alignment_file data
* --order: sorting order of alignment_file
* --stranded: whether the data is from a strand-specific assay
* --type: feature type (3rd column in gff_file) to be used
* --idattr: GFF attribute to be used as feature ID

Lets extract counts from one sorted bam file.
```
module load htseq
module load pysam
```
And run the htseq-count script on one of your bam files:
```
htseq-count \
--format=bam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=ID \
../2_mapping_STAR/LBtree10-400CHAligned.sortedByCoord.out.bam \
../../raw_data/Ppersica_298_v2.1.gene_exons.Pp01.gff3  \
> LBtree10-400CH.counts.txt
```

Lets look at the output:
```
head LBtree10-400CH.counts.txt
tail LBtree10-400CH.counts.txt
```
The reads that aren't mapped to features are in special categories listed at the end of the file. How many reads are not mapped to a feature?

What reasons can you think of that reads map outside a gene feature?

### For Loop
Create an htseq.sh file:

```
for f in ../2_mapping_STAR/*bam
do
    samplename=$(basename $f | sed 's/Aligned.sortedByCoord.out.bam//g')
    echo $base
    htseq-count \
    --format=bam \
    --order=pos \
    --stranded=no \
    --type=gene \
    --idattr=ID \
    $f \
    ../../raw_data/Ppersica_298_v2.1.gene_exons.Pp01.gff3 \
    >$samplename.counts.txt
done
```

Run it and make sure you get 6 count files (This will take a while).

### Lets write a python script to remove the last 5 lines and report # of reads with alignments to a gene

First, a script to get a filename from the command line.
```
import sys

filename = sys.argv[1]
print(filename)
```

Add a loop over the lines:
```
import sys

filename = sys.argv[1]

inputFH = open(filename, "r")
for line in inputFH:
        print(line)
```
I'm noticing that extra newline, lets strip that off and also get the number at the end using a regular expression.
```
import sys
import re

filename = sys.argv[1]

inputFH = open(filename, "r")
for line in inputFH:
        line = line.rstrip()
        print(line)
        m = re.search(r"\d+$", line)
        if m:
                count = m.group()
                print(count)
```
Okay now we need to print the total number of reads aligned to genes. Lets set up a variable to hold this number. 
```
import sys
import re

filename = sys.argv[1]
totalAligned = 0

inputFH = open(filename, "r")
for line in inputFH:
        line = line.rstrip()
        #print(line)
        m = re.search(r"\d+$", line)
        if m:
                count = m.group()
                #print(count)   
                totalAligned += int(count)
print("total aligned: " + str(totalAligned))
```
We've still need to deal with those last five lines. Lets start by using if statements to find those last 5 lines and make sure they aren't added to the total. Conveniently, they all start with "__".

```
import sys
import re

filename = sys.argv[1]
totalAligned = 0

inputFH = open(filename, "r")
for line in inputFH:
        line = line.rstrip()
        #print(line)
        if re.search(r"^__", line):
                # We've found a line of stats, not of gene counts
                # Print to terminal
                print(line)
        else:
                # we've found a line of gene counts
                # parse out count and add to total
                m = re.search(r"\d+$", line)
                if m:
                        count = m.group()
                        #print(count)   
                        totalAligned += int(count)
print("total aligned: " + str(totalAligned))

```
Now we just need to output the count lines to a new file:
```
import sys
import re

filename = sys.argv[1]
out_filename = re.sub(r".txt",r".clean.txt",filename)

totalAligned = 0

inputFH = open(filename, "r")
outputFH = open(out_filename, "w")

for line in inputFH:
	line = line.rstrip()
	#print(line)
	if re.search(r"^__", line):
		# We've found a line of stats, not of gene counts
		# Print to terminal
		print(line)
	else:
		# we've found a line of gene counts
		# write this output line
		outputFH.write(line + "\n")
		# AND parse out count and add to total
		m = re.search(r"\d+$", line)
		if m: 
			count = m.group()
			#print(count)	
			totalAligned += int(count)
print("total aligned: " + str(totalAligned))
```

Okay now we are happy with it and can run all our files

```
for f in *count.txt
do
python htseq_cleanup.py $f
done
```

## Transfer the clean count files to your laptop

Use secure copy to transfer the files. 


We're going to process some data with DESeq2 in R. Open R Studio, and do installs of anything you don't have:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("DESeq2")
library( "DESeq2" )
```

```
install.packages("pheatmap")
install.packages("RColorBrewer")
library("pheatmap")
library("RColorBrewer")
```


Resources:

* [DESeq2 Vignette](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)
* [DESeq2 Manual](https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf)

1. Download [the count file](https://github.com/statonlab/rnaseq_workshop/raw/master/EPP531_Stats_Lab/gene_count2.0.txt) and [the experimental design file](https://raw.githubusercontent.com/statonlab/rnaseq_workshop/master/EPP531_Stats_Lab/Peach_data_design.csv) (referred to as "colData" in vignette)

  Put these in a folder that you know the path to. 

2. In R Studio, set up a new R script. Set the working directory to the folder with the counts file.

3. Install DESeq2 from bioconductor if you don't have the package.
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
# Load DESeq2 package
library( "DESeq2" )
```

4. Install pheatmap and RColorBrewer if you don't have them

5. Read in the count file and file with the experimental details. Be sure to assign the first column as the rownames and the first row as the columnnames.

6. Use the DESeqDataSetFromMatrix function to create a DESeq2 data object. Lets use the experimental design `~Genotype + Timepoint`

7. Do the differential expression analysis (we'll learn more about this tomorrow, right now we just want the software to accept all the data so we can explore the data a bit).

8. Now we actually need to transform the data again. From the vignette:
"In order to test for differential expression, we operate on raw counts and use discrete distributions as described in the previous section on differential expression. However for other downstream analyses – e.g. for visualization or clustering – it might be useful to work with transformed versions of the count data."

The authors present two methods for this, we'll use the faster since our data is so big, vst. 

9. Calculate the sample to sample distances and display with pheatmap.

10. Build a PCA plot with samples colored by genotype and another with samples colored by timepoint.