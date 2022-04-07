# This project will be performed over the period of 6 weeks according to the analysis workflow below
![metadata](https://user-images.githubusercontent.com/102239428/162270161-2ff5e4c7-649b-4b98-a209-0f94e167c6cb.jpg)


## Metadata table
![metadata](https://user-images.githubusercontent.com/102239428/162270161-2ff5e4c7-649b-4b98-a209-0f94e167c6cb.jpg)
Table contains information about the sample origin
## Trimming
- Trimming RNA with Trimmomatic (~15 minutes, 2 cores);
   Input: .fastq
   Output: .fastq
-Trimming QC fastqc (20 minutes, 1 core).
    Input: .fastq
    Output: .html


## Assemble contigs
- Megahit (6 hours, 2 cores).
    Input: .fastq
    Output: .fastq
- QC of assembly Quast (45 minutes, 2 cores).
    Input: .fastq
    Output:

## Binning

- Metabat (30 minutes, 2 cores).
    Input: .fasta
    Output: .fasta

- QC binns CheckM (2 hours, 2 cores).
    Input: .fasta
    Output:


## Phylogenetic placement
- PhyloPhlan (6 hours, 2 cores)

## RNA annotation
- Prokka (1 hour, 2 cores)
- EggNOGmapper (1 hour, 1 core).
    Input: .fasta
    Output: .gff

## Map RNA to contigs in the binns
- Mapping RNA to bins with BWA (6 hours, 2 cores) and samtools
    Input: .fasta/fastq
    Output: .sam
## Differential Gene Expression between binns
- DESeq2 locally in R 
    Output: DGE list between binns