
# Genome Analysis Project Wiki

## Introduction

The core aim of the project is not to produce novel biological findings, but to develop and demonstrate the practical skills required to build and execute a genome-resolved metagenomics pipeline on a real-world dataset.

The analysis involves large-scale short-read DNA and RNA sequencing data that are too demanding for local computing resources. Instead, the project is conducted on UPPMAX, a high-performance computing (HPC) facility, to simulate a realistic bioinformatics research workflow.

Throughout the project, students will:
- Use command-line tools for processing and analyzing large sequencing datasets
- Learn how to write and submit batch scripts for the SLURM job scheduler
- Understand the structure of bioinformatics pipelines, including quality control, assembly, binning, and taxonomic classification
- Gain experience with real biological data from a published study

The specific dataset used comes from a real metagenomic study, and the goal is to reproduce and document the computational analysis steps from that study, rather than to generate new interpretations. The biological context of the study and its original research questions will be introduced in the next section.

## The Study

#### *Metabolic Roles of Bacterioplankton in the Gulf of Mexico Dead Zone*
The dataset used in this project originates from a published study titled *“Metabolic Roles of Bacterioplankton in the Gulf of Mexico Dead Zone”*. The study investigates the microbial community structure and functional potential within the hypoxic (low oxygen) zone of the Gulf of Mexico - commonly referred to as a *“dead zone”* due to the drastic depletion of oxygen which limits most higher life forms.

The researchers collected metagenomic and metatranscriptomic samples to explore how microbial life adapts and contributes to biogeochemical cycling in such extreme environments. Using genome-resolved metagenomics, they assembled and analyzed metagenome-assembled genomes (MAGs) to link taxonomic identity with metabolic functions.

### Study Highlights

- Samples were taken from different oxygen gradients (oxic to hypoxic zones).
- The analysis focused on both bacterial and archaeal organisms.
- Particular interest was given to metabolic pathways involved in nitrogen and sulfur cycling, carbon degradation, and anaerobic respiration.
- The study combined DNA-based and RNA-based data to connect genetic potential with actual gene expression in situ.

### Implications for the Pipeline

The goals and design of this study directly shape the steps required in our computational pipeline:
1. **Large Data Volume**: The study involves deep sequencing (both DNA and RNA), requiring extensive preprocessing and assembly steps on HPC infrastructure.
2. **Dual Data Types**: The pipeline must handle both metagenomic and metatranscriptomic data, each requiring distinct quality control approaches (e.g., rRNA removal in RNA data).
3. **Focus on MAG Recovery**: Accurate binning and quality assessment of MAGs is critical. Tools like MetaBAT, CheckM, and GTDB-Tk are used to extract, evaluate, and classify MAGs from the metagenomic assembly.
4. **Functional Annotation Goals**: Later stages of the analysis will require annotation of metabolic functions, which means the pipeline should result in high-quality, near-complete MAGs to enable pathway-level interpretations.
5. **Reproducibility**: The objective of the project is to reproduce this analysis reliably. Emphasis is placed on scripted workflows, logging, and clear directory structure, to mirror how computational biology is conducted in real research settings. Since we will be using a subset of the data used in the study, some variation is to be expected in the results.


Here is an expanded version of your **Implementation** section with deeper technical detail and contextual reasoning for each step, aligned with best practices in genome-resolved metagenomics:

---

## Implementation

