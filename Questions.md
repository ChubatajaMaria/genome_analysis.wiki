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

The quality of the functional annotation can be evaluated by looking at the strength of the homology evidence, which is reflected by low e-values to seed orthologs and GO terms based on experimental evidence. It can also be assessed by the proportion of annotated proteins, meaning how many obtained at least one annotation, and by how specific the assigned functions are. For example, whether a protein is linked to a defined pathway or just labeled as “function unknown”. A good annotation shows strong matches, high coverage, and clear functional terms.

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

The mapping rates were 9.40%, 8.46%, and 8.55% for the control replicates, and 8.85%, 8.71%, and 9.40% for the heat-treated samples. The low percentages are expected considering that the reference assembly represents only a small portion of the genome, chromosome 3, and the RNA-seq dataset likely includes transcripts from genes not present in the assembly.

_27.​What do you interpret from your read coverage differences across the genome?_

The read coverage varies across the assembled chromosome. Several contigs, such as contig_10_pilon, contig_11_pilon, contig_17_pilon, contig_25_pilon, and contig_69_pilon, show high coverage and mean depth, indicating regions with strong transcriptional activity. Other contigs show low or no coverage, suggesting limited or no expression across the dataset. Since only chromosome 3 was assembled and used as the reference, the coverage differences reflect variation in transcriptional activity along this chromosome, rather than across the entire genome.

_28.​Do you see big differences between replicates?_

Within each condition, replicates show overall consistent coverage. Control samples range from 22.42× to 24.14×, while heat-treated samples range from 21.19× to 28.73×. The higher value in Heat_treated_42_12h_3 may reflect technical variation or a biological effect, but the differences are not large enough to indicate major inconsistencies between replicates.

### Read counting

_30.​ What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?_


The histogram shows the distribution of total read counts per gene on a log10 scale. Most genes have log10-transformed counts between 2 and 4, corresponding to approximately 100 to 10,000 reads. A smaller number of genes have low counts (log10 < 1), while highly expressed genes (log10 > 4) are less frequent. The majority of genes are expressed, and a count of at least 10 reads is a reasonable threshold to consider a gene as expressed in this context.

### Expression analyses

_31.​If your expression results differ from those in the published article, why could it be?_

Compared to the published results by Zhou et al. (2023), this analysis identified fewer differentially expressed genes. A total of 820 genes were significantly regulated (FDR < 0.1), including 287 upregulated and 335 downregulated genes, whereas the original study reported 2,363 DE genes, with over 1,200 upregulated and more than 1,100 downregulated. Still, both analyses highlighted similar gene families, including heat shock proteins, ABC transporters, transcription factors, and other stress-related proteins.

The lower number of detected genes is mainly explained by project limitations. This analysis used only chromosome 3 as reference, excluding transcripts from other genomic regions. The annotation generated with eggNOG-mapper may be less complete than the reference annotation used in the original study. Lower mapping rates and fewer assigned reads also reduced the sensitivity of the differential expression analysis.

Despite these limitations, the observed expression pattern agrees with the published results. Stress-related genes show higher expression in heat-treated samples, while regulatory and transporter genes are more expressed in controls. This reflects a real transcriptional response to heat stress, even within the reduced scope of this dataset.

***

_32.​How do the different samples and replicates cluster together?_

