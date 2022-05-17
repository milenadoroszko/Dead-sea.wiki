# This project will be performed over the period of 6 weeks according to the analysis workflow below


## Metadata table
![metadata](https://user-images.githubusercontent.com/102239428/162270161-2ff5e4c7-649b-4b98-a209-0f94e167c6cb.jpg)
Table contains information about the sample origin
## Reads processing (week 1)

### Trimming RNA with Trimmomatic (~15 minutes, 2 cores);
   Input: .fastq
   Output: .fastq
### Quality control after reads processing

### Trimming QC fastqc (20 minutes, 1 core).
    Input: .fastq
    Output: .html

## Assemble contigs (week 2)

- Megahit (6 hours, 2 cores).
    Input: .fastq
    Output: .fastq

### After the assembly is completed we need to check it's quality. Important parameters to look at are 
- QC of assembly Quast (45 minutes, 2 cores).
    Input: .fastq
    Output:

## Binning (week 2 & 3)

- Metabat (30 minutes, 2 cores).
    Input: .fasta
    Output: .fasta

- QC binns CheckM (2 hours, 2 cores).
    Input: .fasta
    Output: report files


## Phylogenetic placement (week 3)
- PhyloPhlan (6 hours, 2 cores)

## RNA annotation (week 4)
- Prokka (1 hour, 2 cores)
- EggNOGmapper (1 hour, 1 core).
    Input: .fasta
    Output: .gff

## Map RNA to contigs in the binns (week 5)
- Mapping RNA to bins with BWA (6 hours, 2 cores) and samtools
    Input: .fasta/fastq
    Output: .sam

## Gene expression analysis (week 6)
- locally in R 
    Output: read coverage statistics