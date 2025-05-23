# Preprocessing

## FastQC Analysis of Raw Illumina Reads

> ### Per base sequence quality

The per-base sequence quality for both R1 and R2 reads is consistently high and reliable, with the majority of positions scoring above Q30. A gradual quality drop is observed toward the end of the reads, particularly in R2, but most values remain above Q20, which is still within acceptable limits for most analyses. This decline is typical of Illumina sequencing due to signal decay and phasing issues in later cycles. 

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/80ad9340-a964-4831-ba23-53d829177b5b" alt="R1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/27d04e16-23a2-4424-aa9d-2316aabe0f14" alt="R2" width="400"/></td>
  </tr>
</table>

> ### Per sequence quality scores

Average quality per read is around Q35 for R1 and R2, it means, that data can be used without additional filtering.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b98593f4-7690-4fb0-b2dd-cc5516827d34" alt="R1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/4afcd5c9-2f58-44ad-aabe-1221355d1d6c" alt="R2" width="400"/></td>
  </tr>
</table>



> ### Per base sequence content

The proportions of A, G, C,T are mostly remain stable across the read. Only the first 15 bases show an imbalance in both plots. Since this occurs at the beginning of the read, it is unlikely to significantly affect the analysis.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2675f6c4-380e-477e-b40b-4c6d88d307b3" alt="R1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/9e6f0f9e-94f5-4b3a-87c4-8f68e190b227" alt="R2" width="400"/></td>
  </tr>
</table>

> ### Per sequence GC content

There is a single peak on the graph, centered around 40%. No major contamination or bias in GC content is present affecting either read.The data is typical and clean, supporting the reliability of downstream analyses.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/93d339d4-6df6-405d-9506-16b862fe0677" alt="R1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/ab24a15d-f1db-40e1-aafe-83c5b6b6dbbe" alt="R2" width="400"/></td>
  </tr>
</table>

> ### Per base N content 
There are no ambiguous bases in the dataset, all lines show 0 %.
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/33263b40-d39c-4bda-901d-9a69859bb11d" alt="r1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/9537893d-fa0d-4fe2-be4a-7610e40b4500" alt="r2" width="400"/></td>
  </tr>
</table>


> ### Sequence length distribution 

Based on this graph, we can determine where the data can be trimmed. Most reads are 150 bp long, and there are no reads shorter than 136 bp.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/dc986427-8852-4b4d-b267-61b4b4123470" alt="R1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/6e620056-75f6-4212-8f79-5eee20fff889" alt="IR2" width="400"/></td>
  </tr>
</table>

> ### Sequence Duplication Levels

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/ab21c142-1051-4c81-9f97-63ae748e9435" alt="R1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/ca760615-5dae-4be9-8013-dca527093239" alt="R2" width="400"/></td>
  </tr>
</table>


> ### Overrepresented sequences
**No overrepresented sequences**

> ### Adapter content
There are no adapters; because data was already cleaned.
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/71146fd7-645f-437b-b224-34a3d7370c7a" alt="r1" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/0678a00e-7553-4542-a9d3-e047dbc72281" alt="r2" width="400"/></td>
  </tr>
</table>

## Trimming

For trimming was used trimmomatic with parameters below.

**HEADCROP:15**: Trims the first 15 bases from the start of each read to remove low-quality or biased bases.

**MINLEN:136**: Discards any reads shorter than 136 bases after trimming, ensuring only long, high-quality reads are kept.



# Raw genome assembly

Based on `flye.log`:

	Total length: 16931230

	Fragments: 48

	Fragments N50:	2068996

	Largest frg:	4646254

	Scaffolds:	0

	Mean coverage:	577

## QUAST evaluation

QUAST was used on the raw unpolished assembly to evaluate its structural quality before polishing.

<img width="313" alt="Image" src="https://github.com/user-attachments/assets/9ffeadc6-c4a8-41b3-b54b-c8f2c1f8cf58" />


# Assembly polishing

To improve the accuracy of my genome assembly, I used Pilon to polish it with high-quality short reads. This step helps correct small errors, such as base mismatches and indels, that are common in assemblies based on long-read data. Pilon compares the draft assembly to the aligned Illumina reads and makes corrections where needed. After polishing, the assembly is more reliable for downstream analyses like annotation or expression studies.
<h3>🔍 Comparison: Polished vs. Unpolished Assembly</h3>

