# Assembly - *Canu*

The sequences used were produced from PacBio sequencing, a long-read sequencer. To assemble the genome, the software Canu was thus chosen as it is a *de novo* whole-genome assembler used to assemble long-reads.

To run Canu, the following code was used:

 
~~~
canu \
 -p lferriphilum \
 -d $OUTPUT \
 genomeSize=2.4m \
 useGrid=false \
 maxThreads=4 \
 -pacbio $INPUT/*
~~~

With the basic parameters:
- `-p` as an index for the output files `-d`.
- `genomeSize` is set as an approximate genome size of the input FASTA file.
- `useGrid=false` restricts Canu to run only on the current machine, simplifying the process and making it less computationally heavy.
- `maxThreads` sets the maximum threads allowed to be used by the machine.
- On the last line, `pacbio` is specified to inform Canu that the input files are created by PacBio.

![readlengths-cor](https://github.com/Simonos4/Genomeanalysis/assets/92506109/8c17d635-0537-4745-84e5-73cc6a2d81ba)
# Assembly evaluation - _QUAST_



# Annotation - _Prokka_



# Synteny comparison - _blastn_