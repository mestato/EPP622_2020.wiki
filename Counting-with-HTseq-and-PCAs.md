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

Use secure copy to transfer the counts file and a sampleTable file. The sample table file is at:
```
/lustre/haven/proj/UTK0138/apricot_data/sampleTable.txt
```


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


Set the working directory - this tells DESeq2 where to find input files and were to write output files. *You'll need to figure out your own directory on your laptop*
```
setwd("/Users/margaretstaton/Desktop/apricot")
```

Lets import our counts files:
```
sampleTable <- read.table("sampleTable.txt", header=TRUE, colClasses=c("character", "character", "factor","factor"))
```

And make sure DESeq2 likes our formatting:
```
dds <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable, directory = '.', design = ~ time)
```

Prefiltering very lowly expressed reads, which will make everything else run faster
```
keep <- rowSums(counts(dds)) >= 10
dds <- dds[keep,]
```

Do the differential expression analysis (we'll learn more about this in the next lab, right now we just want the software to accept all the data so we can explore the data a bit).
```
dds <- DESeq(dds)
res <- results(dds)
res
```

Check dispersion plot
```
plotDispEsts(dds)
```


Now we actually need to transform the data again. From the vignette:
"In order to test for differential expression, we operate on raw counts and use discrete distributions as described in the previous section on differential expression. However for other downstream analyses – e.g. for visualization or clustering – it might be useful to work with transformed versions of the count data."

Lets go with rlog.

```
rld <- rlog(dds, blind=FALSE)
```

Sample to sample distances
```
sampleDists <- dist(t(assay(rld)))
sampleDistMatrix <- as.matrix(sampleDists)
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)
```
PCA
```
plotPCA(rld, intgroup=c("tree", "time"))
```

Fix up the colors and shapes to be more easily understood by using ggplot2:
```
library("ggplot2")
pcaData <- plotPCA(rld, intgroup=c("tree", "time"), returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))
ggplot(pcaData, aes(PC1, PC2, color=time, shape=tree)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
  coord_fixed()
```




9. Calculate the sample to sample distances and display with pheatmap.

10. Build a PCA plot with samples colored by genotype and another with samples colored by timepoint.