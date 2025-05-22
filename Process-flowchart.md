# Tables
## Primary pipeline

| Step | Tool                    | Script                              | Important parameter setting                     | Input file(s)                                                      | Input path(s)                            | Output file(s)                         | Output path(s)                                  |
| ---- | ----------------------- | ----------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------- | -------------------------------------- | ----------------------------------------------- |
| 1    | Trimmomatic             | 01_RNA_preprocessing_trimmomatic.sh | ILLUMINACLIP, SLIDINGWINDOW:4:15, MINLEN:36     | SRR4342137.1/2.fastq.gz, SRR4342139.1/2.fastq.gz                   | `ga_data/raw_data/RNA_untrimmed`         | *_paired.fastq.gz, *_unpaired.fastq.gz | `ga_data/trimmed_data`                          |
| 2    | FastQC                  | 01_2_fastqc_trimmed_RNA.sh          | -t 2                                            | *.fastq.gz (trimmed)                                               | `ga_data/trimmed_data`                   | *.html, *.zip                          | `ga_analyses/01_preprocessing/fastqc_trim`      |
| 3    | MEGAHIT                 | 02_genome_assembly_megahit.sh       | --k-list 21,41,61,81,101, --min-contig-len 1000 | SRR4342129_1/2 & SRR4342133_1/2.paired.trimmed.fastq.gz            | `ga_data/raw_data/DNA_trimmed`           | final.contigs.fa                       | `ga_analyses/02_assembly/full_megahit_out`      |
| 4    | MetaBAT2                | 03_1_binning_metabat2.sh            | -a depth.txt                                    | final.contigs.fa, sorted BAM from SRR4342129 & SRR4342133          | `ga_analyses/02_assembly`, `03_binning`  | bin.*.fa                               | `proj/uppmax2025-3-3/nobackup/tobia/03_binning` |
| 5    | CheckM                  | 04_2_bin_quality_checkm.sh          | --reduced_tree, lineage_wf, qa                  | bin.*.fa                                                           | `03_binning`                             | bin_stats_ext.pkl, qa_results.tsv      | `04_2_checkm`                                   |
| 6    | GTDB-Tk                 | 05_2_taxonomy_gtdbtk.sh             | --skip_ani_screen                               | top_bins.fa                                                        | `05_selected_bins/top_bins_fa`           | taxonomy summaries                     | `05_gtdbtk`                                     |
| 7    | Prokka                  | 06_1_loop__prokka.sh                | --cpus 4                                        | top_bins.fa                                                        | `05_selected_bins/top_bins_fa`           | *_annotation.txt, .gff, .faa etc.      | `06_annotations`                                |
| 8    | eggNOG-mapper           | 06_3_functional_eggnog.sh           | --itype proteins, --cpu 4                       | *.faa from Prokka                                                  | `06_annotations`                         | *_emapper.annotations                  | `07_eggnog`                                     |
| 9    | Bowtie2 + featureCounts | 09_1_expression_activity.sh         | -p 2, -B, -C, featureCounts -T 2 -p             | SRR4342137_R1/2_paired.fastq.gz, final.contigs.fa, annotations.gtf | `trimmed_data`, `reference`, `alignment` | gene_counts.txt                        | `03_counts`                                     |

## Support script

|Step|Tool|Script|Important parameter setting|Input file(s)|Input path(s)|Output file(s)|Output path(s)|
|---|---|---|---|---|---|---|---|
|A|FastQC|01_3_fastqc_compare_trimmed_vs_untrimmed.sh|-t 2|SRR4342137.1.fastq.gz, SRR4342137_R1_paired.fastq.gz|`raw_data/RNA_untrimmed`, `trimmed_data`|fastqc_summary_comparison.tsv|`01_preprocessing/fastqc_compare`|
|B|Summary|03_2_bin_summary.sh|grep, awk|bin.*.fa|`03_binning`|bin_summary.tsv|same|
|C|Bin filter|05_1_select_top_bins.sh|awk filters completeness ≥70, contamination ≤10|checkm_bin_summary.tsv|`04_quality_control`|top_bins.tsv|`05_selected_bins`|
|D|Prokka summary|06_2_summarize_prokka.sh|extract CDS/tRNA/bases info|*_annotation.txt|`06_annotations`|prokka_summary.tsv|same|
|E|KEGG/GO/COG|06_4_eggnog_summary.sh / eggnog_summaries.py|parse columns in .annotations|*_emapper.annotations|`07_eggnog`|cog_counts.tsv, kegg_counts.tsv, go_counts.tsv|`07_eggnog/summaries`|
|F|Heatmaps|06_5_plot_functional_heatmaps_top20.R|R plots top 20 functions|*_counts.tsv|`07_eggnog/summaries`|*.png|same|
|G|Utility|count_reads.sh|zcat + wc|*.fastq.gz|various|Number of reads (stdout)|—|
|H|**Metabolic pathway summary (missing)**|—|—|*_emapper.annotations (KEGG)|`07_eggnog`|— (e.g. KEGG modules, diagrams)|❌ Not implemented yet|
|I|**Abundance per bin (optional)**|jgi_summarize_bam_contig_depths (inline in MetaBAT script)|—|mapped.sorted.bam|`03_binning`|depth.txt|`03_binning`|
|J|**Expression to bins mapping (optional)**|—|—|gene_counts.txt + bin-contig map|`03_counts`, `03_binning`|—|❌ Not automated|

# Flowchart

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

