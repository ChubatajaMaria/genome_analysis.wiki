# Project Aim

This project aims to explore bioinformatics tools and methods commonly used in analysing sequencing data by re-analyzing the article 'Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses'. The analysis will focus on the third chromosome rather than the whole genome, making a full reevaluation of the paper impossible. However, there should be some similarities and parallels in the results.

## Summary of the paper

Bryophytes, including Niphotrichum japonicum, are highly resilient to extreme conditions like heat and drought. This study assembled the N. japonicum genome using Nanopore long reads and Hi-C scaffolding, revealing a conserved autosomal structure but a disordered sex chromosome. Comparative analysis identified 10,019 unique genes that may contribute to its resilience, with transcriptome data showing differential expression in response to heat stress. Key findings include conserved heat response mechanisms, species-specific gene expansions, and structural adaptations that enhance thermal tolerance.


# Workflow

● Reads preprocessing: trimming + quality check (during Genome Assembly)

Because data in the paper is already preprocessed we will do it just to check how it works. 
There will be used one Illumina DNA sample.

● Genome assembly of Nanopore reads.

For this we will use Flye, it can take around 8 hours.

● Polish the assembly with Illumina reads.

Pilon(2 cores, including read mapping)

● Assembly quality assessment with Busco and Quast.

● Structural and functional annotation.

● Differential expression analysis (including different comparisons)

Extra analyses:

● Assembly with different parameters or assemblers.


● Assembly evaluation with Merqury.

● Scaffold assembly with HiC data.

● Assemble and annotate the chloroplast genome




## Potential Time Bottlenecks
The main bottlenecks are software that takes several hours to run, especially with limited CPU cores:

Canu (~17 h, 4 cores) → Very long runtime, could be sped up with more cores.

Pilon (~12 h, 2 cores) → Might slow down further analysis due to read mapping.

BRAKER2 (~3 h, 16 cores) → Although it uses many cores, it still takes a significant time.

featureCounts (~12 h, 1 core for 6 RNA samples) → A clear bottleneck since it runs on a single core.

Flye (~5 h, 16 cores) → Takes time, but uses many cores efficiently.

## Suggestions to Reduce Bottlenecks
Increase core allocation where possible, particularly for Canu, Pilon, and featureCounts.

Consider parallelizing featureCounts across multiple cores if possible.



Identify potential time bottlenecks.
## Project Timeline  


| **Phase** | **Task** | **Deadline** | **Estimated Time (hrs)** | **Software/Tools** |
|-----------|---------|-------------|----------------------|------------------|
| **Phase 1: Initial Setup and Preparation** | Set up GitHub repositories | Before April 1 | 2 | GitHub |
|  | Complete project plan | April 3 | 4 | GitHub Wiki |
| **Phase 2: Genome Assembly and Reads Preprocessing** | Genome assembly of Nanopore reads | April 7 |12| Flye |
|  | Reads preprocessing: trimming + quality check (before and after) | April 12 | 6 | FastQC, Trimmomatic |
|  | **Extra:** Assembly with different parameters or assemblers | April 7 | 12 | Canu, Shasta |
|  | Polish the assembly with Illumina reads | April 10 | 13 | Pilon |
| **Phase 3: Assembly Quality and Annotation** | Assembly quality assessment with BUSCO and QUAST | April 22 | 12 | BUSCO, QUAST |
|  | **Extra:** Assembly evaluation with Merqury | April 22 | 4 | Merqury |
|  | Structural and functional annotation | April 25 | 6 | BRAKER2, EggNOG-mapper|
|  | **Extra:** Assemble and annotate the chloroplast genome | April 25 | 4 |BRAKER2|
| **Phase 4: Differential Expression and Comparative Genomics** | Finish comparative genomics and quality assessment | April 28 | 8 | QUAST, Merqury, BUSCO |
|  | **Extra:** Scaffold assembly with Hi-C data | April 28 | 4 | Yahs |
|  | Differential expression analysis (including different comparisons) | April 28 | 8 | DESeq2|
|  | RNA masking | May 2 | 3 | RepeatMasker |
|  | RNA mapping | May 2 | 1 | hisat2 |
| **Phase 5: Advanced Analysis and Investigations** | Validate RNA mapping results | May 9 | 8 | Samtool|
|  | Read counting | May 14 | 6 | STAR, featureCounts|
| **Phase 6: Final Processing and Presentation** | Complete differential expression analysis| May 20 | 10 | DESeq2, edgeR, IQ-TREE |
|  | Summarize results and finalize wiki documentation | May 23 | 6 | GitHub Wiki |
|  | Project presentations | May 28 | 4 | PowerPoint|

# Data Overview

Nanopore long reads for assembly of chromosome 3

Illumina short reads for polishing the assembled sequence

Illumina RNA-seq reads for transcriptome analysis under heat stress and - control conditions

(Extra) Illumina Hi-C reads for scaffolding


# Data Management

The project is organized into separate folders: analyses, code, data and documentation. Raw data, trimmed data and metadata are stored in the data/ folder, each analysis step has its own subfolder in analyses/, and scripts are stored in code/.

![structure](https://drive.google.com/file/d/13hiOoLI1nZFLFfq-TKEyR81cY3j09GOG/view?usp=sharing)



# References

Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. 2023. Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science 14: 1271357; https://doi.org/10.3389/fpls.2023.1271357