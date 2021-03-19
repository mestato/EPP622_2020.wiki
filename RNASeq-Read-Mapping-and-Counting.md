### Log into ISAAC

2 ppn should be enough:
```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=2,advres=epp622.13776065
```

### STAR

[STAR](https://github.com/alexdobin/STAR) is a great general-purpose RNASeq mapping program. It has a [TON of options](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf). Just like we saw with bwa, we need to create an index of our genome first. Lets do that in the raw_data folder where the genome is stored.

```
cd /lustre/haven/proj/UTK0138/yourusername/apricot_rnaseq/raw_data
ls
```
First, we need to create a folder to store the index files
```
mkdir STAR_idx
```

Then do the indexing
```
/lustre/haven/proj/UTK0138/software/STAR-2.7.6a/bin/Linux_x86_64/STAR \
--runMode genomeGenerate \
--genomeDir STAR_idx \
--genomeFastaFiles Ppersica_298_v2.0.Pp01.fa \
--runThreadN 1 \
--genomeSAindexNbases 11 \
--sjdbGTFfile Ppersica_298_v2.1.gene_exons.Pp01.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 50
```

Learn about all the parameters:

`--runMode genomeGenerate` option directs STAR to index the genome (as opposed to mapping)

`--genomeDir` specifies path to the directory (henceforth called ”genome directory” where the genome indices are stored.

`--genomeFastaFiles` specified one or more FASTA files with the genome reference sequences.

`--runThreadN` option defines the number of threads to be used.

`--genomeSAindexNbases` For small genomes, the parameter must to be scaled down, with a typical value of min(14, log2(GenomeLength)/2 - 1). For example, for 1 megaBase genome, this is equal to 9, for 100 kiloBase genome, this is equal to 7.

Our genome is 47,851,208, and using R, (log2(47851208)/2)-1 = 11.76. So we'll use 11.

`--sjdbGTFfile` specifies the path to the file with annotated transcripts in the standard GTF format. GFF is ok too. STAR will extract splice junctions from this file and use them to greatly improve the accuracy of the mapping. While this is optional, and STAR can be run without annotations, using annotations is highly recommended whenever they are available.

`--sjdbOverhang` specifies the length of the genomic sequence around the annotated junction to be used in constructing the splice junctions database. Ideally, this length should be equal to the ReadLength-1, where ReadLength is the length of the reads. For instance, for Illumina 2x100b paired-end reads, the ideal value is 100-1=99. In the case of reads of varying lengths, the ideal value is max(ReadLength)-1. In most cases, the default value of 100 will work as well as the ideal value.

`--sjdbGTFtagExonParentTranscript Parent`  For GFF3 formatted annotations you need to use this. In general, for --sjdbGTFfile files STAR only processes lines which have --sjdbGTFfeatureExon (=exon by default) in the 3rd field (column). The exons are assigned to the transcripts using parent-child relationship defined by the --sjdbGTFtagExonParentTranscript (=transcript id by default) GTF/GFF attribute.

What files were created?

###
Set up for mapping

```
cd ../analysis
mkdir 2_mapping_STAR
```

Mapping of one file
```
/lustre/haven/proj/UTK0138/software/STAR-2.7.6a/bin/Linux_x86_64/STAR \
--genomeDir ../../raw_data/STAR_idx \
--readFilesIn ../1_trimming/LBtree10-400CH.trimmed.fq \
--runThreadN 2 \
--outFileNamePrefix ./LBtree10-400CH \
--outSAMtype BAM SortedByCoordinate
```

What do the flags mean?

`--genomeDir` specifies path to the genome directory where genome indices are stored.

`--readFilesIn` name(s) (with path) containing the sequences to be mapped (e.g. RNA-seq FASTQ files). 

`--outFileNamePrefix` specifies the output file location and name.

`--outSAMtype BAM SortedByCoordinate` specifies to go ahead and get coordinate-sorted BAM files as output (saving us a few steps in creating these files from the sam files)

Let's see what output files you will get.
```
ls
```

`Log.out`: main log file with a lot of detailed information about the run. This file is most useful for troubleshooting and debugging.

`Log.progress.out`: reports job progress statistics, such as the number of processed reads, % of mapped reads etc. It is updated in 1 minute intervals.

`Log.final.out`: summary mapping statistics after mapping job is complete, very useful for quality control. The statistics are calculated for each read (single- or paired-end) and then summed or averaged over all reads. 

`SJ.out.tab`: each splicing is counted in the numbers of splices, which would correspond to summing the counts in SJ.out.tab.

`Aligned.out.bam`: alignments in coordinate-sorted BAM format.

### Write a for loop in a qsub

In map.sh, first build the for loop

```
for f in  ../1_trimming/*.trimmed.fq
do
        samplename=$(echo basename $f | sed 's/.trimmed.fq//')
        echo $samplename
        echo "/lustre/haven/proj/UTK0138/software/STAR-2.7.6a/bin/Linux_x86_64/STAR \
        --genomeDir ../../raw_data/STAR_idx \
        --readFilesIn $f \
        --runThreadN 2 \
        --outFileNamePrefix $samplename \
        --outSAMtype BAM SortedByCoordinate
done
```
Once you are happy with the output, add the queue directives at the top and remove the echo.

```
#PBS -S /bin/bash
#PBS -A ACF-UTK0138
#PBS -l nodes=1:ppn=2,walltime=01:00:00
#PBS -l advres=epp622.13776065
#PBS -N rna-map
#PBS -m e
#PBS -M youremail@vols.utk.edu

cd $PBS_O_WORKDIR

for f in  ../1_trimming/*.trimmed.fq
do
        samplename=$(basename $f | sed 's/.trimmed.fq//')
        echo $samplename
        /lustre/haven/proj/UTK0138/software/STAR-2.7.6a/bin/Linux_x86_64/STAR \
        --genomeDir ../../raw_data/STAR_idx \
        --readFilesIn $f \
        --runThreadN 2 \
        --outFileNamePrefix $samplename \
        --outSAMtype BAM SortedByCoordinate
done

```

# Task Arrays
Also known as job arrays.

So what are task arrays? From the documentation:

#PBS -t <num-jobs>	Specifies the number of jobs to run in a job array. Job arrays execute the same job with multiple runs. The -t option accepts a single integer (e.g. 10), a range of integers (e.g. 5-10), or multiple integers (e.g. 5,10,20,50). Users can control how many tasks execute concurrently with the %<jobs-to-execute> flag. For example, to execute five jobs at once in a 20 job array, use #PBS -t 20%5 in the job script.

Okay.... so why would I want to know about this? [Lets explore this page](https://arc.leeds.ac.uk/using-the-systems/why-have-a-scheduler/advanced-sge-task-arrays/)

Perhaps a real world example...

You have 60 fastq file and each one takes 6 hours to map. So in 24 hours if they are run back to back, I might get to 6 finished jobs. That's a lot of qsub scripts. How can i get them to run concurrently?

You could write 100 qsub jobs. You can write a python script to write 100 qsub jobs and automatically submit them (this is actually what my lab usually does but now that we have task arrays this is more convenient!).

Instead, a task array will take a single parameter and essentially act like a giant for loop! yea!

Lets see an example. The easiest example is with files with convenient numbers.

```
cd ../
mkdir task_array
cd task_array
```

Copy some sample files
```
cp ../../../../task_array_files/numbered_files/*fastq .
ls
wc -l *
```

We need to trim them. Hmm. Lets make a task array job!

```
#PBS -S /bin/bash
#PBS -A ACF-UTK0138
#PBS -l nodes=1:ppn=1,walltime=00:05:00
#PBS -l advres=epp622.13776065
#PBS -N rna-trim
#PBS -m a
#PBS -M yourusername@utk.edu
#PBS -t 1-60

cd $PBS_O_WORKDIR

/lustre/haven/proj/UTK0138/software/sickle-1.33/sickle se \
    -f Sample$PBS_ARRAYID.fastq \
    -t sanger \
    -o Sample$PBS_ARRAYID.trimmed.fastq
```

Okay great but... my files aren't ever named in order by numbers. So how am I going to deal with that? Handy little sed command (from the [same webpage](https://arc.leeds.ac.uk/using-the-systems/why-have-a-scheduler/advanced-sge-task-arrays/) as above... Thanks Leeds Uni!)

```
mkdir ../task_array2
cd ../task_array2
```

Get a new set of files with more realistic names
```
cp ../../../../task_array_files/named_files/*fastq .
ls -l
wc -l *
```

And lets put those names in a file:
```
ls *fastq > filenames.txt
```

You can check it worked with nano or cat.

Now tweaking the submission script. First, we'll use sed to take the number provided from ${PBS_ARRAYID} and pull out the corresponding line number in filenames.txt. Next, we'll use sed again to create the output filename (using a regex and the input filename)

So what is this sed thing we keep seeing? [Stream editor](https://www.gnu.org/software/sed/manual/sed.html) has a ton of useful features to manipulate strings on the command line or in a bash script! Tons of tutorials exist, [this](https://www.grymoire.com/Unix/Sed.html) looks like a good one.

```
#PBS -S /bin/bash
#PBS -A ACF-UTK0138
#PBS -l nodes=1:ppn=1,walltime=00:05:00
#PBS -l advres=epp622.13776065
#PBS -N rna-trim
#PBS -m a
#PBS -M yourusername@utk.edu
#PBS -t 1-60

cd $PBS_O_WORKDIR

infile=$(sed -n -e "${PBS_ARRAYID} p" filenames.txt)

outfile=$(echo $infile | sed 's/.fastq/.trimmed.fastq/')

/lustre/haven/proj/UTK0138/software/sickle-1.33/sickle se \
    -f $infile \
    -t sanger \
    -o $outfile
```

A more understandable way to get a certain line from a file might be:
```
infile=$(head -n ${PBS_ARRAYID} | tail -n 1)
```

### Finish mapping Apricot reads

Okay, lets take what we've learned and go back to our apricot samples. We'll hide our current results in the folder done so we can see if this works.

```
cd ../2_mapping_STAR
mkdir done
mv LB* done
```

Make our file of input file names:
```
ls ../1_trimming/*.trimmed.fq > filenames.txt

```

And our qsub, which we can call map_task_array.sh:
```
#PBS -S /bin/bash
#PBS -A ACF-UTK0138
#PBS -l nodes=1:ppn=2,walltime=01:00:00
#PBS -l advres=epp622.13776065
#PBS -N rna-map
#PBS -m abe
#PBS -M yourusername@utk.edu
#PBS -t 1-6

cd $PBS_O_WORKDIR

infile=$(sed -n -e "${PBS_ARRAYID} p" filenames.txt)

samplename=$(basename $infile | sed 's/.trimmed.fq//')

/lustre/haven/proj/UTK0138/software/STAR-2.7.6a/bin/Linux_x86_64/STAR \
--genomeDir ../../raw_data/STAR_idx \
--readFilesIn $infile \
--runThreadN 2 \
--outFileNamePrefix $samplename \
--outSAMtype BAM SortedByCoordinate

```


## Next time
* Install R and R Studio
* Install DESeq2