``` mermaid
flowchart TD

%% Preprocessing
A1[RNA Raw Reads] --> A2[Trim RNA: 01_RNA_preprocessing_trimmomatic.sh]
A2 --> A3[Trimmed RNA Reads]
A3 --> A4[QC Trimmed RNA: 01_2_fastqc_trimmed_RNA.sh]
A1 --> A5[Compare QC: 01_3_fastqc_compare_trimmed_vs_untrimmed.sh]
A4 --> A6[FastQC Reports]

%% Assembly
B1[DNA Trimmed Reads] --> B2[Assemble: 02_genome_assembly_megahit.sh]
B2 --> B3[Contigs Output]
B3 --> B4[Assembly QC: 04_1_assembly_quality_quast.sh]
B4 --> B5[QUAST Report]

%% Binning
B3 --> C1[Map Reads: BWA + Samtools]
C1 --> C2[Mapped BAM Files]
C2 --> C3[Depth Estimation: jgi_summarize_bam_contig_depths]
C3 --> C4[Coverage File]
B3 --> C5[Binning: 03_1_binning_metabat2.sh]
C4 --> C5
C5 --> C6[Initial Bins]
C6 --> C7[Summarize Bins: 03_2_bin_summary.sh]
C7 --> C8[Bin Stats Table]

%% Bin Quality
C6 --> D1[CheckM: 04_2_bin_quality_checkm.sh]
D1 --> D2[CheckM Summary]
D2 --> D3[Filter Bins: 05_1_select_top_bins.sh]
D3 --> D4[Selected High-Quality Bins]

%% Taxonomy
D4 --> E1[Classify: 05_2_taxonomy_gtdbtk.sh]
E1 --> E2[GTDB Taxonomy Output]

%% Annotation
D4 --> F1[Annotate: 06_1_loop__prokka.sh]
F1 --> F2[Prokka Annotation Files]
F2 --> F3[Summarize: 06_2_summarize_prokka.sh]
F3 --> F4[Prokka Summary Table]

%% Functional Annotation
F2 --> G1[eggNOG Map: 06_3_functional_eggnog.sh]
G1 --> G2[eggNOG Annotations]
G2 --> G3[Summarize: 06_4_eggnog_summary.sh]
G3 --> G4[COG, KEGG, GO Tables]

%% Expression Analysis
A3 --> H1[Map RNA: 09_1_expression_activity.sh]
B3 --> H1
H1 --> H2[RNA Mapping BAM]
F2 --> H3[Count Features: 09_2_count_all_bins_featureCounts.sh]
H2 --> H3
H3 --> H4[Gene Counts per Bin]

%% Pathway Reconstruction
G2 --> I1[Extract KOs: 09_3_extract_ko_identifiers.sh]
I1 --> I2[KO Identifiers for KEGG Mapping]

```


### Reads Preprocessing (RNA)

Raw metatranscriptomic reads were processed using Trimmomatic (v0.39) to remove sequencing adapters, trim low-quality bases, and discard short reads. The paired-end reads were trimmed with the following parameters:

- `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10` — removes adapters based on the TruSeq3 Illumina adapter library with up to 2 mismatches, a palindrome clip threshold of 30, and a simple clip threshold of 10.
- `LEADING:3` and `TRAILING:3` — trims low-quality bases from the start and end of reads.
- `SLIDINGWINDOW:4:15` — performs a quality scan with a sliding window of 4 bases, cutting when the average Phred score drops below 15.
- `MINLEN:36` — discards reads shorter than 36 bp after trimming.

Quality control was performed before and after trimming using FastQC (v0.11.9) to evaluate per-base sequence quality, GC content, and adapter contamination. FastQC reports confirmed that trimming successfully improved read quality and removed adapter sequences.

### Metagenome Assembly

DNA reads were assembled using MEGAHIT (v1.2.9), an assembler optimized for large-scale metagenomic datasets. The assembly parameters used were:

- `--min-contig-len 1000` — filters out contigs shorter than 1 kb to reduce noise in downstream binning.
- `--k-list 21,41,61,81,101` — enables iterative assembly across multiple k-mer sizes to capture a broader range of genomic variation.
- `--kmin-1pass` — reduces memory usage by skipping redundant k-mer calculations.

The final output (`final.contigs.fa`) consisted of ~110,000 contigs ≥1 kb, with an N50 of ~2.9 kb and a total assembly length of ~278 Mbp. These statistics indicated sufficient contiguity for reliable binning and functional analysis.

### Binning

Contig binning was carried out using MetaBAT2 (v2.12.1), which clusters contigs into metagenome-assembled genomes (MAGs) based on sequence composition (tetranucleotide frequency) and differential coverage across samples. Input coverage profiles were generated by:

1. Indexing contigs with BWA.
2. Mapping trimmed DNA reads to contigs with `bwa mem`.
3. Sorting and indexing BAM files using Samtools.
4. Estimating coverage with `jgi_summarize_bam_contig_depths`.

