### Log into the ACF

Remember how to do that?

### Project set up

Go to your class directory
```
cd /lustre/haven/proj/UTK0138/username
mkdir apricot_rnaseq
cd apricot_rnaseq
```

create our project directory structure
```
mkdir raw_data
mkdir analysis
cd raw_data
```

Create symbolic links to the raw data. We'll also need the peach genome (we're actually only going to use chromosome 1)

```
ln -s /lustre/haven/proj/UTK0138/apricot_data/fq* .
ln -s /lustre/haven/proj/UTK0138/apricot_data/adapters.fasta .
ln -s /lustre/haven/proj/UTK0138/apricot_data/Ppersica_298* .
```

Examine the files
* How many sequences in each fasta and fastq file?
* What is a gff3?

## Trimming

We're going to use [sickle](https://github.com/najoshi/sickle) (I know I said cutadapt in the lecture but I didn't want to mess with everyone having to install with conda).

Make a new directory, 1_trimming, in your analysis folder.

Lets try one file.
```
/lustre/haven/proj/UTK0138/software/sickle-1.33/sickle se \
-f ../../raw_data/LBtree10-400CH.fq \
-t sanger \
-o LBtree10-400CH.trimmed.fq
```

(Why are we using "sanger" instead of "Illumina" for -t? Because of the weird fastq encoding issues from 8-10 years ago. Any new Illumina data actually has Sanger encoding now).

It conveniently gives us a report on the number of reads discarded. But what if we want to know the number of bases discarded? Python to the rescue!

Lets set up a quick biopython script to count the sequences
```
from Bio import SeqIO
import re
import sys

file = sys.argv[1]

seq_count = 0

for seq_record in SeqIO.parse(file, "fastq"):
        seq_count += 1

print("The number of sequences is: " + str(seq_count))

```

Run it on our new file
```
module load biopython/1.72
python fastq_stats.py LBtree10-400CH.trimmed.fq
```

We can add a base count and average length
```
from Bio import SeqIO
import re
import sys

file = sys.argv[1]

seq_count = 0
base_count = 0

for seq_record in SeqIO.parse(file, "fastq"):
	seq_count += 1
	base_count += len(str(seq_record.seq))

print("The number of sequences is: " + str(seq_count))
print("The number of bases is: " + str(base_count))
average_len = base_count/seq_count
print("The average bases per sequence is: " + str(average_len))
```

And run on the original and the new file to see how they have changed.
```
python fastq_stats.py LBtree10-400CH.trimmed.fq
python fastq_stats.py ../../raw_data/LBtree10-400CH.fq
```

### Qsub
We have 6 files to run, let's write a qsub script. (Could we run 6 samples one by one? Sure. But the original project published in [Yu et al 2020 had 130 samples](https://www.frontiersin.org/articles/10.3389/fpls.2020.00180/full)! So in real projects you likely want to automate each step to run for all the files.)




