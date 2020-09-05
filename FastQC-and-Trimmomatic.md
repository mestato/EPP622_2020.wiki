I used to use a yeast dataset for this class, but then [the genomics lesson of data carpentry (DC) was written](https://datacarpentry.org/lessons/#genomics-workshop) and uses this cool E. coli dataset, so we're going to try that this semester. 

### Overview

Blount et al. 2008 [Historical contingency and the evolution of a key innovation in an experimental population of Escherichia coli](https://www.pnas.org/content/105/23/7899)

The experiment was designed to assess adaptation in E. coli. A population was propagated for more than 40,000 generations in a glucose-limited minimal medium (in most conditions glucose is the best carbon source for E. coli, providing faster growth than other sugars). This medium was supplemented with citrate, which E. coli cannot metabolize in the aerobic conditions of the experiment. Sequencing of the populations at regular time points revealed that spontaneous citrate-using variant (Cit+) appeared between 31,000 and 31,500 generations, causing an increase in population size and diversity. In addition, this experiment showed hypermutability in certain regions. Hypermutability is important and can help accelerate adaptation to novel environments, but also can be selected against in well-adapted populations.

We will be working with three sample events from the Ara-3 strain of this experiment, one from 5,000 generations, one from 15,000 generations, and one from 50,000 generations. The population changed substantially during the course of the experiment, and we will be exploring how (the evolution of a Cit+ mutant and hypermutability) with our variant calling workflow.
 
[More information about the data.](https://datacarpentry.org/wrangling-genomics/01-background/index.html)

### Directory Set Up

Log in to the ACF, get an interactive terminal and go to your personal project folder in the class directory. 
Start a project directory (inside your home directory)
```
mkdir e_coli
cd e_coli
```

Start a raw data directory
```
mkdir raw_data
cd raw_data
```


### Link to the data

I have already downloaded the data, so you will not have to. But suppose you need to download public data yourself in the future? You can download using URLs from ENA - this is how it is demonstrated in the DC lesson. You can also use [the SRA toolkit](https://www.ncbi.nlm.nih.gov/books/NBK158900/), which is a command-line utility for getting SRA data from NCBI. 

We need 6 files representing 3 samples (2 files per sample because they are paired-end reads). The three SRAs are: SRR2589044, SRR2584863, and SRR2584863. I have put them in /lustre/haven/proj/UTK0138/e_coli_data. Lets check them out.

```
ls -lh ../../../e_coli_data
head ../../../e_coli_data/SRR2584863_1.fastq.gz
head ../../../e_coli_data/SRR2584863_1.fastq
head ../../../e_coli_data/SRR2584863_2.fastq
```

* How much space does gzipping a file save?
* What does a gz file look like when you look at the head? Why?
* How are the uncompressed fastq files structured? How are the pairs arranged? How do you know they are pairs?

You are going to create a [symbolic link](https://linuxize.com/post/how-to-create-symbolic-links-in-linux-using-the-ln-command/) (also called a soft link) to the. gz files.

**What is a symbolic link?** A special type of file that points to another file or directory. Kind of like a bookmark. 

**Why are we using it?** Because we don't need to store these files 40 times for every student. This saves room! We'll also see how it allows you to keep your directories need and organized without copying files all over the place.

You should be in your raw_data folder. Check.

```
pwd
ln -fs ../../../e_coli_data/*gz .
ls 
ls -l
```

Now you can see the files and interact with them as though they are in your current directory (even though they aren't!). 










