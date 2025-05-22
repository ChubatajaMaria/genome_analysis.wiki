# Preprocessing

## FastQC Analysis of Raw Illumina Reads

> ### Per base sequence quality

The per-base sequence quality for both R1 and R2 reads is consistently high and reliable, with the majority of positions scoring above Q30. A gradual quality drop is observed toward the end of the reads, particularly in R2, but most values remain above Q20, which is still within acceptable limits for most analyses. This decline is typical of Illumina sequencing due to signal decay and phasing issues in later cycles. 

![R1](https://github.com/user-attachments/assets/80ad9340-a964-4831-ba23-53d829177b5b)
![R2](https://github.com/user-attachments/assets/27d04e16-23a2-4424-aa9d-2316aabe0f14)

> ### Per sequence quality scores

![R1](https://github.com/user-attachments/assets/b98593f4-7690-4fb0-b2dd-cc5516827d34)

![R2](https://github.com/user-attachments/assets/4afcd5c9-2f58-44ad-aabe-1221355d1d6c)

> ### Per base sequence content
![R1](https://github.com/user-attachments/assets/2675f6c4-380e-477e-b40b-4c6d88d307b3)
![R2](https://github.com/user-attachments/assets/9e6f0f9e-94f5-4b3a-87c4-8f68e190b227)

> ### Per sequence GC content
![R1](https://github.com/user-attachments/assets/93d339d4-6df6-405d-9506-16b862fe0677)

![R2](https://github.com/user-attachments/assets/ab24a15d-f1db-40e1-aafe-83c5b6b6dbbe)

> ### FDVDFBVDGBFGFG

![R1](https://github.com/user-attachments/assets/8364c455-21e5-4ce2-b077-ddb939decc41)

![R2](https://github.com/user-attachments/assets/1732d5e4-7673-4a66-ad9a-df24f0b889c3)

> ### Sequence length distribution 
![R1](https://github.com/user-attachments/assets/dc986427-8852-4b4d-b267-61b4b4123470)
![IR2](https://github.com/user-attachments/assets/6e620056-75f6-4212-8f79-5eee20fff889)

## Trimming

For trimming we used trimmomatic with parameters below.

**HEADCROP:15**: Trims the first 15 bases from the start of each read to remove low-quality or biased bases.

**MINLEN:136**: Discards any reads shorter than 136 bases after trimming, ensuring only long, high-quality reads are kept.



# Raw genome assembly


# Assembly polishing

# Assembly scaffolding (additional analysis)

# Assembly masking

# Structural annotation

# Functional annotation

# Differential expression analysis

# Merqury (additional analysis)