The resulting depth matrix (`depth.txt`) and contig file were passed to MetaBAT2, which produced a series of `.fa` files representing candidate MAGs.

### Assembly and Bin Quality Assessment

Assembly quality was assessed using QUAST (v5.0.2), providing metrics such as:

- N50 and L50
- Total contig length
- Number of contigs >1 kb

MAG quality was evaluated with CheckM (v1.1.3) using the `lineage_wf` pipeline with `--reduced_tree` to reduce memory consumption. Custom symlinks were used to rename bin files, avoiding issues with dots in filenames. Outputs included estimates of:

- Completeness (percentage of expected single-copy marker genes found)
- Contamination (redundant marker genes)
- Strain heterogeneity

MAGs with ≥70% completeness and ≤10% contamination were selected for downstream taxonomic and functional analyses. This resulted in in 23 bins.


#### Table of High-Quality MAGs

The table shows the top 5 bins sorted by completeness.

| Bin Id | Marker lineage                   | # genomes | # markers | # marker sets | Completeness | Contamination | Strain heterogeneity | Genome size (bp) |
| ------ | -------------------------------- | --------- | --------- | ------------- | ------------ | ------------- | -------------------- | ---------------- |
| bin_62 | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 98.9         | 0             | 0                    | 1813617          |
| bin_26 | c__Gammaproteobacteria (UID4274) | 112       | 577       | 287           | 98.42        | 4.17          | 0                    | 2556926          |
| bin_50 | k__Bacteria (UID2565)            | 2921      | 142       | 87            | 97.63        | 0             | 0                    | 3696180          |
| bin_6  | k__Bacteria (UID2565)            | 2921      | 143       | 87            | 95.33        | 1.88          | 0                    | 5367871          |
| bin_27 | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 94.41        | 0             | 0                    | 2633482          |



### Phylogenetic Classification

Selected MAGs were classified using GTDB-Tk (v2.4.0) and GTDB release 207. The `classify_wf` workflow was executed with `--skip_ani_screen` to bypass time-intensive ANI checks. This step placed MAGs within a standardized microbial taxonomy using concatenated marker gene alignments and phylogenetic inference.

### Functional Annotation

Structural gene annotation was performed using Prokka (v1.14.6). For each MAG, Prokka generated:

- `.gff` — gene feature annotations
- `.faa` — protein sequences
- `.txt` — summary of genomic features (CDS, tRNA, rRNA counts)

Functional annotation of proteins was conducted using eggNOG-mapper (v2.1.9), with the following options:

- `--itype proteins` — input type set to amino acid sequences.
- `--cpu 4` — parallel processing to reduce runtime.
- Output included COG category assignments, KEGG orthologs (KOs), and Gene Ontology (GO) terms.

Summarized counts of COG, KEGG, and GO terms were generated to enable comparative analysis of MAG functions.

### Expression/Activity Analysis of Bins

Trimmed RNA-Seq reads were aligned to the MEGAHIT contigs using Bowtie2. SAM files were converted and sorted into BAM format using Samtools. Gene expression quantification was performed with featureCounts (Subread v2.0.3) using:

- `-T 2` — two threads
- `-p` — count fragments instead of reads
- `-B` — only count reads where both ends are properly aligned
- `-C` — exclude chimeric fragments
- `-a` — supplied with GTF files from Prokka
- `-t CDS -g ID` — count CDS features by gene ID

The resulting gene-level expression data was used to infer transcriptional activity of bins and link it to their functional annotations.

### Bin Abundance Analysis

Relative abundance of bins was inferred from the depth estimates generated during binning. Coverage per bin was calculated by averaging depth across all contigs in a bin. This allows for comparison of bin prevalence across samples and correlation with expression activity.

### Pathway Reconstruction

Pathway inference was performed using KEGG annotations from eggNOG-mapper outputs. Custom scripts parsed `emapper.annotations` files to extract KO terms, which were linked to metabolic pathways such as:

- Nitrogen metabolism (e.g., nitrate reduction, denitrification)
- Sulfur cycling (e.g., sulfate reduction)
- Carbon degradation (e.g., carbohydrate-active enzymes)



## Results

### Assembly Statistics