![Image](https://github.com/user-attachments/assets/584d4475-b5a0-4073-a65c-535ad67c6689)

 There is a clear separation between the two groups: control and treatment.Control samples cluster on the left side of the plot. They are spread out along PC1, with some variation along PC2 as well. Heat-treated samples group tightly together, it can mean that they are consistent in theirexpression profile under heat stress. Principal Component 1 (PC1) explains 69% of the variance, which is a substantial portion. The clear separation along PC1 suggests that this component is the primary driver differentiating the two groups. PC2 explains 19% of the variance and shows some vertical spread, especially in the control group.

***

_33.​How did you sort your differential expression results? Why?_

The differential expression results were sorted based on adjusted p-value to prioritize genes with the strongest statistical support. Genes with an FDR less than 0.1 and an absolute log2FoldChange above 1 were considered significantly regulated. From this set, the top 10 up- and downregulated genes were selected by ordering them by adjusted p-value. This sorting ensures that the reported genes are not only differentially regulated but also reliably detected, reducing the chance of false positives. This approach was used consistently for plotting and for generating the result tables.

_34.​Do you need a normalization step? What would you normalize against? Does DESeq do it?_

Yes, a normalization step is needed to account for differences in sequencing depth and RNA composition across samples. Without it, differences in read counts could reflect technical variation rather than true biological differences. DESeq2 performs this step internally using tthe estimateSizeFactors method, which adjusts counts assuming most genes are not differentially expressed. This makes expression values comparable across samples for differential analysis.


***

***


### Reads quality control

_1.​ How is the quality of your data?_
The data shows high quality, which was expected considering the reads were already cleaned, with most reads above Q30 and no adapters detected, so trimming focused only on removing low-quality bases. After trimming, the quality remained strong for both read files, with no changes in GC content, duplication, or read length distribution.

_2.​ How important is read preprocessing for downstream analyses and why?_

Read preprocessing is essential because low-quality bases or sequencing artifacts can affect downstream analyses like assembly, alignment, or expression quantification. Cleaning the reads improves accuracy, ensures better mapping, reduces errors and the risk of false results, and makes the overall output more reliable.

_3.​ What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?_

The “fail” in R2’s k-mer content is due to the overrepresentation of "CAAAAAT" at position 1, likely caused by the parameter for trimming low-quality bases at the 5′ end (LEADING:20). This may have exposed the same sequence across many reads that was not originally visible. While this could introduce slight bias in downstream analysis, the bias at position 1 of R2 only affects one end of paired-end reads and is unlikely to compromise the quality of the polishing step. Nevertheless, since the reads were already cleaned before trimming, I used the original clean reads for polishing.

### Reads preprocessing

_4.​ How many reads have been discarded after trimming?_

Out of 20,979,851 input read pairs, 83,618 pairs (0.40%) were fully discarded after trimming, meaning 167,236 reads were removed. The rest were either kept as full pairs or retained as unpaired reads.

_5.​ How can this affect your future analyses and results?_

The small number of discarded reads (0.40%) is unlikely to affect downstream results. Coverage remains high, and this level of loss doesn’t compromise polishing. However, since the provided reads were already cleaned, I chose to use the original reads for downstream processes.

_6.​ How is the quality of your data after trimming?_

After trimming, the data quality remains high. Per base quality improved slightly, especially at the ends, and most positions stayed above Q30. Length distribution, base composition, and duplication levels did not change, which is expected since trimming only removed low-quality bases. The bias in the first 10–12 bases remained, likely from library prep. A single k-mer (CAAAAAT) became overrepresented at position 1 in R2, probably due to the LEADING:20 setting, but this does not affect overall quality. [Click here to see the full results](https://github.com/andrescollazos/GenomeAnalysis/wiki/Quality-control-and-trimming#after-trimming).

7.​ What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
I used a quality threshold of 20 for LEADING, TRAILING, and SLIDINGWINDOW. This means bases with Phred scores below 20 were trimmed from the ends or when a 4-base window dropped below Q20. A Phred score of 20 corresponds to a 1% error rate. The goal was to remove low-confidence bases while preserving as much of the read as possible. However, LEADING:20 likely exposed a repeated sequence at the 5′ end in R2, causing the observed k-mer bias.

### Genome and Metagenome Assembly

_8.​ What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?_
K-mers are all subsequences of length k found in the reads. Assemblers use them to build graphs (like de Bruijn graphs) that help reconstruct the genome. Choosing a small k increases connectivity, which helps in low-coverage regions, but it can create ambiguity in repetitive regions. A large k reduces ambiguity and helps resolve repeats because longer sequences are more likely to be unique, but it requires higher coverage and more accurate reads. If k is too large, the graph may break and the assembly becomes fragmented.

_9.​ Some assemblers can include a read-correction step before doing the assembly. What is this step doing?_

The read correction step improves the accuracy of raw sequencing reads before assembly begins. It targets common errors in long-read technologies like Nanopore by aligning overlapping reads and correcting mismatches based on consensus. For instance, if most reads agree on a base and one read differs, the assembler assumes it is an error and fixes it. This correction step reduces false overlaps, improves graph construction, and results in more reliable contigs.

### Annotation

_10.​ How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?_

In my contigs, BRAKER predicted 2932 genes, 3225 mRNAs including isoforms, 3225 CDS, 18147 exons, 14922 introns, 3219 start codons, and 3218 stop codons. These values reflect the structural features identified from chromosome 3 only. In comparison, the authors reported 26898 protein-coding genes for the complete genome of Niphotrichum japonicum, which includes all 14 chromosomes. As expected, my annotation includes fewer features, since it covers only a portion of the genome.

_11.​ How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?_

Out of 3,225 predicted proteins, 1,725 have at least one annotation, and 164 are considered hypothetical proteins. Although none are explicitly labeled as “hypothetical,” this group includes 122 entries with no functional description (marked as “-”), 40 annotated as domains or proteins of unknown function, and 2 labeled as uncharacterized families. These entries lack meaningful annotations despite being predicted coding sequences. This is likely due to a combination of factors, such as lack of significant homology to known proteins, the presence of lineage-specific genes, annotation gaps in reference databases, or incorrect gene predictions. To tackle this, I would run additional tools like InterProScan to detect conserved domains and use broader or more updated protein databases.

### Homology search

_14.​What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?_

The e-value is the number of hits expected to occur by chance; the lower it is, the more significant the match. The bitscore measures the quality of the alignment; the higher it is, the better the match. The e-value increases with database size, since more sequences raise the chance of random hits. The bitscore is not affected by database size. For the best matches, low e-values and high bitscores are expected.

### Mapping

_15.​What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?_

mRNA reads may fail to map due to splicing (in eukaryotes), poor genome annotation, sequencing errors, contamination, or reads from unannotated regions. This issue is more common in eukaryotic projects because spliced mRNAs require splice-aware aligners, unlike in prokaryotes where genes are continuous and easier to map.

_16.​Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?_

Some reads do not align to genes because the reference assembly includes only chromosome 3, so transcripts originating from other regions of the genome cannot be mapped. Other factors such as unannotated transcripts, non-coding RNAs, novel splice forms, or ambiguous and low-quality reads may also contribute to the unmapped fraction. Since this is RNA-seq data, most reads are expected to map to expressed genes. However, the mapping rate was approximately 8.88%, which reflects the limitations of using a partial assembly for transcriptome alignment.

### Expression analyses

_17.​What effect and implications does the p-value selection have on the expression results?_

The p-value threshold affects how many genes are called significant. A lower threshold reduces false positives but may miss real effects. A higher one increases sensitivity but risks including noise. An FDR of 0.1 was used here to balance both, meaning up to 10% of the significant genes may be false positives. This directly affects the number of reported genes and how the response to heat stress is interpreted.

_18.​What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?_

The q-value is the false discovery rate (FDR) adjusted p-value. It estimates the proportion of false positives among the significant results. The p-value measures the probability of observing the data under the null hypothesis but doesn’t correct for multiple testing. In differential expression, thousands of genes are tested, so using raw p-values increases the risk of false positives. The q-value controls for this. Here, statistical significance was determined using the q-value (adjusted p-value).

_19.​What would you do to increase the statistical power of your expression analysis?_

To increase statistical power, the RNA-seq reads should be mapped to the full genome instead of only chromosome 3. This would allow more genes to be included and reduce the loss from unmapped reads. Improving the annotation quality by using a more complete reference would also help. These changes would make the analysis more reliable and allow more confident detection of differentially expressed genes.
***
