# RNA trimming
The short-read Illumina sequencing reads come with an abundance of sequencing adapters (that were needed for initiation of sequencing). Therefore, the natural first step is to remove them (trim) together with low quality reads. Trimming of the sequences is a time and resource consuming step. In this exercise we deal with DNA and RNA sequencing. DNA sequences are delivered timmed, whereas RNA sequences are the assignment to complete. 
The parameters are always a trade-off between number of sequences and their quality.
### Trimming of the adapters:
- ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 <- adapters specified in this file will be removed from the sequences
### Removing low quality sequences
- LEADING:3 <- Remove leading low quality (below 3)
- TRAILING:10 <- Remove trailing low quality or N bases (below 10)
- SLIDINGWINDOW:5:20 <- sequences will be scanned with a sliding window of 5nt and quality threshold of 20
- MINLEN:36 <- the reads below 36nt will be discarded

Quality control after trimming of RNA sequences shown a good per base quality with good quality score distribution. We tried different parameters but the current one (LEADING:3 TRAILING:10 SLIDINGWINDOW:5:20 MINLEN:36) seemed to be a good consensus between removing bad quality reads and retaining maximum data. On average, sequences were 97-102bp long and adaptors have been removed succesfully.

![Publication1](https://user-images.githubusercontent.com/102239428/168869058-a7505e18-c9a0-41ae-8e9b-06081a3dda4c.jpg)

As a result of trimming, we discarded 40% f reads dor sample SRR4342137 and 46% for sample SRR4342139.
![trimming table](https://user-images.githubusercontent.com/102239428/168869555-01ff4cbe-488f-49b7-affa-36ef370d4426.jpg)

# Assemble contigs 
### Assembly of the contigs should be done using a software that considers the length of reads as well as type of input data. They use different algoritms to estimate which the contig overlap that allows for trustworthy assembly. For complex metagenome analysis of Illumina sequencing, Megahit is a leading software, therefore, we will use it in this analysis. 

Megahit produced no plots however it outputs log file consisting information about the run. In the runs we obtained
- SRR4342129 -> 440793 contigs, total 339514600 bp, min 200 bp, max 107401 bp, avg 770 bp, N50 891 bp
- SRR4342133 -> 393170 contigs, total 316556492 bp, min 200 bp, max 343433 bp, avg 805 bp, N50 946 bp
### Ramaining questions from the SM 
1. What is the difference between a ‘contig’ and a ‘unitig’?
- contig is a stretch of DNA sequence that is assembed from overlapping reads. Unitigs are type of contigs. They are characterized by a high confidence (=correctly assembled contig).
2. What is the difference between a ‘contig’ and a ‘scaffold’?
- Scaffold is a (maximum) set of contigs that are connected together. 
3. What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
- k-mers refer to the nucleotide sequence lenght. The choice of k-mers depends on the purpose. If one wants to reconstruct a genome high k-mers will be favourable, however, they will require more memory usage. 
4. Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- It's making sure that no error in reading sequence have been made 
5. How different do different assemblers perform for the same data?
- Different assemblers use different strategies to assemble the genome thus they may be more or less suitable. E.g. assembler doing de novo assembly woul be a waste of resources for a model organism that has a reference sequence already.
6. Can you see any other letter apart from AGTC in your assembly? If so, what are
those?
- No, there are no other letters.
### After the assembly is completed we need to check it's quality. Important parameters to look at are 

To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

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
