# Project Aim

The aim of the project is to recreate results from the paper 'Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses'. Analysis will be performed on the third chromosome, not the whole genome, but there must be some similarities in the results.

## Summary 

With a diversity of approximately 22,000 species, bryophytes (hornworts,
liverworts, and mosses) represent a major and diverse lineage of land plants.
Bryophytes can thrive in many extreme environments as they can endure the
stresses of drought, heat, and cold. The moss Niphotrichum japonicum
(Grimmiaceae, Grimmiales) can subsist for extended periods under heat and
drought conditions, providing a good candidate for studying the genetic basis
underlying such high resilience. Here, we de novo assembled the genome of N.
japonicum using Nanopore long reads combined with Hi-C scaffolding
technology to anchor the 191.61 Mb assembly into 14 pseudochromosomes.
The genome structure of N. japonicum’s autosomes is mostly conserved and
highly syntenic, in contrast to the sparse and disordered genes present in its sex
chromosome. Comparative genomic analysis revealed the presence of 10,019
genes exclusively in N. japonicum. These genes may contribute to the species-
specific resilience, as demonstrated by the gene ontology (GO) enrichment.
Transcriptome analysis showed that 37.44% (including 3,107 unique genes) of the
total annotated genes (26,898) exhibited differential expression as a result of
heat-induced stress, and the mechanisms that respond to heat stress are
generally conserved across plants. These include the upregulation of HSPs,
LEAs, and reactive oxygen species (ROS) scavenging genes, and the
downregulation of PPR genes. N. japonicum also appears to have distinctive
thermal mechanisms, including species-specific expansion and upregulation of
the Self-incomp_S1 gene family, functional divergence of duplicated genes,
structural clusters of upregulated genes, and expression piggybacking of hub
genes. Overall, our study highlights both shared and species-specific heat
tolerance strategies in N. japonicum, providing valuable insights into the heat
tolerance mechanism and the evolution of resilient plants.


# Workflow

● Reads preprocessing: trimming + quality check (before and after)
Besause data in the paper is already preprocessed we will do it just to check how it works. Thwere will be used one Illumina DNA sample.

● Genome assembly of Nanopore reads.

For this we will use Flye, it can tak around 8 hours.
1-5 april

● Polish the assembly with Illumina reads.

5-7 APril Pylon


● Assembly quality assessment with Busco and Quast.

● Structural and functional annotation.

● Differential expression analysis (including different comparisons)

Extra analyses:

● Assembly with different parameters or assemblers.


● Assembly evaluation with Merqury.

● Scaffold assembly with HiC data.

● Assemble and annotate the chloroplast genome

● Find unique genes in N. japonicum and DEGs in the Chloroplast genome

● Gene enrichment analysis for unique and/or DEGs in N. japonicum.

● Plot synteny with a related genome, either based on DNA sequence identity or on
protein position

● Identify duplicated genes


## Software

Here is a list of software tools that will be used:

### DNA Assembly

Flye (~5 h, 16 cores)

Canu (~17 h, 4 cores) takes a lot of time so, w e

Pilon (~12 h, 2 cores, including read mapping)

Deepvariant (~13 h, 4 cores, including read mapping)

RepeatMasker (~1 h 40 min, 4 cores)

GetOrganelle (~2 h, 4 cores) for cpDNA

### Assembly Scaffolding

Yahs (~1 h, 4 cores)

### RNA Assembly

Trinity (~5.5 h, 4 cores)

### Assembly Evaluation

Quast (<15 min, 1 core)

BUSCO (Time not specified)

Merqury (Time not specified)

MUMmerplot (<5 min, 1 core)

### Annotation

BRAKER2 (~20 min to map RNA, ~3 h to run BRAKER2, 16 cores)

eggNOGmapper (~2 h, 1 core)

### Phylogenetic Placement

GTDB-Tk (~45 min, 16 cores)

### Aligners

BWA (~1 h, 2 cores)

hisat2 (~20 min, 16 cores)

STAR (~15 min, 8 cores)

### Differential Expression Analysis

featureCounts (~12 h to map 6 RNA samples and count, 1 core)

DESeq2 (Variable, a few minutes)

### Gene Enrichment Analysis

rrvgo (Variable, a few minutes)

### Protein Clustering

Orthofinder (~15 min - 1 h, 4 cores for proteomes from two species)

