### Reads quality control

_1.​ What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?_

Each read in a FASTQ file is represented using four lines:
* @ followed by the sequence identifier
* The raw nucleotide sequence (A, T, C, G, or N)
* Starts with + and may be followed by the same identifier as line 1 (optional)
* ASCII-encoded quality scores for each base in the sequence (same length as line 2)

Paired reads are stored in 2 different files. If file ends with R1 - forward, R2 - reverse. Read IDs typically contain /1 and /2 to distinguish one from another. 

***


_2.​ What is read preprocessing?_

Read preprocessing is the step where adapters and low-quality base-calls are removed from sequencing reads with tools like Trimmomatic. It is necessary to avoid errors and improve data quality. The quality can be checked using FastQC.


***


_3.​ What parameters are of interest when looking into read quality?_

When checking read quality, some key parameters to look at are per base quality, which shows how confident the sequencer is at each position, and per sequence quality, which gives an overall score for each read. Adapter content is also important to see if any adapters are still present. Base composition helps spot any imbalance in A, T, G, and C. GC content shows if the amount of G and C matches what we expect for the organism. Duplication levels tell how often the same reads appear, which could be a sign of PCR bias. Overrepresented sequences can point to contamination or technical artifacts.

***

### Genome and Metagenome Assembly


_4.​ What does it mean to assemble genomic reads and what should the output be?_

Assembling genomic reads means putting together short sequencing reads to reconstruct the original DNA sequence Te output should be contigs.

***

_5.​ What information can you get from the plots and reports given by the assembler (if you get any)?_

Plots and reports provide information about the quality of the assembly: total length of genome, number of contigs, N50(tells length of the average contig), longest contig. It also reports GC content and helps spot problems like fragmented assemblies or missing parts. This info helps you decide if the assembly is complete enough or if more polishing is needed. Graph (.gfa) shows how the assembler connected the data across the genome or within individual contigs, which can help identify possible misassemblies or repeated regions.

***

_6.​ What intermediate steps generate informative output about the assembly?_