<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Unpolished</th>
      <th>Polished</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong># of contigs</strong></td>
      <td>45</td>
      <td>45</td>
    </tr>
    <tr>
      <td><strong>Largest contig</strong></td>
      <td>4,646,254 bp</td>
      <td>4,655,324 bp</td>
    </tr>
    <tr>
      <td><strong>Total length</strong></td>
      <td>16,925,676 bp</td>
      <td>16,957,658 bp</td>
    </tr>
    <tr>
      <td><strong>GC content</strong></td>
      <td>42.09%</td>
      <td>41.92%</td>
    </tr>
    <tr>
      <td><strong>N50</strong></td>
      <td>2,068,996 bp</td>
      <td>2,073,017 bp</td>
    </tr>
    <tr>
      <td><strong>N75</strong></td>
      <td>1,262,558 bp</td>
      <td>1,264,923 bp</td>
    </tr>
    <tr>
      <td><strong>L50</strong></td>
      <td>3</td>
      <td>3</td>
    </tr>
    <tr>
      <td><strong>L75</strong></td>
      <td>5</td>
      <td>5</td>
    </tr>
    <tr>
      <td><strong># N's per 100 kbp</strong></td>
      <td>0.00</td>
      <td>0.00</td>
    </tr>
  </tbody>
</table>

* The number of contigs stayed the same, but the largest contig and total length slightly increased after polishing.

* A small increase in N50 and N75 suggests the contigs are slightly more continuous.

* GC content slightly decreased, which could reflect more accurate base correction.

