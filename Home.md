# Genome analysis of _Leptospirillum ferriphilum_
## Abstract
This project looks at the iron oxiding bacteria _Leptospirillum ferriphilum_. The project aims to do a _de novo_ assembly of the genome and to charcterize features of the genome using differental expression and comparative genomics. The data used in the project is from the article "_Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilumT_" whom sequenced this bacterium using PacBio sequencing. 

## Outline of project
The project in split in to two major blocks; **Assembly** and **Differential expression**, and will contiue for roughly 10 weeks.  
**Assembly** will be based on sequencing material from the article "_Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilumT_" with the aim to _de novo_ assembly the genome using the following methods, softwares and techniques:  
* Genome assembly _Canu_
* Genome annotation _Prokka_
* Assembly evaluation _QUAST_
* Synteny comparison _blastn_  
 
![readlengths-cor](https://github.com/Simonos4/Genomeanalysis/assets/92506109/8c17d635-0537-4745-84e5-73cc6a2d81ba)
  
**Differential expression** will be based on the transcriptome data from Leptospirillum ferriphilum from cultures grown in chemostat and batch leaching culture conditions. Using the following methods, softwares and techniques:  
* Quality control of RNA-reads _FastQC_
* Trimming of RNA _Trimmomatic_
* Mapping _BWA_
* Reads counting _HTSeq_
* Main differential expression analysis _DESeq2_

  
On this wiki you will find detailed explanations and descriptions of all of the above and a project plan of the project workflow.