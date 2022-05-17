# RNA trimming
Quality control after trimming of RNA sequences shown a good per base quality (A) with good quality score distribution (B). We tried different parameters but the current one (LEADING:3 TRAILING:10 SLIDINGWINDOW:5:20 MINLEN:36) seemed to be a good consensus between removing bad quality reads and retaining maximum data. On average, sequences were 97-102bp long (C) and adaptors have been removed succesfully (D).


A.

![RNA trimming QC1](https://user-images.githubusercontent.com/102239428/162273442-bd194e49-2417-4c7f-910e-3a866e164a16.jpg)

B.

![RNA trimming QC3](https://user-images.githubusercontent.com/102239428/162274941-e47ea11d-a17d-4ad0-96ec-8ff4a9adedd3.jpg)

C.

![RNA trimming QC4](https://user-images.githubusercontent.com/102239428/162274977-b1d20e80-bc4b-4dd4-b133-94d698324a36.jpg)

D.

![RNA trimming QC5](https://user-images.githubusercontent.com/102239428/162275172-d1a85e63-8ba7-4df6-8e8f-a3e53b82319f.jpg)

#
The short-read Illumina sequencing reads come with an abundance of sequencing adapters (that were needed for initiation of sequencing). Therefore, the natural first step is to remove them (trim) together with low quality reads. Trimming of the sequences is a time and resource consuming step. In this exercise we deal with DNA and RNA sequencing. DNA sequences are delivered timmed, whereas RNA sequences are the assignment to complete. 
The parameters are always a trade-off between number of sequences and their quality.
### Trimming of the adapters:
- ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 <- adapters specified in this file will be removed from the sequences
### Removing low quality sequences
- LEADING:3 <- Remove leading low quality (below 3)
- TRAILING:10 <- Remove trailing low quality or N bases (below 10)
- SLIDINGWINDOW:5:20 <- sequences will be scanned with a sliding window of 5nt and quality threshold of 20
- MINLEN:36 <- the reads below 36nt will be discarded

### Trimming RNA with Trimmomatic (~15 minutes, 2 cores);
   Input: .fastq
   Output: .fastq
### Quality control after reads processing
After the sequencing reads have been trimmed it is essential to check how the their quality looks like. If quality is not satisfactory, more strict trimming strategy should be used.  
### Trimming QC fastqc (20 minutes, 1 core).
    Input: .fastq
    Output: .html


## Assemble contigs (week 2)
Assembly of the contigs should be done using a software that considers the length of reads as well as type of input data. They use different algoritms to estimate which the contig overlap that allows for trustworthy assembly. For complex metagenome analysis of Illumina sequencing, Megahit is a leading software, therefore, we will use it in this analysis. 

- Megahit (6 hours, 2 cores).
    Input: .fastq
    Output: .fastq

To think about:
- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter apart from AGTC in your assembly? If so, what are
those?
### After the assembly is completed we need to check it's quality. Important parameters to look at are 
- QC of assembly Quast (45 minutes, 2 cores).
    Input: .fastq
    Output:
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

- Metabat (30 minutes, 2 cores).
    Input: .fasta
    Output: .fasta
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