| Metric                   | Value       |
| ------------------------ | ----------- |
| Total number of bins     | 81          |
| High-quality bins        | 23          |
| Total contigs            | 109,891     |
| N50 (bp)                 | 2,937       |
| Total assembly size (bp) | 278,082,662 |
| Minimum contig length    | 1,000       |
| Maximum contig length    | 287,869     |

### Quality bins

|        | Marker lineage                   | # genomes | # markers | # marker sets | Completeness | Contamination | Strain heterogeneity | Genome size (bp) | # ambiguous bases |
| ------ | -------------------------------- | --------- | --------- | ------------- | ------------ | ------------- | -------------------- | ---------------- | ----------------- |
| bin_62 | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 98.9         | 0             | 0                    | 1813617          | 0                 |
| bin_26 | c__Gammaproteobacteria (UID4274) | 112       | 577       | 287           | 98.42        | 4.17          | 0                    | 2556926          | 0                 |
| bin_50 | k__Bacteria (UID2565)            | 2921      | 142       | 87            | 97.63        | 0             | 0                    | 3696180          | 0                 |
| bin_6  | k__Bacteria (UID2565)            | 2921      | 143       | 87            | 95.33        | 1.88          | 0                    | 5367871          | 0                 |
| bin_27 | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 94.41        | 0             | 0                    | 2633482          | 0                 |
| bin_57 | k__Bacteria (UID1453)            | 901       | 171       | 117           | 94.02        | 3.85          | 40                   | 2382425          | 0                 |
| bin_39 | k__Bacteria (UID203)             | 5449      | 104       | 58            | 93.1         | 3.92          | 100                  | 2653515          | 0                 |
| bin_49 | p__Proteobacteria (UID3880)      | 1495      | 261       | 164           | 91.87        | 9.91          | 10.53                | 2509362          | 0                 |
| bin_20 | k__Bacteria (UID3187)            | 2258      | 188       | 117           | 91.1         | 3.42          | 0                    | 2363084          | 0                 |
| bin_80 | k__Bacteria (UID1453)            | 901       | 171       | 117           | 91.03        | 3.94          | 42.86                | 1732076          | 0                 |
| bin_15 | k__Bacteria (UID3187)            | 2258      | 188       | 117           | 89.69        | 5.98          | 20                   | 2342281          | 0                 |
| bin_47 | k__Bacteria (UID203)             | 5449      | 104       | 58            | 89.66        | 9.48          | 10.53                | 2910946          | 0                 |
| bin_16 | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 86.81        | 0             | 0                    | 1560085          | 0                 |
| bin_32 | c__Gammaproteobacteria (UID4267) | 119       | 544       | 284           | 85.24        | 2.23          | 10                   | 2956285          | 0                 |
| bin_65 | k__Bacteria (UID2565)            | 2921      | 146       | 90            | 83.83        | 1.11          | 0                    | 6222696          | 0                 |
| bin_3  | p__Cyanobacteria (UID2143)       | 129       | 472       | 368           | 82.02        | 1.49          | 83.33                | 1732883          | 0                 |
| bin_36 | k__Bacteria (UID2565)            | 2921      | 142       | 87            | 81.89        | 0.57          | 0                    | 2453768          | 0                 |
| bin_41 | p__Bacteroidetes (UID2605)       | 350       | 316       | 210           | 80.78        | 0.49          | 50                   | 2531739          | 0                 |
| bin_42 | k__Bacteria (UID1453)            | 901       | 171       | 117           | 80.14        | 2.99          | 0                    | 2872303          | 0                 |
| bin_33 | k__Bacteria (UID1452)            | 924       | 151       | 101           | 78.7         | 1.98          | 50                   | 1829765          | 0                 |
| bin_37 | p__Actinobacteria (UID1454)      | 732       | 199       | 116           | 78.2         | 4.68          | 100                  | 1441570          | 0                 |
| bin_4  | p__Euryarchaeota (UID3)          | 148       | 188       | 125           | 76.03        | 0.8           | 0                    | 1803206          | 0                 |
| bin_46 | o__Actinomycetales (UID1663)     | 488       | 310       | 185           | 70.42        | 0.27          | 100                  | 1692322          | 0                 |

