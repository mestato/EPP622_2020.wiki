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

Get back to a log in node (if you have an interactive session, all you have to do is type `exit`)

Lets start a ACF job file called `map.qsh`. Lets start with what we want to do, which is map the two remaining files. Since this is going to run everything in the file, lets throw in the samstats and sort commands too:
```
bwa mem \
Ecoli_REL606.fasta \
SRR2584866_1.trimmed.paired.fastq \
SRR2584866_2.trimmed.paired.fastq \
> SRR2584866.sam

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools stats \
SRR2584866.sam \
> SRR2584866.samstats.txt

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools sort \
-o SRR2584866.bam \
-m 1024M \
SRR2584866.sam

bwa mem \
Ecoli_REL606.fasta \
SRR2589044_1.trimmed.paired.fastq \
SRR2589044_2.trimmed.paired.fastq \
> SRR2589044.sam

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools stats \
SRR2589044.sam \
> SRR2589044.samstats.txt

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools sort \
-o SRR2589044.bam \
-m 1024M \
SRR2589044.sam

```

We don't have to reindex the genome again, since its already got the index files. Next we need to make sure we 
- put in all the directives we need
- cd into the working directory
- load the software

```
#PBS -S /bin/bash
#PBS -A ACF-UTK0138
#PBS -l nodes=1:ppn=2,walltime=01:00:00
#PBS -l advres=epp622.13776065
#PBS -N map
#PBS -m abe
#PBS -M yourusername@utk.edu

cd $PBS_O_WORKDIR

module load bwa

bwa mem \
Ecoli_REL606.fasta \
SRR2584866_1.trimmed.paired.fastq \
SRR2584866_2.trimmed.paired.fastq \
> SRR2584866.sam

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools stats \
SRR2584866.sam \
> SRR2584866.samstats.txt

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools sort \
-o SRR2584866.bam \
-m 2048M \
SRR2584866.sam

bwa mem \
Ecoli_REL606.fasta \
SRR2589044_1.trimmed.paired.fastq \
SRR2589044_2.trimmed.paired.fastq \
> SRR2589044.sam

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools stats \
SRR2589044.sam \
> SRR2589044.samstats.txt

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools sort \
-o SRR2589044.bam \
-m 2048M \
SRR2589044.sam
```

To check up on the job, use `qstat`. 

When you get an email about the job, check the exit status. That will also let you know if it completed normally or not. 


![](https://github.com/mestato/EPP622_2020/blob/master/ACF_exit_codes.png)


