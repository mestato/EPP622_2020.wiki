Welcome to EPP622, Fall 2020!
--------------------------------------

The purpose of this site is to provide a resource for students and instructors participating in the course. Its easier for me to update and build labs than Canvas.

[Syllabus Version 2](https://drive.google.com/file/d/1aOrwNMUzNSvUJ_DqvSOGpaoxUPnbLH0m/view?usp=sharing)

[Additional information about absences due to COVID-19](https://provost.utk.edu/wp-content/uploads/sites/10/2020/08/attendance_considerations_due_to_COVID-19.pdf)

## Quick commands for the ~~ACF~~ ISAAC
The ACF has been rebranded to ISAAC. ISAAC has [a new website](https://oit.tennessee.edu/hpsc). 

Log in
``` 
ssh username@duo.acf.tennessee.edu
```

Get an interactive node with only 2Gb of RAM
```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=1,advres=epp622.13776185
```

Get an interactive node with 4Gb of RAM
```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=2,advres=epp622.13776185
```

or if the reservation isn't working or is full
```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=2
```

For beacon nodes the amount of memory per core is 16G, so use feature=beacon and ppn=1 to get the minimum of 16 GB memory:
```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=1,feature=beacon
```

Go to your folder in the course directory:
```
/lustre/haven/proj/UTK0138/yourusername
```

Load python
```
module load python/3.6.1
```

## Course Materials

###  Wednesday, August 19 - Day 1
* Video: [Syllabus Overview and how this course will work](https://utk.instructuremedia.com/embed/5d001a27-31ba-4e43-9274-9eec79691267)
* Video: [Introduction to the course, what is computational genomics, and why learn Linux?](https://utk.instructuremedia.com/embed/39d8c779-e29c-4dd9-afac-ad1642677d2d)
  * [Slides](https://drive.google.com/file/d/1FeDPoqQZtXwetRgQvJ9qh3IulSxw_TOy/view?usp=sharing)
* Lab: 
  * Introduce Beant Kapoor, our TA
  * Attendance
  * Slack is super awesome
  * Instructions: [[Register for the ACF and get a shell on your laptop]]
    * [Video of lab session](https://utk.instructuremedia.com/embed/a192110d-2816-4ef9-8290-da7f9994d966)
* Readings:
  * [So you want to be a computational biologist?](http://www.nature.com/nbt/journal/v31/n11/full/nbt.2740.html) Loman and Watson, 2013
  * [A brief history of bioinformatics](https://academic.oup.com/bib/article-abstract/20/6/1981/5066445) Gauthier et al 2019

###  Monday, August 24 - Day 2
* Lecture: Video: [Computers and high-performance computing](https://utk.instructuremedia.com/embed/d6c6b5a6-31fb-4db4-befa-d734ce2d20a6)
  * [Slides](https://drive.google.com/file/d/1Xn02sblpInD6eCjyBRqE5Aq-OAPOGQ7Y/view?usp=sharing) 
* Lab: Shell I
  * [[Log onto the ACF and get folders set up]]
  * [Visuals of ACF filesystem and paths](https://drive.google.com/file/d/1ER4lQam4qmDC9BR4jL_O7ccoUkPiJiYH/view?usp=sharing)
  * Lessons 1-3 of [Introducing the Shell from Software Carpentry](http://swcarpentry.github.io/shell-novice/)
    * [Introducing the Shell](http://swcarpentry.github.io/shell-novice/01-intro/index.html)
    * [Navigating Files and Directories](http://swcarpentry.github.io/shell-novice/02-filedir/index.html)
  * [Video of lab session](https://utk.instructuremedia.com/embed/773453d5-258a-4231-94f4-de717bb2cc5e)

###  Wednesday, August 26 - Day 3
* Lecture: Video: [Managing data and projects for reproducibility](https://utk.instructuremedia.com/embed/16b37ac2-f0ad-469b-a761-59670276d20e)
  * [Slides](https://drive.google.com/file/d/18VFfsOAclXvyh2kX33bsybZAX23ovM8d/view?usp=sharing)
* Lab: Shell II 
  * [Reviewing relative and absolute paths](https://drive.google.com/file/d/15mJLR22nTMVjTG-VSXUsyG0cpRTwpt3F/view?usp=sharing)
  * See above for ACF login instructions
  * Continuing Lessons from SWC
    * [Working With Files and Directories](http://swcarpentry.github.io/shell-novice/03-create/index.html)
    * [Pipes and Filters](http://swcarpentry.github.io/shell-novice/04-pipefilter/index.html)
    * [Video of lab session](https://utk.instructuremedia.com/embed/b65fb5f2-e8a9-4580-931f-f3f5084a9b96)
* A1 assigned - Find on Canvas under "Quizzes". **Due in 1 week!**
* Readings:
  * [Ten Simple Rules for Digital Data Storage](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005097) Hart et al. 2016
  * [A Quick Guide to Organizing Computational Biology Projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000424) Noble 2009
* [[list of commands we have learned so far]]


###  Monday, August 31 - Day 4
* Lecture: [FAIR Principles and Databases for Genomic Data](https://utk.instructuremedia.com/embed/4c167cd8-2c61-48b7-8a05-9e8a07060633)
  * [Slides](https://drive.google.com/file/d/1om2DBC8i0qLOIjLPQCqOvf2QOeZBtRvL/view?usp=sharing)
  * [Cute gif of how it feels to have too much data (or a lab with too many tennis balls) mentioned in the lecture](https://i.pinimg.com/originals/dd/c6/e6/ddc6e6d3025cd006c7e93f121f89a9bd.gif)
* Lab: Shell III
  * Finish Up - SWC [Pipes and Filters](http://swcarpentry.github.io/shell-novice/04-pipefilter/index.html)
  * SWC - [Loops](http://swcarpentry.github.io/shell-novice/05-loop/index.html)
  * [Video of lab session](https://utk.instructuremedia.com/embed/ce33334e-10af-4ed9-a25e-8c6abde98e72)
* Survey 1 - https://forms.gle/4ZnegTQXNL6KkccR7
* Reading:
  * [The FAIR Guiding Principles for scientific data management and stewardship](https://www.nature.com/articles/sdata201618%22) Wilkinson et al 2016

###  Wednesday, September 2 - Day 5
* Lecture: [Introduction to Sequence Alignment](https://utk.instructuremedia.com/embed/d71425ff-654f-47bd-b7d5-8cd1cda9e89e)
  * [Slides](https://drive.google.com/file/d/1G5273UATtk9Jx0JxPco2at67DKYxAyLP/view?usp=sharing)
  * [Video of Rob Edwards explaining a lot more about the algorithm behind BLAST](https://www.youtube.com/watch?v=g0nSH17psDc)
* Lab: 
  * [[Permissions and setting up your project directory on ACF]]
  * [[BLAST]]
  * [Fasta file format](https://github.com/mestato/EPP622_2020/blob/master/EPP622_Day5_FastaFormat.pdf)
  * [Video of Lab Session](https://utk.instructuremedia.com/embed/b9f68b45-e167-4aff-b264-eaf541f2fef7)
* Don't forget [the survey](https://forms.gle/4ZnegTQXNL6KkccR7)
* A2 assigned
* A1 due

###  Monday, September 7 - Day 6
* Lecture: High throughput sequencing
  * [Video of lecture](https://utk.instructuremedia.com/embed/f1f4e8b8-c8d9-4ec7-af7f-29d694f2f7ea)
  * [Slides](https://drive.google.com/file/d/1v6sqgqWZfRTXtmPTKPR0KRpFFOBzpBXi/view?usp=sharing)
  * My dogs have something to say about that video:
    * [Filbert](https://drive.google.com/file/d/10ffowJG98RqLK1pF2QtibZ70DGacWs-j/view?usp=sharing)
    * [Riley](https://drive.google.com/file/d/1z579BO4zaczQbGg8vTcmTi38hpaUVWG5/view?usp=sharing)
  * Learn about sequencing chemistries from the companies:
    * [Illumina video](https://www.youtube.com/watch?v=fCd6B5HRaZ8)
    * [PacBio video](https://www.youtube.com/watch?time_continue=173&v=v8p4ph2MAvI&feature=emb_logo)
    * [Oxford Nanopore video](https://nanoporetech.com/resource-centre/introduction-nanopore-sequencing)
* Survey Results are In! Thanks to all who responded, and here are some of my [[thoughts on Survey 1]]
* Lab: Shell IV
  * Finish up SWC - [Loops](http://swcarpentry.github.io/shell-novice/05-loop/index.html)
  * SWC - [Shell Scripts](http://swcarpentry.github.io/shell-novice/06-script/index.html)
  * [Recording of lab](https://utk.instructuremedia.com/embed/a342b51d-ac44-4129-9e12-9370e231924a)
* Paper to learn more:
  * van Dijk et al. 2018 [The Third Revolution in Sequencing Technology](https://www.sciencedirect.com/science/article/pii/S0168952518300969?casa_token=W_L2pwmcqY0AAAAA:JlWwXNl09qm-86RtHUFJE1LrPOXOYO4hQPS-PgzYWM0DbQR2VSjL-jgHLqmlzeFdhQ_obXqyAg)

###  Wednesday, September 9 - Day 7
* Lecture: DNA sequencing, quality control and trimming
  * [Recording from Meg](https://utk.instructuremedia.com/embed/22249220-00ab-49ef-a32f-f01898b01e8a)
  * [Slides](https://drive.google.com/file/d/18ufM-HkDv_EpYux84at91zLCx9vDF3Dh/view?usp=sharing)
  * [Recording from Ryan Kuster](https://utk.instructuremedia.com/embed/9975299c-e823-4ff1-bda4-e450d18c0b86) - Lots more info on fastq and trimming - I learned a lot from this!
     * [Ryan's son Ezra has something to say about his (vocal) appearance in that video](https://drive.google.com/file/d/1yfShCUjvCKQPXBq_mq4yEcFvOnbmvGaS/view?usp=sharing)
* Lab:
  * [[FastQC]] Lab
    * [Video of Lab](https://utk.instructuremedia.com/embed/0ceaf703-75bb-4fd9-97ad-ed836dd62de2)
  * [FastQC software website](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
  * [SCP Slides](https://drive.google.com/file/d/173Hjnn7_iHtE9wGhJ1Y-dvxMfwWMsyFM/view?usp=sharing)
  * [FastQ Reference](https://support.illumina.com/help/BaseSpace_OLH_009008/Content/Source/Informatics/BS/QualityScoreEncoding_swBS.htm)
  * [FastQ Reference with the missing ones from above](https://drive5.com/usearch/manual/quality_score.html) - see the Q value on the leftmost column
* A3 assigned
* A2 due
* Papers to learn more:
  * Del Fabbro et al 2013 [An Extensive Evaluation of Read Trimming Effects on Illumina NGS Data Analysis](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0085024)
  * [A great blog post and follow up discussion on biostars about whether adapter trimming is necessary](https://www.biostars.org/p/212136/)

### Racism and Injustice in the US - Academia and UT resources

Scholarship requires thoughtfulness about the society in which our science takes place, and how that society shapes, steers, or, in some cases, impedes the best science and best outcomes for individual scientists. In tandem with a national teach-in about racism, I'd like to provide you with resources on the impact of racism and injustice and also how we can all personally contribute to positive change. These are thought-provoking materials specifically related to being in academia and/or at UTK, and in many cases link to peer-reviewed literature on both the existence of racism and its harmful impacts.  

* [UT’s STRIDE program has a list of published papers on race and gender found here](https://stride.utk.edu/suggested-reading-list/) as well as [a slide deck on how UT is trying to recruit and improve diversity and excellence on campus](https://stride.utk.edu/wp-content/uploads/sites/14/2019/09/STRIDE-Workshop-Presentation-2019-2020-V01.pdf)
* [PNAS and prejudice, by National Medal of Science winner, and editor-in-chief of PNAS Dr. May Berenbaum](https://www.pnas.org/content/117/29/16710.full)
* [NIH Director’s Message regarding racism and mental health research](https://www.nimh.nih.gov/about/director/messages/2020/racism-and-mental-health-research-steps-toward-equity.shtml)
* [A customized belonging intervention improves retention of socially disadvantaged students at a broad-access university](https://advances.sciencemag.org/content/6/29/eaba4677?intcmp=trendmd-adv&_ga=2.17864057.1715355409.1594992959-2053539406.1585315125)- Murphy et al. 2020
* [Presumed Incompetent: The Intersections of Race and Class for Women in Academia](https://bookshop.org/books/presumed-incompetent-the-intersections-of-race-and-class-for-women-in-academia/9780874219227) edited by Gabriella Gutiérrez y Muhs, Yolanda Flores Niemann, Carmen G. González, Angela P. Harris
  * A compilation of 40 stories and studies about the intersecting roles of race, gender, and class in the working lives of women faculty of color.
* [Does STEM Stand Out? Examining Racial/Ethnic Gaps in Persistence Across Postsecondary Fields](https://journals.sagepub.com/doi/full/10.3102/0013189X19831006) - Riegle-Crumb, King, & Irizarry (2019)
  * National study showing that “Black and Latina/o youth who begin college as STEM majors are more likely to depart than their White peers.”
* [Is Science for Us? Black Students’ and Parents’ Views of Science and Science Careers](https://onlinelibrary.wiley.com/doi/full/10.1002/sce.21146) - Archer, Dewitt, & Osborne (2015)
  * Draws on survey data to address “why science careers are less ‘thinkable’ for young black students” and considers implications for science education.
* [How Gender and Race Stereotypes Impact the Advancement of Scholars in STEM: Professors’ Biased Evaluations of Physics and Biology Post-Doctoral Candidates](http://faculty.fiu.edu/~aeaton/wp-content/uploads/2019/06/Eaton-Saunders-Jacobson-West-2019.pdf) - Eaton et al. (2019)
  * Study showing that the perceived race and gender of a postdoctoral applicant’s name affects how an otherwise-identical CV is judged.

###  Monday, September 14 - Day 8 
* Lecture: Read mapping
  * [Slides](https://drive.google.com/file/d/1ckJieXaTOlzR73h4M8nUw91E4iXdrb5H/view?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/629b1746-6856-476c-95ec-c3fff3086fbf)
* Lab: DNA II - Read trimming 
  * [[Trimmomatic]] Lab Instructions
  * [Lab Recording](https://utk.instructuremedia.com/embed/795ddf83-b006-4a26-ac1f-5a7867d802d6)
  * [Trimmomatic home page](http://www.usadellab.org/cms/?page=trimmomatic)
* Reading/Additional Resources
  * Canzar and Salzberg 2017 [Short Read Mapping: An Algorithmic Tour](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5425171/pdf/nihms854488.pdf)
  * Ben Langmead (author of bowtie) on YouTube:
    * [Borrows-Wheeler Transform](https://www.youtube.com/watch?v=4n7NPk5lwbI)
    * [FM index](https://www.youtube.com/watch?v=kvVGj5V65io)
  * Some historical context from [Lior Pachter's blog](https://liorpachter.wordpress.com/2015/11/01/what-is-a-read-mapping/)
  * [SAM format specs](https://samtools.github.io/hts-specs/)
  * [Decipher the SAM flag](https://www.samformat.info/sam-format-flag)

### Vols Vote
[Learn how to register, vote by mail, see a sample ballot and more.](https://volsvote.utk.edu/)

###  Wednesday, September 16 - Day 9 
* Lecture: ACF batch job submission
  * [Slides](https://docs.google.com/presentation/d/1XX8ycR5Y7GTZQIlzW9cMoOQjLzoQ6-j30qLArhA6xOA/edit?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/ff4bd775-5355-40c8-afe2-910bc9be7464)
* ACF Guest Speaker
  * [Recording of Nic Csercsevits from the ACF](https://utk.instructuremedia.com/embed/84504f0c-59ef-4491-ad30-2335624f285d) (see time 8:28 to 27:22) - then the lab fails because the ACF is down and the rest is a long help session
* Lab: DNA III - Read mapping
  * [[Read mapping and batch Jobs on the ACF]]
  * [Recording of the lab](https://utk.instructuremedia.com/embed/b52bea1f-215c-44f4-bd17-a549e2bb6831)
  * [BWA home page](http://bio-bwa.sourceforge.net/)
* A3 due
* Reading:
  * [ACF Documentation](https://www.nics.utk.edu/computing-resources/acf)
  * [OIT news and sign up for newsletters](https://oit.utk.edu/news/)

###  Monday, September 21 - Day 10
* Lecture: Variant Calling
  * [Recording](https://utk.instructuremedia.com/embed/942dc514-67cc-4e88-9a44-7aa971780447)
  * [Slides](https://drive.google.com/file/d/1qa_RdtHIuzlkApasdpZ_zfqxB9xBFSTs/view?usp=sharing)
* Lab: DNA IV - Variant Calling
  * [[FreeBayes Lab]]
    * [Recording of lab](https://utk.instructuremedia.com/embed/3de5fa05-d9bb-45cb-aceb-383fb1428e32)
  * [Freebayes homepage](https://github.com/ekg/freebayes)
  * [IGV homepage](https://software.broadinstitute.org/software/igv/)
* Reading
  * Nielson et al 2011 [Genotype and SNP calling from next-generation sequencing data](https://www.nature.com/articles/nrg2986) - A bit older but still great for learning the basic concepts
  * Hwang et al 2015 [Systematic comparison of variant calling pipelines using gold standard personal exome variants](https://www.nature.com/articles/srep17875) - Mentioned in lecture
* Test 1 Assigned


###  Wednesday, September 23 - Day 11
* No Lecture/Lab - Work on Test 1
* [Very short Q&A session](https://utk.instructuremedia.com/embed/09faeb29-e5ec-44a3-801d-680179519bd3)

###  Monday, September 28 - Day 12
* No Lecture/Lab - Work on Test 1
* [Q&A about Test 1](https://utk.instructuremedia.com/embed/37b64e9a-2a9f-4494-9baf-c272f118baef) with many helpful topics 

###  Wednesday, September 30 - Day 13
* Python I
  * [Recording of Intro to Python](https://utk.instructuremedia.com/embed/951cf9c3-8733-4db3-9c04-a7e9ccbaf7e3)
  * [Slides](https://drive.google.com/file/d/1eHWNN-GufZKi94iyPR_PMmxB0kOkI9Eh/view?usp=sharing)
* [Python for Biologists](https://pythonforbiologists.com/)
  * Today we'll cover:
  * [Introduction](https://pythonforbiologists.com/introduction)
  * [Printing and Manipulating Text](https://pythonforbiologists.com/printing-and-manipulating-text)
  * [Recording](https://utk.instructuremedia.com/embed/d731591b-c050-437a-a8ff-d3b470572131)

###  Monday, October 5 - Day 14
* Python II
* Continuing with Python for Biologists
  * Finish up last bit of [Printing and Manipulating Text](https://pythonforbiologists.com/printing-and-manipulating-text)
  * [Working with Files](https://pythonforbiologists.com/working-with-files)
  * [Recording](https://utk.instructuremedia.com/embed/02f3cdc4-51f8-401f-ae6e-fc647f5be6bf)
  * I put the python book as a pdf in the [course files on canvas](https://utk.instructure.com/courses/105041/files?preview=6837789). Please look at the questions at the end of the chapter, they will be essential to answering the quiz questions. For 'Printing and Manipulating Text' the exercises are on pages 36-38 and the solutions are on pages 39-51.

###  Wednesday, October 7 - Day 15
* Python III 
  * [Recording of Explanation of White Space in Python](https://utk.instructuremedia.com/embed/68254354-3147-4bc5-b994-763ae8817675)
  * [Slides](https://drive.google.com/file/d/1YZVYfTFHbPdSYq1rVuUW3RRXhjCSRi19/view?usp=sharing)
* Continuing with Python for Biologists
  * [Lists and Loops](https://pythonforbiologists.com/lists-and-loops)
  * [Recording of lab](https://utk.instructuremedia.com/embed/7926ac79-5177-4f6d-8ae8-951661f15faa)
* Test 1 Due
* A4 assigned

###  Monday, October 12 - Day 16
* Python IV
* Continuing with Python for Biologists
  * [Writing Our Own Functions](https://pythonforbiologists.com/writing-our-own-functions)
  * [Recording of lab](https://utk.instructuremedia.com/embed/53f895cf-e61a-45fa-a991-6e2692a78da1)
* [Survey 2](https://forms.gle/qd9SFz3TpScfopWD9)

###  Wednesday, October 14 - Day 17
* Early voting starts today! If you are registered in TN, check out these [Vols Vote resources](https://volsvote.utk.edu/). 
* [[Responses to Survey 2]]
* Python V
  * Continuing with Python for Biologists
  * [Conditional Tests](https://pythonforbiologists.com/conditional-tests)
  * [Recording](https://utk.instructuremedia.com/embed/dfc8c700-39ec-4c32-bc58-95682b9185dc)
* A5 assigned
* A4 Due

###  Monday, October 19 - Day 18
* Python VI
  * [Regular Expressions](https://pythonforbiologists.com/regular-expressions)
* [Recording](https://drive.google.com/file/d/16Ez4HMJfTVGvBP56Zl3w79F_PI4DVbX7/view?usp=sharing)



###  Wednesday, October 21 - Day 19
* Overview of Github lecture/demo
  * [Slides](https://drive.google.com/file/d/1SL2p3qM3yMUpSpa8RdErArYdmsl7JZKX/view?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/5816fb4a-938e-4dd1-ad57-f3af030ff05a)
  * Learn more github! Lynda is now Linked In Learning, and we have a subscription with UT:
    * [Git Essential Training: The Basics](https://www.linkedin.com/learning-login/share?forceAccount=false&redirect=https%3A%2F%2Fwww.linkedin.com%2Flearning%2Fgit-essential-training-the-basics%3Ftrk%3Dshare_ent_url&account=42574436)
    * [Software carpentry - Git](http://swcarpentry.github.io/git-novice/)
    * [GitHub Guides](https://guides.github.com/)
    * [Bitbucket Tutorials](https://www.atlassian.com/git/tutorials)
* Python VI
  * [[BioPython]]
  * [Dictionaries](https://pythonforbiologists.com/dictionaries)
  * [Recording](https://utk.instructuremedia.com/embed/634a84e0-e747-4726-b66a-d4a27003c28a)
* A5 Due
* Test 2 Assigned

###  Monday, October 26 - Day 20
* No Lecture/Lab - Work on Test 2

###  Wednesday, October 28 - Day 21
* No Lecture/Lab - Work on Test 2
* [Help Session Recording](https://utk.instructuremedia.com/embed/29e70248-f0e8-4504-9387-ce1162239267) - Short but a few nice tips on the first problem
* [Friday help session](https://utk.instructuremedia.com/embed/f05e617e-93a2-4ca2-bab4-a6113b16b15d)

###  Monday, November 2 - Day 22
* Lecture: RNASeq Intro
  * [Slides](https://drive.google.com/file/d/1HiPFnlGOAJcxy5HOq-K5WE0-y221zKWE/view?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/a08aac6d-07cc-412a-8591-e2853033e150)
* Lab: RNASeq I - Read trimming 
  * [[RNASeq Set Up and Read Trimming]] Lab Instructions
  * [Lab Recording](https://utk.instructuremedia.com/embed/aef05ed2-8773-4e04-b855-7d5596a41fa8)
* Reading/Additional Resources
  * Li WV, Li JJ. [Modeling and analysis of RNA-seq data: a review from a statistical perspective](https://link.springer.com/article/10.1007/s40484-018-0144-7). Quantitative Biology. 2018 Sep 1;6(3):195-209.
  * Soneson et al. [Differential analyses for RNA-seq: transcript-level estimates improve gene-level inferences](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4712774/) Version 2. F1000Res. 2015; 4: 1521.
* Test 2 Due


###  Wednesday, November 4 - Day 23
* Lecture: RNASeq Project Design and GFF files
  * [Slides](https://drive.google.com/file/d/1R0lSTX5Qd_Xbxl9SgUcMT99qJl3V3945/view?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/930f7f09-0f3d-4d8b-93de-70b3ad6e5980)
* Lab: RNASeq II - Read mapping 
  * [[RNASeq Read Mapping and Counting]] Lab Instructions
  * [Lab Recording](https://utk.instructuremedia.com/embed/3a281624-b96f-449f-bc4b-97073a934918)
  * [Run nano 2.9.8 on ISAAC](https://github.com/mestato/EPP622_2020/wiki/Run-nano-2.9.8-on-ISAAC)
* A6 assigned
* [Python scripts for Quiz 4 and Quiz 5](https://github.com/mestato/EPP622_2020/wiki/Python-scripts-for-Quiz-4-and-Quiz-5)

###  Monday, November 9 - Day 24
* RNASeq III - Normalization and Data Exploration
  * [Slides](https://drive.google.com/file/d/1RsTQ4A2iZz2R95ybLts8gdtz3eJDhTnn/view?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/4c2fba2c-8a7d-46a3-bfdf-5cda94c03782)
* Lab: RNASeq III - Read counting and data exploration
  * [[Counting with HTseq and PCAs]] Lab Instructions
  * [Lab Recording](https://utk.instructuremedia.com/embed/19d5bc9f-63bb-455b-9027-8f73f5b0605e)
* Papers:
   * Li WV, Li JJ. [Modeling and analysis of RNA-seq data: a review from a statistical perspective.](https://link.springer.com/article/10.1007/s40484-018-0144-7) Quantitative Biology. 2018 Sep 1;6(3):195-209.
   * Maza E, Frasse P, Senin P, Bouzayen M, Zouine M. [Comparison of normalization methods for differential gene expression analysis in RNA-Seq experiments: a matter of relative size of studied transcriptomes.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3918003/) Communicative & integrative biology. 2013 Nov 9;6(6):e25849.
* Other Sites:
  * Harvard Chan Bioinformatics Core [RNASeq DEG Workshop](https://github.com/hbctraining/DGE_workshop)
    * Material on [Normalization](https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html)
  * RNASeq Blog: [RPKM, FPKM and TPM, clearly explained](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/). Including video from StatQuest.

###  Wednesday, November 11 - Day 25
* RNASeq IV
  * [Slides](https://drive.google.com/file/d/1O5SNdCwfP4kdCwSgOxFvvXC7eLoi4ZHq/view?usp=sharing)
  * [Recording](https://utk.instructuremedia.com/embed/f5f42529-1f26-4bce-ba72-2fe17fe31cea)
* Labs
  * [[Rclone]] Instructions
  * [[DeSeq2]] Instructions
  * [Recording of lab](https://utk.instructuremedia.com/embed/b8096141-1336-43ea-bb7a-e27bcd841a63)
* A6 due
* Test 3 coming tomorrow - [[here's the draft to start looking at]]
* Resources:
  * [DESeq2 Paper](https://link.springer.com/article/10.1186/s13059-014-0550-8) Love et al 2014
  * [DESeq2 Vignette](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)
  * [DESeq2 Manual](https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf)


###  Monday, November 16 - Day 26
* No Lecture/Lab - Work on Test 3
* [Course review open!](https://utk.campuslabs.com/eval-home/)
* Test 2 Answers
  * Meg's Answers - [Q1](https://github.com/mestato/EPP622_2020/blob/master/MES_q1_fasta_stats.py), [Q2b](https://github.com/mestato/EPP622_2020/blob/master/MES_q2b_check_file_type.py)
  * Beant's answers - [Q1](https://github.com/mestato/EPP622_2020/blob/master/BK_test_2_q1.py), [Q2a](https://github.com/mestato/EPP622_2020/blob/master/BK_test_2_q2a.py), [Q2b](https://github.com/mestato/EPP622_2020/blob/master/BK_test_2_q2b.py)
* [Help Session Recording](https://utk.instructuremedia.com/embed/50dc08a4-9bac-454d-96ca-b4a6978d240e)

###  Wednesday, November 18 - Day 27
* No Lecture/Lab - Work on Test 3

###  Monday, November 23 - Day 28
* No Lecture/Lab - Work on Test 3

###  Wednesday, November 25 - Day 29
* No Class Day
* Test 3 due
* Final Survey for Course through SAIS

### Test 3 answers

* [[Test 3 - Question 1]]
* [[Test 3 - Question 2]]
* [[Test 3 - Question 3]]