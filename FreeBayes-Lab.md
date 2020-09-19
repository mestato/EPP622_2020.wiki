Log into the acf, get a qsub job, and go to your bwa folder.

```
cd /lustre/haven/proj/UTK0138/yourusername/e_coli/analysis/3_bwa
```

## Visualize alignments with samtools


Index the newest bam file. (Indexing the bam file is needed for many types of software to operate on a bam file)
~~~
../../../../software/samtools-1.10/bin/samtools \
index \
SRR2584866.bam
~~~

And launch the visualization:
~~~
/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools  \
tview \
SRR2584866.bam \
Ecoli_REL606.fasta
~~~
Some instructions:
* '?' for help 
* 'g' then '=10,000' to go to a particular region (this latter instruction only works if you have a single reference sequence).
* 'q' to quit

Try to find a real variant in the viewer. For example, type g, then
`=1600`
`=16500`
`=29500`

## Prep for FreeBayes

Create a new FreeBayes directory. Back out of 3_bwa and 
~~~
mkdir 4_freebayes
~~~

We need to add read groups to our sam files. This was possible to do while we were running BWA but I forgot. Also, we can name them something a bit more easy to remember.

~~~
/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools addreplacerg \
-r "ID:SRR2584863" \
-r "SM:15kgen" \
../3_bwa/SRR2584863.bam > 15kgen.bam

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools addreplacerg \
-r "ID:SRR2584866" \
-r "SM:50kgen" \
../3_bwa/SRR2584866.bam > 50kgen.bam

/lustre/haven/proj/UTK0138/software/samtools-1.10/bin/samtools addreplacerg \
-r "ID:SRR2589044" \
-r "SM:5kgen" \
../3_bwa/SRR2589044.bam  > 5kgen.bam
~~~

Now we need to mark duplicate reads.We'll use [sambamba](https://github.com/biod/sambamba). Another option is [Picard tools](https://broadinstitute.github.io/picard/)
~~~