## Potential Time Bottlenecks
The main bottlenecks are software that takes several hours to run, especially with limited CPU cores:

Canu (~17 h, 4 cores) → Very long runtime, could be sped up with more cores.

Pilon (~12 h, 2 cores) → Might slow down further analysis due to read mapping.

Deepvariant (~13 h, 4 cores) → High computational demand.

BRAKER2 (~3 h, 16 cores) → Although it uses many cores, it still takes a significant time.

featureCounts (~12 h, 1 core for 6 RNA samples) → A clear bottleneck since it runs on a single core.

Flye (~5 h, 16 cores) → Takes time, but uses many cores efficiently.

## Suggestions to Reduce Bottlenecks
Increase core allocation where possible, particularly for Canu, Pilon, and featureCounts.

Consider parallelizing featureCounts across multiple cores if possible.

Pre-filter data before running deepvariant to reduce unnecessary computations.

Use cloud or high-performance computing (HPC) if available to distribute workload efficiently.



Identify potential time bottlenecks.
# Project Timeline  

# Project Timeline 

# Project Timeline and Task Breakdown (Paper IV - Zhou et al. 2023)
# Project Timeline and Task Breakdown (Paper IV - Zhou et al. 2023)

| **Phase** | **Task** | **Deadline** | **Estimated Time (hrs)** | **Software/Tools** |
|-----------|---------|-------------|----------------------|------------------|
| **Phase 1: Initial Setup and Preparation** | Set up GitHub repositories | Before April 1 | 2 | GitHub |
|  | Complete project plan | April 3 | 4 | GitHub Wiki |
| **Phase 2: Genome Assembly and Reads Preprocessing** | Genome assembly of Nanopore reads | April 7 | 10–12 | Flye |
|  | **Extra:** Assembly with different parameters or assemblers | April 7 | 10–12 | Flye, Canu, Shasta |
|  | Polish the assembly with Illumina reads | April 10 | 6–8 | Minimap2, BWA, Samtools |
|  | Reads preprocessing: trimming + quality check (before and after) | April 12 | 6 | Pilon |
| **Phase 3: Assembly Quality and Annotation** | Assembly quality assessment with BUSCO and QUAST | April 22 | 12 | BUSCO, QUAST |
|  | **Extra:** Assembly evaluation with Merqury | April 22 | 12 | Merqury |
|  | Structural and functional annotation | April 25 | 8–10 | Prokka, EggNOG-mapper, BUSCO |
|  | **Extra:** Assemble and annotate the chloroplast genome | April 25 | 8–10 | Prokka, Geneious |
| **Phase 4: Differential Expression and Comparative Genomics** | Finish comparative genomics and bin quality assessment | April 28 | 8 | QUAST, Merqury, BUSCO |
|  | **Extra:** Scaffold assembly with Hi-C data | April 28 | 8 | Hi-C tools |
|  | Differential expression analysis (including different comparisons) | April 28 | 8 | DESeq2, edgeR |
|  | **Extra:** Find unique genes in *N. japonicum* and DEGs in the chloroplast genome | April 28 | 8 | DESeq2, edgeR, IQ-TREE |
|  | RNA trimming and mapping | May 2 | 6 | Trimmomatic, HISAT2, STAR |
| **Phase 5: Advanced Analysis and Investigations** | Validate RNA mapping results | May 9 | 8 | Samtools, RSeQC |
|  | Read counting | May 14 | 6 | featureCounts, HTSeq |
|  | **Extra:** Gene enrichment analysis for unique and/or DEGs in *N. japonicum* | May 14 | 6 | GOseq, clusterProfiler |
|  | **Extra:** Plot synteny with a related genome (DNA sequence identity or protein position) | May 14 | 6 | SynMap, MCScanX |
|  | **Extra:** Identify duplicated genes | May 14 | 6 | OrthoFinder, DupGen_finder |
| **Phase 6: Final Processing and Presentation** | Complete DE analysis and phylogeny | May 20 | 10 | DESeq2, edgeR, IQ-TREE |
|  | Summarize results and finalize wiki documentation | May 23 | 6 | GitHub Wiki |
|  | Project presentations | May 28 | 4 | PowerPoint|


---
y + Duplicated Genes)  


# Data Management

Identify data types (RNA-seq, WGS, etc.).

Estimate storage requirements.

# Data Organization

Plan folder structures and naming conventions.

