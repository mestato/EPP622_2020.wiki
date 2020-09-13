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
cp ../../../../e_coli_data/Ecoli_REL606.fasta .
```

How many sequences are in our genome? What is the unique name of the sequence(s)?

And index
```
bwa index Ecoli_REL606.fasta
```

Now lets add to commands.sh.


Now we need the reads. Lets do symbolic links *to the trimmed reads*:
```
ln -s ../2_trimmomatic/*.trimmed.paired.fastq .
ls
ls -l
```

Do the mapping for the first pair of reads. 
```
bwa mem \
Ecoli_REL606.fasta \
SRR2584863_1.trimmed.paired.fastq \
SRR2584863_2.trimmed.paired.fastq \
> SRR2584863.sam
```
This will take ~4 minutes. Don't forget to put in commands.sh.

There are many flags we could use with bwa mem, [check them out](http://bio-bwa.sourceforge.net/bwa.shtml).

Use head and tail to examine the sam file and see if it looks like we expect.

Now that we have a sam file, we'll want to start using the software package samtools, which has tons of great functions. ACF has an older version installed, so I installed the latest version in our class folder, so we'll need to use full paths.

[Samtools Documentation](http://www.htslib.org/doc/samtools.html)


Get some mapping statistics
```
/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools \
stats \
SRR2584863.sam \
> SRR2584863.samstats.txt
```

Now we need to sort and convert to BAM. This saves space and sorted files are usually what other software programs need. this is a particularly memory intensive command, so we will limit the memory with the -m flag.
```
/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools sort \
-o SRR2584863.bam \
-m 1024M \
SRR2584863.sam
```

You can also get stats from a bam file (in case your read mapper outputs bam directly):
```
/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools flagstat SRR2584863.bam
```



### Create an ACF job file