* No ambiguous bases (N's) were introduced or removed.


Polishing with Pilon made minor improvements to contiguity and accuracy. While the overall structure didn't change much, polishing is still important for base-level corrections, which matter for downstream analysis like annotation or variant detection.

## Busco results 
The polished assembly was evaluated with help of BUSCO to compare it with the embryophyta_odb10 land plants database. That way biological completeness is assesed.

<img width="885" alt="Image" src="https://github.com/user-attachments/assets/aede4c32-412a-4af9-9929-6b9ce7d28855" />

Only 9.4% of expected single-copy genes were found in the assembly, which is very low for a eukaryotic genome.

A very high 90.2% of BUSCOs are missing, 9.0% were single-copy and 0.4% were duplicated, 0.4% were fragmented.
The low BUSCO completeness shows that the genome is likely missing many genes that you can find in land plants.

# Assembly scaffolding (additional analysis)

<img width="1074" alt="HiC" src="https://github.com/user-attachments/assets/1a73cd61-b7bf-4e09-993d-d1fcba7470c2" />

<h3>🔍 Comparison: Scaffolded vs. Unpolished Assembly</h3>

<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Unpolished</th>
      <th>Scaffolded</th>
      <th>Interpretation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong># of contigs</strong></td>
      <td>45</td>
      <td>37</td>
      <td>Improved continuity; fewer fragments</td>
    </tr>
    <tr>
      <td><strong>Largest contig</strong></td>
      <td>4,646,254 bp</td>
      <td>15,960,209 bp</td>
      <td>Major improvement; large scaffold formed</td>
    </tr>
    <tr>
      <td><strong>Total length</strong></td>
      <td>16,925,676 bp</td>
      <td>16,958,858 bp</td>
      <td>Slight increase; consistent genome size</td>
    </tr>
    <tr>
      <td><strong>GC content</strong></td>
      <td>42.09%</td>
      <td>41.92%</td>
      <td>Slightly lower after polishing</td>
    </tr>
    <tr>
      <td><strong>N50</strong></td>
      <td>2,068,996 bp</td>
      <td>15,960,209 bp</td>
      <td>Greatly improved contiguity</td>
    </tr>
    <tr>
      <td><strong>L50</strong></td>
      <td>3</td>
      <td>1</td>
      <td>Half of genome in 1 scaffold</td>
    </tr>
    <tr>
      <td><strong># contigs ≥ 50kb</strong></td>
      <td>17</td>
      <td>7</td>
      <td>Fewer but longer contigs</td>
    </tr>
    <tr>
      <td><strong># N’s per 100 kbp</strong></td>
      <td>0.00</td>
      <td>7.08</td>
      <td>Gaps introduced during scaffolding</td>
    </tr>
  </tbody>
</table>

After scaffolding, the assembly showed a clear improvement in structure. The number of contigs decreased from 45 to 37, and the largest contig grew from 4.6 Mb to almost 16 Mb. N50 also increased significantly, meaning the genome is now much more continuous. Although some gaps were introduced (seen as Ns), this is expected in scaffolding. Overall, the scaffolded assembly represents a more complete and organized version of the genome.

# Assembly masking
Before predicting genes, repetitive DNA and low-complexity regions are masked to avoid false positives during annotation. RepeatMasker was used to identify and mask these regions.

# Structural annotation

Overview
Structural annotation was performed using BRAKER with RNA-seq evidence, followed by AGAT processing. The pipeline successfully identified 2,998 protein-coding genes with high annotation quality.

Gene Prediction Summary
<table>
<tr><th>Feature</th><th>Count</th><th>Notes</th></tr>
<tr><td><strong>Protein-coding genes</strong></td><td>2,998</td><td>Total unique genes</td></tr>
<tr><td><strong>mRNA transcripts</strong></td><td>3,290</td><td>Including isoforms</td></tr>
<tr><td><strong>Alternative isoforms</strong></td><td>292</td><td>9.7% of genes have multiple isoforms</td></tr>
<tr><td><strong>Coding sequences</strong></td><td>3,290</td><td>One per transcript</td></tr>
</table>
Alternative splicing was detected in approximately 10% of genes, indicating moderate transcriptome complexity.

Gene Architecture
<table>
<tr><th>Metric</th><th>Average Value</th><th>Size Range</th></tr>
<tr><td><strong>Exons per transcript</strong></td><td>5.5</td><td>1 - multiple</td></tr>
<tr><td><strong>Introns per transcript</strong></td><td>4.5</td><td>0 - multiple</td></tr>
<tr><td><strong>Gene length</strong></td><td>2,651 bp</td><td>201 - 46,293 bp</td></tr>
<tr><td><strong>CDS length</strong></td><td>1,114 bp</td><td>Variable</td></tr>
<tr><td><strong>Exon length</strong></td><td>203 bp</td><td>Variable</td></tr>
<tr><td><strong>Intron length</strong></td><td>357 bp</td><td>48 - 17,349 bp</td></tr>
</table>
Most genes contain multiple exons (78.8%), reflecting typical eukaryotic gene complexity.

Genome Coverage
<table>
<tr><th>Feature</th><th>Total Length</th><th>Percentage</th></tr>
<tr><td><strong>Gene space</strong></td><td>7.95 Mb</td><td>100%</td></tr>
<tr><td><strong>Coding sequences</strong></td><td>3.67 Mb</td><td>46.2%</td></tr>
<tr><td><strong>Introns</strong></td><td>5.26 Mb</td><td>66.2%</td></tr>
</table>
Introns account for most of the gene space, indicating extensive post-transcriptional processing.

Quality Assessment
<table>
<tr><th>Metric</th><th>Result</th><th>Quality</th></tr>
<tr><td><strong>Start codon coverage</strong></td><td>99.9%</td><td>Excellent</td></tr>
<tr><td><strong>Stop codon coverage</strong></td><td>99.9%</td><td>Excellent</td></tr>
<tr><td><strong>Complete gene models</strong></td><td>&gt;99%</td><td>High quality</td></tr>
<tr><td><strong>Single-exon genes</strong></td><td>21.2%</td><td>Normal range</td></tr>
</table>
The annotation shows excellent quality with over 99% complete gene models and proper start/stop codon identification.


This high-quality structural annotation provides a comprehensive gene catalog suitable for functional analysis and comparative studies. The BRAKER-AGAT pipeline produced biologically realistic gene structures with excellent completeness.

# Functional annotation

Functional annotation involves assigning biological meaning to the predicted genes—such as identifying their roles, pathways, or protein families. Tools like EggNOGmapper use orthology-based methods to annotate genes with known functions from reference databases. Out of 1,754 total proteins analyzed, 92.9% received functional descriptions, indicating excellent annotation coverage. The analysis shows that 93.7% of matches have high confidence (e-value < 1e-10), demonstrating reliable homology-based annotations.

Annotation Coverage Statistics
<table>
<tr>
<th>Annotation Type</th>
<th>Count</th>
<th>Percentage</th>
<th>Description</th>
</tr>
<tr>
<td><strong>Functional Description</strong></td>
<td>1,630</td>
<td><strong>92.9%</strong></td>
<td>Proteins with functional descriptions</td>
</tr>
<tr>
<td><strong>COG Categories</strong></td>
<td>1,630</td>
<td><strong>92.9%</strong></td>
<td>Clusters of Orthologous Groups classification</td>
</tr>
<tr>
<td><strong>PFAM Domains</strong></td>
<td>1,581</td>
<td><strong>90.1%</strong></td>
<td>Protein family domain annotations</td>
</tr>
<tr>
<td><strong>KEGG Orthology</strong></td>
<td>903</td>
<td><strong>51.5%</strong></td>
<td>KEGG pathway and enzyme annotations</td>
</tr>
<tr>
<td><strong>Gene Ontology</strong></td>
<td>696</td>
<td><strong>39.7%</strong></td>
<td>GO terms for biological processes, functions, locations</td>
</tr>
<tr>
<td><strong>Enzyme Commission</strong></td>
<td>372</td>
<td><strong>21.2%</strong></td>
<td>Enzyme classification numbers</td>
</tr>
<tr>
<td><strong>CAZy Families</strong></td>
<td>46</td>
<td><strong>2.6%</strong></td>
<td>Carbohydrate-active enzymes</td>
</tr>
</table>
The annotation pipeline achieved excellent coverage for general functional descriptions (92.9%) and domain classifications (90.1%). Pathway-specific annotations showed moderate coverage with KEGG (51.5%) and GO terms (39.7%), while specialized enzyme classifications were less abundant but still substantial for EC numbers (21.2%). The low CAZy coverage (2.6%) suggests limited carbohydrate-processing capabilities in this organism.
Annotation Quality Assessment
<table>
<tr>
<th>Confidence Level</th>
<th>E-value Range</th>
<th>Count</th>
<th>Percentage</th>
</tr>
<tr>
<td><strong>High Confidence</strong></td>
<td>< 1e-10</td>
<td>1,640</td>
<td><strong>93.7%</strong></td>
</tr>
<tr>
<td><strong>Medium Confidence</strong></td>
<td>1e-10 to 1e-5</td>
<td>61</td>
<td><strong>3.5%</strong></td>
</tr>
<tr>
<td><strong>Low Confidence</strong></td>
<td>≥ 1e-5</td>
<td>50</td>
<td><strong>2.9%</strong></td>
</tr>
</table>
Quality Assessment: The overwhelming majority of annotations (93.7%) show high confidence with very low e-values, indicating strong evolutionary conservation and reliable functional predictions. Only 2.9% of annotations fall into the low confidence category, suggesting the annotation pipeline successfully identified genuine homologs.
COG Functional Categories (Top 10)
<table>
<tr>
<th>COG</th>
<th>Count</th>
<th>%</th>
<th>Functional Category</th>
</tr>
<tr>
<td><strong>S</strong></td>
<td>502</td>
<td><strong>28.6%</strong></td>
<td>Function unknown</td>
</tr>
<tr>
<td><strong>O</strong></td>
<td>163</td>
<td><strong>9.3%</strong></td>
<td>Post-translational modification, protein turnover, chaperones</td>
</tr>
<tr>
<td><strong>K</strong></td>
<td>136</td>
<td><strong>7.8%</strong></td>
<td>Transcription</td>
</tr>
<tr>
<td><strong>T</strong></td>
<td>131</td>
<td><strong>7.5%</strong></td>
<td>Signal transduction mechanisms</td>
</tr>
<tr>
<td><strong>G</strong></td>
<td>92</td>
<td><strong>5.2%</strong></td>
<td>Carbohydrate transport and metabolism</td>
</tr>
<tr>
<td><strong>L</strong></td>
<td>80</td>
<td><strong>4.6%</strong></td>
<td>Replication, recombination and repair</td>
</tr>
<tr>
<td><strong>J</strong></td>
<td>77</td>
<td><strong>4.4%</strong></td>
<td>Translation, ribosomal structure and biogenesis</td>
</tr>
<tr>
<td><strong>U</strong></td>
<td>71</td>
<td><strong>4.0%</strong></td>
<td>Intracellular trafficking, secretion, vesicular transport</td>
</tr>
<tr>
<td><strong>C</strong></td>
<td>64</td>
<td><strong>3.6%</strong></td>
<td>Energy production and conversion</td>
</tr>
<tr>
<td><strong>I</strong></td>
<td>59</td>
<td><strong>3.4%</strong></td>
<td>Lipid transport and metabolism</td>
</tr>
</table>
The COG analysis reveals that N. japonicum has a substantial proportion of proteins with unknown function (28.6%), which is typical for non-model organisms. The organism shows strong representation in protein quality control systems (9.3% in category O) and transcriptional regulation (7.8% in category K), suggesting complex regulatory mechanisms. Signal transduction pathways are also well-represented (7.5%), indicating sophisticated environmental sensing capabilities.

# Differential expression analysis

## PCA plot

![pca plot](https://github.com/user-attachments/assets/f5ab2789-1897-407e-afed-d02de83cfde4)

##  MA plot of gene expression changes under heat stress

The MA plot displays gene expression changes under heat stress. Most genes show minimal fold change (yellow), while subsets are clearly upregulated (blue) or downregulated (red). This indicates a distinct transcriptional response to heat stress, with certain genes likely playing roles in adaptation.

![Image](https://github.com/user-attachments/assets/ed5c6eb1-ed0e-4a6c-a940-a07a11184361)


## Volcano plot with significant genes

This volcano plot illustrates genes that respond significantly to heat stress, based on expression magnitude and statistical confidence. Upregulated genes appear on the right side of the plot, while downregulated genes are on the left. Genes with an absolute log2 fold change greater than 1 and a false discovery rate (FDR) below 0.1 are marked as significantly differentially expressed. The vertical position of each point reflects the significance level, with higher values corresponding to lower adjusted p-values (−log10 scale). The roughly symmetrical distribution suggests that heat stress triggers both upregulation and downregulation across the transcriptome. The top ten genes showing the strongest upregulation and downregulation are labeled for easy identification.

![Image](https://github.com/user-attachments/assets/33779d60-a623-4dd0-91c8-5f42e6761141)


## Top 10 downregulated

<img width="733" alt="Снимок экрана 2025-05-23 в 01 31 17" src="https://github.com/user-attachments/assets/228bb74e-207a-45c3-b48c-b0d59befa953" />


## Top 10 upregulated

<img width="727" alt="Снимок экрана 2025-05-23 в 01 31 43" src="https://github.com/user-attachments/assets/3d5e9595-5d2f-4f68-bf1a-0e1bb7b11a27" />

## Heat map

This heatmap shows the normalized expression profiles of the top 20 differentially expressed genes—specifically, the 10 most upregulated and 10 most downregulated—in response to heat stress.

![Image](https://github.com/user-attachments/assets/5af9b69e-8c07-4820-9c3b-05d6632b45e5)

The top 10 upregulated genes exhibit z-score values around +1.0 in heat-treated samples and -1.0 in control samples, indicating strong induction under heat stress.
Conversely, the top 10 downregulated genes show z-scores of approximately +1.0 in control samples and drop to about -1.0 in heat-treated samples, reflecting substantial repression.

Hierarchical clustering grouped all 3 control samples and all 3 heat-treated samples into distinct branches, confirming consistent gene expression patterns within treatment groups.

# Assembly with Canu (additional analysis)

Canu is a de novo whole-genome shotgun assembler optimized for long-read sequencing data. It was used as a supplementary approach to support the primary Flye assembly. Parameters were adjusted to ensure compatibility with the read quality and compute environment.

[Link to the code](https://github.com/ChubatajaMaria/genome_analysis/blob/main/code/canu.sh)
Genes at the top show higher expression in Control samples and lower in Treatment (blue in Treatment).

Genes at the bottom show higher expression in Treatment samples (red in Treatment), suggesting they are upregulated due to the treatment (likely heat stress, based on the sample labels).

# Merqury (unfinished additional analysis)

MerquryFK is a reference-free genome assembly evaluation tool that utilizes the FastK k-mer counting suite to assess assembly quality and completeness. By comparing k-mers from high-accuracy sequencing reads to those in the assembly, it estimates consensus quality (QV) and identifies potential errors. This approach provides an efficient means to validate assemblies without relying on a reference genome.

[Link to the code](https://github.com/ChubatajaMaria/genome_analysis/blob/main/code/Merqury.sh)

![Image](https://github.com/user-attachments/assets/027a469b-21a7-4a1e-8c7b-b4e2794eaf9c)

![Image](https://github.com/user-attachments/assets/16133d0e-6482-45d0-b81a-491d4001e46a)
