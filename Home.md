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
The dataset used in this project originates from a published study titled “Metabolic Roles of Bacterioplankton in the Gulf of Mexico Dead Zone”. The study investigates the microbial community structure and functional potential within the hypoxic (low oxygen) zone of the Gulf of Mexico - commonly referred to as a *“dead zone”* due to the drastic depletion of oxygen which limits most higher life forms.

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




## Pipeline

### Data and Preprocessing

At the start of the project, data was accessed from a shared UPPMAX project repository containing sequencing reads from the **Thrash et al. (2017)** study. These included both metagenomic and metatranscriptomic samples.

To enable streamlined access and maintain a clean project structure, symbolic links were created to point to the original data files within a local project directory. This allowed for transparent usage of the shared data without duplicating large files.

#### Softlinked Raw Data

The directory structure for input data was organized as follows:

``` bash
ga_data/
└── raw_data
    ├── DNA_trimmed
    │   ├── SRR4342129_1.paired.trimmed.fastq.gz -> /proj/uppmax2025-3-3/Genome_Analysis/3_Thrash_2017/DNA_trimmed/...
    │   ├── SRR4342129_2.paired.trimmed.fastq.gz -> ...
    │   ├── SRR4342133_1.paired.trimmed.fastq.gz -> ...
    │   └── SRR4342133_2.paired.trimmed.fastq.gz -> ...
    └── RNA_untrimmed
        ├── SRR4342137.1.fastq.gz -> ...
        ├── SRR4342137.2.fastq.gz -> ...
        ├── SRR4342139.1.fastq.gz -> ...
        └── SRR4342139.2.fastq.gz -> ...


```

The DNA reads was already trimmed, but the RNA reads provided was not. 


#### Trimming the Transcriptome

[text]


### Assembly

**Tool Used:** `MEGAHIT`
Script: `ga_code/02_genome_assembly_megahit.sh`

- Version used: _(insert version here if known)_
- Run on UPPMAX using a Slurm script with allocated cores and memory
- Input: Two trimmed DNA read pairs
- Output: `final.contigs.fa` containing all contigs from the assembly

#### Output Location
The assembled contigs were saved in the following directory:

``` bash
ga_analyses/02_assembly/full_megahit_out/
├── checkpoints.txt
├── done
├── final.contigs.fa
├── final.contigs.fa.amb
├── final.contigs.fa.ann
├── final.contigs.fa.bwt
├── final.contigs.fa.pac
├── final.contigs.fa.sa
├── intermediate_contigs
├── log
└── options.json
```

#### Assembly Statistics
A quality overview of the assembled contigs was generated using `quast` (see Quality Control section), revealing:

- ~110,000 contigs ≥ 1kb
- Largest contig: ~288kb
- N50: ~2.9kb
- Total assembly length: ~278 Mbp






### Binning


**Tool Used:** `MetaBAT2`
Script: `ga_code/03_1_binning_metabat2.sh`

Once the metagenome assembly was complete, the next major step was to recover metagenome-assembled genomes (MAGs) by grouping contigs belonging to the same microbial genome.

We used the tool MetaBAT2, which leverages both sequence composition (e.g., tetranucleotide frequencies) and abundance information (based on read coverage across samples) to cluster contigs into bins.

**Steps**
1. Assembly aligning: `bwa mem`
2. Indexing: `samtools`
3. Coverage Profiling: `jgi_summarize_bam_contig_depths`
4. Binning: `MetaBAT2`  



#### Summary

Script: `ga_code/03_2_bin_summary.sh`

Number of contigs, Total base pairs and Length of the longest contig was summarized in `bin_summary.tsv`.


### Bin Quality Assessment

After generating bins, the next step was to assess the quality of the candidate genomes. High-quality bins should ideally be both complete and uncontaminated.

#### QUAST – Assembly Metrics
**Tool Used:** `QUAST`
Script: `ga_code/04_1_assembly_quality_quast.sh`

While not specific to bins, QUAST provided an overview of the assembly quality by reporting:
- Number of contigs above various length thresholds
- Total assembly size
- GC content
- N50 and L50 statistics

#### CheckM – MAG Completeness and Contamination
**Tool Used:** `ChackM`
Script: `ga_code/04_2_bin_quality_checkm.sh`

CheckM was the primary tool for evaluating bin quality. It uses lineage-specific single-copy marker genes to estimate:

- **Completeness** – how many expected genes are present
- **Contamination** – how many markers occur in multiple copies (indicating redundancy)
- **Strain heterogeneity** – variability in gene copies that may suggest bin chimerism

The pipeline included:

- Renaming bins to avoid issues with CheckM's dot-notation restrictions
- Running `checkm lineage_wf` with the `--reduced_tree` option
- Summarizing results with `checkm qa` into a final `.tsv` report

#### Filtering High-Quality MAGs
Based on CheckM output, bins were filtered to retain only those with:
- **≥ 70% completeness**
- **≤ 10% contamination**

This yielded a subset of 23 quality MAGs for further taxonomic classification and functional annotation.



### Selecting Top Bins

[text]




### Taxonomic Classification

[text]




## File Structure

[text]



