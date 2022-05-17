# RNA trimming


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

## Differential Gene Expression between binns (week 6)
- DESeq2 locally in R 
    Output: DGE list between binns
