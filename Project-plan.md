# Project Plan for Paper 3: Metabolic Roles of Bacterioplankton in the Gulf of Mexico Dead Zone

#### Summary

Marine "dead zones" is a phenomenon where aquatic ecosystems suffer from severely reduced oxygen levels. This paper investigates microbial communities in the Northern Gulf of Mexico’s dead zone with the aim to understand their metabolic pathways. A combination of metagenomic and metatranscriptomic approaches was used to reconstruct genomes from multiple bacterioplankton lineages. The study demonstrates that even in low-oxygen conditions, these bacterioplankton lineages remain metabolically active, and contributes to the region’s nitrogen, sulfur, and carbon cycles. 

#### Project Goal

The aim of this project is to explore the metabolic roles and activity of uncultivated bacterioplankton in low-oxygen marine environments, which includes:

- Assemble metagenomic data.
- Identify and classify microbial genomes.
- Analyze the expression of key metabolic genes in different bins.
- Investigate functional differences across microbial taxa and regions.

The analysis will be performed on a trimmed subset of the data used in the paper, effectively (hopefully) recreating the results of Thrash et al.


#### Analyses and Software Workflow

|**Analysis**|**Input data**|**Output data**|**Type**|**Software**|**Runtime**|
|---|---|---|---|---|---|
|**1. Reads Preprocessing (QC, trimming)**|Raw Illumina reads (.fastq.gz)|Cleaned/trimmed reads (.fastq.gz)|DNA or RNA short reads|FastQC, Trimmomatic (or Fastp)|~15–30 min/sample|
|**2. Metagenome Assembly**|Trimmed DNA reads (.fastq.gz)|Assembled contigs (.fa / .fasta)|DNA (metagenome)|Megahit (or metaSPAdes)|~6 h (depending on data)|
|**3. Binning**|Contigs (.fa), coverage info (.bam + .txt)|Bins (one .fa file per bin)|DNA (assembled contigs)|MetaBAT (or MaxBin)|~30 min–1 h|
|**4. Quality Check of Assembly & Bins**|Assembly (.fa), bins (.fa)|Reports on quality (.txt/.html), completeness/contamination values|DNA assemblies/bins|QUAST (for assembly), CheckM (for bins)|~2–3 h total|
|**5. Basic Phylogenetic Placement**|Bins (.fa)|Taxonomic classification (.txt/.tsv)|DNA bins|GTDB-Tk (or BLAST searches vs. reference)|~45 min–1.5 h|
|**6. Functional Annotation**|Bins or contigs (.fa), optional reference DB|Annotated genes (GFF/GBK), protein files (.faa), functional data (GO/KEGG)|DNA bins/assemblies|Prokka (structural), eggNOG-mapper (functional)|~1–2 h (varies)|
|**7. Analysis of Activity (Expression level)**|RNA reads (.fastq.gz) + assembly/bins (.fa)|Mapped reads (.bam), counts table (.txt/.tsv)|RNA (metatranscriptome)|BWA/Bowtie2 + HTSeq or featureCounts|4–6 h (mapping + counts)|
|**8. Abundance of Organisms/Bins**|DNA reads + bins (contigs .fa)|Coverage table per bin (.tsv/.txt)|DNA short reads, bins|CoverM, jgi_summarize_bam_contig_depths, or similar|~1 h (varies)|
|**9. Metabolic Pathway Reconstruction for chosen bins**|Annotated bins (.gff/.faa), reference pathway DB (e.g. KEGG)|Lists of pathways/reactions (.tsv, .xlsx) / diagrams|DNA bins + annotation|eggNOG-mapper (KEGG), other pathway tools (e.g., KAAS)|~1–2 h (varies)|


![Project_plan_flowchart drawio](https://github.com/user-attachments/assets/d13d507e-fcae-4076-8569-7146de9a1b3e)



#### Timeline

The plan is to attend every allocated laboration time in the schedule, both the optional and the mandatory. I will use these dates as personal deadlines.

- **April 3:** Project Plan completed
- **April 7–10:** Preprocessing + Metagenome assembly
- **April 22:** Binning + bin quality check
- **April 25–28:** Annotation + comparative bin analysis
- **May 2–14:** RNA mapping, expression quantification
- **May 20:** Final analyses (e.g. pathway comparison, visualizations)
- **May 23:** Wiki & code finalization
- **May 28:** Presentation


#### Data Organization

The project data will be stored on my personal Github. Metadata will be organized in a .csv file.

``` css
genome_analyses/
├── ga_analyses
│   ├── 01_preprocessing
│   │   ├── fastqc_compare
│   │   └── fastqc_trim
│   ├── 02_alignment
│   ├── 02_assembly
│   │   └── full_megahit_out
│   │       └── intermediate_contigs
│   ├── 03_counts
│   ├── 04_quality_control
│   ├── 05_selected_bins
│   │   ├── gtdbtk_out
│   │   └── top_bins_fa
│   ├── 06_annotations
│   │   ├── bin_15_prokka
│   │   ├── bin_16_prokka
│   │   ├── bin_20_prokka
│   │   ├── bin_26_prokka
│   │   ├── bin_27_prokka
│   │   ├── bin_32_prokka
│   │   ├── bin_33_prokka
│   │   ├── bin_36_prokka
│   │   ├── bin_37_prokka
│   │   ├── bin_39_prokka
│   │   ├── bin_3_prokka
│   │   ├── bin_41_prokka
│   │   ├── bin_42_prokka
│   │   ├── bin_46_prokka
│   │   ├── bin_47_prokka
│   │   ├── bin_49_prokka
│   │   ├── bin_4_prokka
│   │   ├── bin_50_prokka
│   │   ├── bin_57_prokka
│   │   ├── bin_62_prokka
│   │   ├── bin_65_prokka
│   │   ├── bin_6_prokka
│   │   └── bin_80_prokka
│   └── 07_eggnog
│       ├── bin_15_eggnog
│       ├── bin_16_eggnog
│       ├── bin_20_eggnog
│       ├── bin_26_eggnog
│       ├── bin_27_eggnog
│       ├── bin_32_eggnog
│       ├── bin_33_eggnog
│       ├── bin_36_eggnog
│       ├── bin_37_eggnog
│       ├── bin_39_eggnog
│       ├── bin_3_eggnog
│       ├── bin_41_eggnog
│       ├── bin_42_eggnog
│       ├── bin_46_eggnog
│       ├── bin_47_eggnog
│       ├── bin_49_eggnog
│       ├── bin_4_eggnog
│       ├── bin_50_eggnog
│       ├── bin_57_eggnog
│       ├── bin_62_eggnog
│       ├── bin_65_eggnog
│       ├── bin_6_eggnog
│       ├── bin_80_eggnog
│       └── summaries
│           └── kegg_mapper_format
├── ga_code
│   └── ga_slurm_logs
└── ga_data
    ├── raw_data
    │   ├── DNA_trimmed
    │   └── RNA_untrimmed
    ├── reference
    │   └── index
    └── trimmed_data
```