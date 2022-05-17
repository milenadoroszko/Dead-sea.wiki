# RNA trimming
## Binning (week 2 & 3)
Since we're dealing with metagenome analysis the contigs belong to different organisms. Binning is used to sort different contigs into bins which should represent different organisms (bin = organism). For this we will use Metabat software that automatically bins contigs on the basis of empirical probabilistic distances of genome abundance and as well as tetranucleotide frequency. Tetranucleotide frequency is a parameter based on the fact that different organisms have different frequencies of G A T C in their genome. 

To think about:
- Metabat uses information about the contig coverage and tetranucleotide frequency
to classify contigs into bins. What are they? Why are they suitable features to use?
- Check how many contigs you have in your metagenome assembly. And look at
how many contigs are in your bins.
- Do the numbers add up? Is this expected? What does it mean?

- QC binns CheckM (2 hours, 2 cores).
    Input: .fasta
    Output: report files
To think about:
- How does CheckM estimate completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
- What is the difference between the estimates of “contamination” and
“heterogeneity”?
- How precise are the taxonomic ID’s you initially got?
- Is it useful to have a rough ID of your assembled genome? Why?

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
