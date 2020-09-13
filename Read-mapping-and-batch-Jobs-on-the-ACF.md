Initial steps:
- log onto the ACF
- get an interactive terminal (this lab works fine with only 2Gb of RAM)
- cd to your home directory in the class folder

Create the `3_bwa` directory under analysis and change into it.

This is available on the ACF (although a few versions back from the most recent).

```
module load bwa
```

Next, we need to build the index for the reference genome. I've put the reference genome in the same folder as the reads. Its pretty small, so let's copy it over.

```
cp ../../../../e_coli_data/GCA_000017985.1_ASM1798v1_genomic.fna .
```

And index
```
bwa index GCA_000017985.1_ASM1798v1_genomic.fna 
```

Now we need the reads. Lets do symbolic links again:
```
ln -fs ../../../../e_coli_data/*gz .
ls
ls -l
```

Do the mapping for the first pair of reads. 
```
bwa mem \
GCA_000017985.1_ASM1798v1_genomic.fna \
SRR2584863_1.fastq.gz \
SRR2584863_2.fastq.gz \
> SRR2584863.sam
```

Don't forget to put in commands.sh.

There are many flags we could use with bwa mem, [check them out](http://bio-bwa.sourceforge.net/bwa.shtml).

Use head and tail to examine the sam file and see if it looks like we expect.

Now that we have a sam file, we'll want to start using the software package samtools, which has tons of great functions. I installed the latest version in our class folder, so we'll need to use full paths.

Samtools Documentation

Get some mapping statistics

/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
stats \
DRR021342_BWA_alignments.sam \
> DRR021342_BWA_alignments.stats
Clean up read pairing information and flags as recommended by the workflow. (This also goes ahead and converts to bam).

/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
fixmate \
-O bam \
DRR021342_BWA_alignments.sam \
DRR021342_BWA_alignments_fixmate.bam
Next, sort them from name order into coordinate order.

/lustre/haven/courses/EPP622-2018Fa/software/samtools-1.9/bin/samtools \
sort \
-O bam \
-o DRR021342_BWA_alignments_fixmate_lanesorted.bam \
DRR021342_BWA_alignments_fixmate.bam