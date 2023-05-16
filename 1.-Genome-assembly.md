# Assembly - *Canu*

The sequences used were produced from PacBio sequencing, a long-read sequencer. To assemble the genome, the software Canu was thus chosen as it is a *de novo* whole-genome assembler used to assemble long-reads.

To do Canu, the following code was run:
 
~~~
canu \
 -p lferriphilum \
 -d $OUTPUT \
 genomeSize=2.4m \
 useGrid=false \
 maxThreads=4 \
 -pacbio $INPUT/*
~~~

- `-p` as an index for the output files `-d`.
- `genomeSize` is set as an approximate genome size of the input FASTA file.
- `useGrid=false` restricts Canu to run only on the current machine, simplifying the process and making it less computationally heavy.
- `maxThreads` sets the maximum threads allowed to be used by the machine.
- On the last line, `pacbio` is specified to inform Canu that the input files are created by PacBio.

![readlengths-cor](https://github.com/Simonos4/Genomeanalysis/assets/92506109/8c17d635-0537-4745-84e5-73cc6a2d81ba)  
**Figure 1**: *WRITE SOMETHING*


# Assembly evaluation - _QUAST_
To check the quality of the assembly, the python program QUAST was run on the contigs.fasta file created by Canu. QUAST stands for QUality Assessment Tool and evaluates assemblies comparing it to a reference genome. 

~~~
quast.py $INPUT -R $REF -o $OUTPUT
~~~

QUAST only asks for 3 parameters, an input fasta file, a referense file of the genome `-R` and where to put the output file `-o`. 

### QUAST results 

**Table 1**: *QUAST report from QUAST.*
| Genome statistics                   | lferriphilum.contigs |
|------------------------------------|----------------------|
| Genome fraction (%)                 | 97.566               |
| Duplication ratio                   | 1.006                |
| Largest alignment                   | 2282075              |
| Total aligned length                | 2562260              |
| NGA50                              | 2282075              |
| LGA50                              | 1                    |
| Misassemblies                       |                      |
| # misassemblies                     | 1                    |
| Misassembled contigs length         | 2562260              |
| Mismatches                          |                      |
| # mismatches per 100 kbp            | 0.04                 |
| # indels per 100 kbp                | 13.66                |
| # N's per 100 kbp                   | 0                    |
| Statistics without reference        |                      |
| # contigs                           | 2                    |
| Largest contig                      | 2562260              |
| Total length                        | 2615124              |
| Total length (>= 1000 bp)           | 2615124              |
| Total length (>= 10000 bp)          | 2615124              |
| Total length (>= 50000 bp)          | 2615124              |  

From the table

We see that we have 1 massive missassemblie covering almost the whole genome. This does not look good at all, but as can be seen, we cover over 97% of the genome aswell. This can be explained by that out genome is from a prokaryote, in other words the genome is circular. Thus we there is a very small chance that we put our ORFs at the exact correct place in the genome 

![image](https://github.com/Simonos4/Project_genomeanalysis/assets/92506109/45e0699f-0096-4bf2-b889-b79213c724c5)  
**Figure 2**: *Cumulative lenght of the assemeblied genome compared to the reference genome, with contigs on the x-axis and genome size of each contig in Mbp on the y-axis. Red line is assembled genome and the black dotted one is reference.*  

As can be seen by figure 2, the assembeled contigs match the references genome very well which further strengthens that our genome is correctly assembled. From figure 1 it is also clear from the size of contig 1 that this one covers the majority of the genome. This is also seen by table 1 where we see that our largest alignment is 2 282 075 bp long of our total alignment of 2 562 260, totaling ~89% of the alignment. 

![image](https://github.com/Simonos4/Project_genomeanalysis/assets/92506109/48e65c4f-0abd-4aff-b516-e7e386a58d00)  
**Figure 3**: *GC-content comparison between reference genome and assembled genome. Contigs are broken into nonoverlapping 100 bp windows. Plot shows number of windows for each GC percentage. Red line is assembled genome and the black dotted one is reference.*  

Once again, we see that our alignment is really good. GC-content follows the reference almost perfectly. 



# Annotation - _Prokka_

Prokka annotates assembeled prokaryotic genomes. It automates the genome annotation process with the use of multiple annotation tools and databases. Prokka is used to do gene prediction or any functional prediction.  

Below is the code for prokka. 
~~~
prokka --outdir $OUTPUT --addgenes --genus Leptospirillum --species ferriphilum --gram neg --usegenus \
       --prefix Leptospirillum $INPUT
~~~
- Firstly we need to assign our output to an output directory `--outdir`
- `--addgenes` adds genefunction for each coding sequence, which allows for for example protein prediction later on.
- We also add some organism detils.`--genus` is the genus name of the genome, same goes for `--specis` but with the species name for the genome. We also tell prokka that we are working on a gram negative bacterium `--gram neg`.
- `--usegenus` makes sure that prokka uses a genus-specific database, which then of course requires you to add `--genus`
- Finally we set a `--prefix`, simmilar to `-p` in canu, and tell prokka which files to use as out final word in the command.

Prokka outputs multiple files such as: 
- .gff containing sequences and annotations
- .faa containing protein FASTA files of the translated coding sequences. 
- .tsv contaning all features tab separeted 
and many more. 

The outputs from prokka will later on be used in DESeq2 for in the [differential expression](https://github.com/Simonos4/Project_genomeanalysis/wiki/Differential-expression-analysis) section. 

# Synteny comparison - _blastn_