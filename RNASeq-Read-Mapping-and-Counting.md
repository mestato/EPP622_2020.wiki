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

--runMode genomeGenerate option directs STAR to index the genome (as opposed to mapping)

--genomeDir specifies path to the directory (henceforth called ”genome directory” where the genome indices are stored.

--genomeFastaFiles specified one or more FASTA files with the genome reference sequences.

--runThreadN option defines the number of threads to be used.

--genomeSAindexNbases For small genomes, the parameter must to be scaled down, with a typical value of min(14, log2(GenomeLength)/2 - 1). For example, for 1 megaBase genome, this is equal to 9, for 100 kiloBase genome, this is equal to 7.

Our genome is 47,851,208, and using R, (log2(47851208)/2)-1 = 11.76. So we'll use 11.

--sjdbGTFfile specifies the path to the file with annotated transcripts in the standard GTF format. GFF is ok too. STAR will extract splice junctions from this file and use them to greatly improve the accuracy of the mapping. While this is optional, and STAR can be run without annotations, using annotations is highly recommended whenever they are available.

--sjdbOverhang specifies the length of the genomic sequence around the annotated junction to be used in constructing the splice junctions database. Ideally, this length should be equal to the ReadLength-1, where ReadLength is the length of the reads. For instance, for Illumina 2x100b paired-end reads, the ideal value is 100-1=99. In the case of reads of varying lengths, the ideal value is max(ReadLength)-1. In most cases, the default value of 100 will work as well as the ideal value.

--sjdbGTFtagExonParentTranscript Parent  For GFF3 formatted annotations you need to use this. In general, for --sjdbGTFfile files STAR only processes lines which have --sjdbGTFfeatureExon (=exon by default) in the 3rd field (column). The exons are assigned to the transcripts using parent-child relationship defined by the --sjdbGTFtagExonParentTranscript (=transcript id by default) GTF/GFF attribute.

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

--genomeDir specifies path to the genome directory where genome indices are stored.

--readFilesIn name(s) (with path) containing the sequences to be mapped (e.g. RNA-seq FASTQ files). 

--outFileNamePrefix specifies the output file location and name.

--outSAMtype BAM SortedByCoordinate specifies to go ahead and get coordinate-sorted BAM files as output (saving us a few steps in creating these files from the sam files)

Let's see what output files you will get.
## Next time
* Install R and R Studio
* Install DESeq2