**0-assembly/** – Initial layout and graph construction

**10-consensus/** – Consensus base calling from overlaps 

**20-repeat/** – Resolved repeat graph and related data. 

**30-contigger/** – Final contigs and contig statistics. 

**40-polishing/** – Polishing and error correction to improve sequence accuracy.
 
**assembly_graph.gfa** – Useful for understanding assembly fragmentation and complex regions, because it can be visualized using additional programs like Bandage to explore how contigs connect.

**flye.log** – a step-by-step record of the entire assembly process,including parameters, progress, and possible warnings or errors.

***

_7.​ How many contigs do you expect? How many do you obtain?_

I expected only one contig of the full chromosome.

`grep -c "^>" assembly.fasta`
`48`

The raw assembly with Flye produced 48 contigs, so it needs polishing or scaffolding.


***


_8.​ What are “contigs”, “unitigs” and “scaffolds”?_

Contigs are continuous sequences of DNA assembled from overlapping sequencing reads. They represent regions where the assembler is confident about the sequence with no gaps. They can be composed of one or more unitigs.

Unitigs are the smallest type of contig built during assembly, representing unambiguous paths in the assembly graph—before resolving repeats or branching paths. They are used as building blocks for larger contigs.

Scaffolds are larger sequences that may connect multiple contigs using additional information (like read pairing or Hi-C data). They often include gaps (usually represented as Ns) where the sequence is not fully known, but the order and orientation of contigs are inferred.


***

_9.​ Do you expect the same result between different assemblers, for the same data?_

No. Different assemblers use different algorithms and strategies to handle overlaps, errors, and repeats. As a result, they can produce assemblies with differences in: Number of contigs, N50 and contig lengths, Completeness and fragmentation, accuracy and error rates. Some assemblers may perform better with long reads (e.g. Flye, Canu), while others are optimized for short reads or hybrid assemblies. The quality of the result also depends on the settings and parameters used.

***

_10. ​What does it mean that coverage of a genome is 98% at depth of 40X?_

Coverage of 98% means that almost the entire genome has been sequenced.The depth of 40X means that, on average, each base in that 98% region has been sequenced 40 times.T his level of coverage is generally considered very good for reliable genome assembly and analysis.

***

_11. ​Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?_

Yes, the letter N appears when the base could not confidently be determined during assembly, often due to low coverage, unresolved regions, or assembly gaps. Other ambiguity codes may also appear but are less common.


***

### Assembly evaluation

_12.​ What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three._

Number of contigs shows the fragmentation level of the assembly. N50 is the length of the shortest contig (or scaffold) at 50% of the total genome assembly length. A higher N50 is, more contiguous and better-quality assembly we have. There is also a measure to check GC Content Consistency. The percentage of guanine (G) and cytosine (C) bases in the assembled genome compared to the expected GC content of the species.

***

_13. ​How does your assembly compare with the reference assembly? What could have caused the differences?_

<table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Metric</th>
      <th>Reference Assembly</th>
      <th>MyPolished Assembly </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Genome Size (bp)</td>
      <td>191,608,406</td>
      <td>16,957,658</td>
    </tr>
    <tr>
      <td>Longest Contig (bp)</td>
      <td>15,025,146</td>
      <td>4,655,324</td>
    </tr>
    <tr>
      <td>N50 (Contig, bp)</td>
      <td>6,604,031</td>
      <td>2,073,017</td>
    </tr>
    <tr>
      <td>GC Ratio (%)</td>
      <td>41.86</td>
      <td>41.92</td>
    </tr>
    <tr>
      <td>Number of Contigs</td>
      <td>Not specified (likely fewer)</td>
      <td>45</td>
    </tr>
    <tr>
      <td>N's per 100 kbp</td>
      <td>Not reported</td>
      <td>0.00</td>
    </tr>
  </tbody>
</table>

My assembly is based on one full chromosome, so it is naturally smaller than the whole-genome reference. It is more fragmented, with shorter contigs and a lower N50, likely due to the absence of scaffolding and advanced long-read sequencing used in the reference. Differences in assembly tools, sequencing depth, and repeat resolution may also explain the disparity. Still, the similar GC content suggests good base-level accuracy in my assembly.

***

_14.​ Do you think your assembly is better/worse than the public one?_

I focused specifically on chromosome 3 for my assembly, which was more fragmented. In contrast, the public assembly had information about the entire genome and is more complete and contiguous. I think, that public assembly is better, but my analysis still can provide interesting insights.

***


### Annotation

_18.​ What is the difference between structural and functional annotation?_

Structural annotation is about identifying the physical features in the genome, like where genes are located, what their exon-intron structure is, and where things like start and stop codons appear.
Functional annotation, on the other hand, tries to figure out what those genes actually do. It involves assigning functions to genes based on homology, known protein domains, or pathway databases.

***

_19. ​What types of features are detected by the software? Would you trust the prediction of some features over others and why?_

In my project, I used BRAKER for structural annotation and eggNOG-mapper for functional annotation. BRAKER detects features like genes, transcripts, coding sequences (CDS), exons, introns, start and stop codons, and splice sites. It uses both RNA-Seq data and protein evidence to predict gene structures more accurately. In our case, the RNA-Seq data came from Niphotrichum japonicum samples exposed to heat stress, which helped BRAKER align real transcripts to the genome and improve gene prediction.

eggNOG-mapper detects functional features such as orthologous groups, functional descriptions, Gene Ontology (GO) terms, KEGG pathways, and COG categories by comparing our predicted proteins to known databases.

I would trust some features more than others. For example, in BRAKER, exon and CDS predictions are more reliable when they are supported by RNA-Seq alignments, because this shows actual transcription and splice site usage in N. japonicum. In eggNOG-mapper, I would trust GO terms and KEGG pathway assignments more when they are linked to seed orthologs with strong similarity (low E-values), especially if they are based on experimental evidence. These annotations are more likely to be accurate because they are supported by both sequence similarity and biological data.


***

_20.​ Why is it more difficult to do the functional annotation in eukaryotic genomes?_

Functional annotation is harder in eukaryotic genomes because their genes are more complicated—they have introns and exons, and one gene can make different proteins because of alternative splicing. Also, eukaryotic genomes are bigger and have lots of repetitive DNA and non-coding parts, like regulatory regions, which makes it tricky to figure out what’s what. Plus, their sequences aren’t always as similar to known genes, so it’s tougher to predict functions compared to simpler organisms like bacteria.


***

_21.​ How can you evaluate the quality of the obtained functional annotation?_

The quality of functional annotation can be evaluated by several complementary criteria. First, examine the strength of homology evidence, such as low e-values and high similarity scores, which indicate reliable matches to known proteins or domains. It is also essential to consider the evidence level of associated Gene Ontology (GO) terms, giving preference to those based on experimental validation rather than computational prediction.

Second, assess the coverage of annotation by measuring the proportion of proteins that received at least one functional label. Tools like Prokka or EggNOGmapper, as recommended in the manual, should ideally annotate most coding sequences with meaningful descriptions.

Third, evaluate the specificity of functional terms—annotations like "heat shock protein 70" or "WRKY transcription factor" are more informative than general labels such as "unknown function" or "hypothetical protein." High-quality annotations also link genes to defined pathways, which can be verified through pathway enrichment analysis or mapping to KEGG or Reactome databases.

Lastly, the manual encourages critical evaluation of annotation tools, acknowledging that automatic pipelines might introduce errors and may benefit from manual curation or comparison with literature. Overall, a strong annotation is characterized by accurate matches, broad gene coverage, and biologically informative terms.

***


### Homology search

_22.​What available variants of Blast+ are out there and what type of query/database do they use?_


BLAST+ includes several tools tailored to different query/database types:

* blastn: Nucleotide vs. nucleotide

* blastp: Protein vs. protein

* blastx: Translated nucleotide vs. protein

* tblastn: Protein vs. translated nucleotide

* tblastx: Translated nucleotide vs. translated nucleotide

* psiblast: Iterative protein vs. protein (profile-based)

* megablast: Fast nucleotide vs. nucleotide (for highly similar sequences)

* rpsblast / rpstblastn: Protein or nucleotide vs. conserved domain database


***


_23. ​How relevant is the output format that you choose?_

There are different kinds of output formats.The text is human-readable and good for quick inspection. If you need to save output for later format of an archieve is the best. Tabular, XML and JSON formats(for web) necessary if we need to analyze dat , because of their informativs structure.

***


### Mapping

_25. ​What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?_

SAM files are text-based files that store sequence alignment information, including read names, positions, and mapping quality. BAM files are the compressed, binary version of SAM files, containing the same data. Because BAM files are smaller and faster to process, they are more efficient for storage and analysis. This is why BAM is preferred over SAM in most workflows.

***

_26.​What percentage of your reads map back to your contigs? Why do you think that is?_

Based on the alignment logs, only about 8-9% of the RNA-seq reads map back to the assembled contigs (9.40% and 8.46% overall alignment rates for the two samples shown). This low mapping rate is likely because the assembled genome is incomplete - many genes and genomic regions are missing from the contigs, so the RNA transcripts from those regions cannot find matching sequences to align to. 


***

_27.​What do you interpret from your read coverage differences across the genome?_

The read coverage varies across the assembled chromosome. Several contigs, such as contig_10_pilon, contig_11_pilon, contig_17_pilon, contig_25_pilon, and contig_69_pilon, show high coverage and mean depth, indicating regions with strong transcriptional activity. Other contigs show low or no coverage, suggesting limited or no expression across the dataset. Since only chromosome 3 was assembled and used as the reference, the coverage differences reflect variation in transcriptional activity along this chromosome, rather than across the entire genome.

***

_28.​Do you see big differences between replicates?_

Replicates within each condition display generally consistent coverage levels. Heat-treated samples range from 21.19× to 28.73×,while control samples show coverage ranging from 22.42× to 24.14×.
The variation across samples is relatively minor and does not suggest significant inconsistencies among replicates.

***

### Read counting

_30.​ What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?_

![gene counts](https://github.com/user-attachments/assets/d885e8ff-1dd1-4e21-bfc6-b24031e081fe)

Most genes are expressed(between 100 and 10,000 counts), centered around a moderate count level, with some low or non-expressed genes. There are also many genes with very low counts (close to log10 = 0), which could be noise or very low expression. 

***

### Expression analyses

_31.​ If your expression results differ from those in the published article, why could it be?_

Compared to the study by Zhou et al. (2023), this analysis identified fewer differentially expressed (DE) genes. A total of 820 genes were significantly regulated (FDR < 0.1), including 287 upregulated and 335 downregulated genes, whereas the original study reported 2,363 DE genes—over 1,200 upregulated and more than 1,100 downregulated. Despite this difference in scale, both analyses consistently highlighted similar gene families, such as heat shock proteins, ABC transporters, transcription factors, and other stress-related proteins. The smaller number of DE genes detected in this analysis can largely be attributed to project-specific limitations: only chromosome 3 was used as a reference, which excluded many transcripts from other genomic regions. Furthermore, the annotation generated using eggNOG-mapper may be less complete than the curated reference annotation applied in the original publication, and lower mapping rates with fewer assigned reads reduced the sensitivity of differential expression detection.

Nevertheless, the expression patterns observed here closely reflect those reported by Zhou et al. Stress-response genes, including heat shock proteins, were upregulated in heat-treated samples, while transporter and regulatory genes showed higher expression in controls. These findings support a clear transcriptional response to heat stress, confirming the biological relevance of the results despite the narrower scope of this dataset.

***

_32.​ How do the different samples and replicates cluster together?_

![Image](https://github.com/user-attachments/assets/584d4475-b5a0-4073-a65c-535ad67c6689)

 There is a clear separation between the two groups: control and treatment.Control samples cluster on the left side of the plot. They are spread out along PC1, with some variation along PC2 as well. Heat-treated samples group tightly together, it can mean that they are consistent in theirexpression profile under heat stress. Principal Component 1 (PC1) explains 69% of the variance, which is a substantial portion. The clear separation along PC1 suggests that this component is the primary driver differentiating the two groups. PC2 explains 19% of the variance and shows some vertical spread, especially in the control group.

***

_33. ​How did you sort your differential expression results? Why?_

To identify the most reliably regulated genes, differential expression results were filtered and ranked by statistical confidence. Genes were considered significantly differentially expressed if they had a false discovery rate (FDR) below 0.1 and an absolute log₂ fold change greater than 1. Among these, the top 10 upregulated and top 10 downregulated genes were selected based on the lowest adjusted p-values. This method ensures that the highlighted genes are both strongly regulated and statistically robust, minimizing the risk of false positives. The same criteria were applied for result table generation and visualizations.

***


_34.​ Do you need a normalization step? What would you normalize against? Does DESeq do it?_

Normalization is essential to correct for differences in sequencing depth and RNA composition between samples. Without normalization, observed changes in read counts might result from technical variability instead of true biological differences. DESeq2 handles normalization automatically using the estimateSizeFactors method, which assumes that most genes are not differentially expressed. This approach scales the counts accordingly, allowing for accurate comparison of gene expression across samples.


***

