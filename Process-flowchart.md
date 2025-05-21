# Primary pipeline

Step | Tool | Script | Important parameter setting | Input file(s) | Input path(s) | Output file(s) | Output path(s)
-- | -- | -- | -- | -- | -- | -- | --
1 | Trimmomatic | 01_RNA_preprocessing_trimmomatic.sh | ILLUMINACLIP, SLIDINGWINDOW:4:15, MINLEN:36 | SRR4342137.1/2.fastq.gz, SRR4342139.1/2.fastq.gz | ga_data/raw_data/RNA_untrimmed | *_paired.fastq.gz, *_unpaired.fastq.gz | ga_data/trimmed_data
2 | FastQC | 01_2_fastqc_trimmed_RNA.sh | -t 2 | *.fastq.gz (trimmed) | ga_data/trimmed_data | *.html, *.zip | ga_analyses/01_preprocessing/fastqc_trim
3 | MEGAHIT | 02_genome_assembly_megahit.sh | --k-list 21,41,61,81,101, --min-contig-len 1000 | SRR4342129_1/2 & SRR4342133_1/2.paired.trimmed.fastq.gz | ga_data/raw_data/DNA_trimmed | final.contigs.fa | ga_analyses/02_assembly/full_megahit_out
4 | MetaBAT2 | 03_1_binning_metabat2.sh | -a depth.txt | final.contigs.fa, sorted BAM from SRR4342129 & SRR4342133 | ga_analyses/02_assembly, 03_binning | bin.*.fa | proj/uppmax2025-3-3/nobackup/tobia/03_binning
5 | CheckM | 04_2_bin_quality_checkm.sh | lineage_wf, --reduced_tree | bin.*.fa | 03_binning | qa_results.tsv, bin_stats_ext.pkl | 04_2_checkm
6 | GTDB-Tk | 05_2_taxonomy_gtdbtk.sh | --skip_ani_screen | top_bins.fa | 05_selected_bins/top_bins_fa | taxonomy summaries | 05_gtdbtk
7 | Prokka | 06_1_loop__prokka.sh | --cpus 4 | top_bins.fa | 05_selected_bins/top_bins_fa | *_annotation.txt, .gff, .faa etc. | 06_annotations
8 | eggNOG-mapper | 06_3_functional_eggnog.sh | --itype proteins, --cpu 4 | *.faa from Prokka | 06_annotations | *_emapper.annotations | 07_eggnog
9 | bowtie2 + featureCounts | 09_1_expression_activity.sh | -p 2, -B, -C, featureCounts -T 2 -p | SRR4342137_R1/2_paired.fastq.gz, final.contigs.fa, annotations.gtf | trimmed_data, reference, alignment | gene_counts.txt | 03_counts

# Support script

Step | Tool | Script | Important parameter setting | Input file(s) | Input path(s) | Output file(s) | Output path(s)
-- | -- | -- | -- | -- | -- | -- | --
A | FastQC | 01_3_fastqc_compare_trimmed_vs_untrimmed.sh | -t 2 | SRR4342137.1.fastq.gz, SRR4342137_R1_paired.fastq.gz | raw_data/RNA_untrimmed, trimmed_data | fastqc_summary_comparison.tsv | 01_preprocessing/fastqc_compare
B | summary script | 03_2_bin_summary.sh | grep, awk | bin.*.fa | 03_binning | bin_summary.tsv | same
C | CheckM | 04_2_bin_quality_checkm_old.sh | old version of CheckM | bin.*.fa | 03_binning | qa_results.tsv | 04_2_checkm
D | awk script | 05_1_select_top_bins.sh | awk filters completeness ≥70, contamination ≤10 | checkm_bin_summary.tsv | 04_quality_control | top_bins.tsv | 05_selected_bins
E | bash loop | 06_2_summarize_prokka.sh | grep fields in annotation.txt | *_annotation.txt | 06_annotations | prokka_summary.tsv | same
F | Python | eggnog_summaries.py | counts COG/KEGG/GO | *.annotations | 07_eggnog | cog_counts.tsv, kegg_counts.tsv, go_counts.tsv | 07_eggnog/summaries
G | R | 06_5_plot_functional_heatmaps_top20.R | seaborn heatmaps | *_counts.tsv | 07_eggnog/summaries | *.png | same
H | bash utility | count_reads.sh | zcat + wc | *.fastq.gz | various | Number of reads (printed to stdout) | —

``` mermaid
flowchart TD

%% Define nodes for each step
A1[01_RNA_preprocessing_trimmomatic.sh<br>Trimmomatic] --> A2[01_2_fastqc_trimmed_RNA.sh<br>FastQC trimmed]
A1 -->|Trimmed FASTQ| D1[ga_data/trimmed_data]
B1[01_3_fastqc_compare_trimmed_vs_untrimmed.sh<br>FastQC compare] --> D2[fastqc_summary_comparison.tsv]

C1[02_genome_assembly_megahit.sh<br>MEGAHIT] -->|final.contigs.fa| D3[ga_analyses/02_assembly/full_megahit_out]
D3 --> E1[03_1_binning_metabat2.sh<br>MetaBAT2]

E1 --> F1[04_2_bin_quality_checkm.sh<br>CheckM]
F1 --> G1[05_1_select_top_bins.sh<br>awk script]

G1 --> H1[05_2_taxonomy_gtdbtk.sh<br>GTDB-Tk]
G1 --> I1[06_1_loop__prokka.sh<br>Prokka]
I1 --> J1[06_2_summarize_prokka.sh<br>Summary script]

J1 --> K1[06_3_functional_eggnog.sh<br>eggNOG-mapper]
K1 --> L1[06_4_eggnog_summary.sh<br>Python script]
L1 --> M1[06_5_plot_functional_heatmaps_top20.R<br>R heatmaps]

G1 -->|top bins FASTA| N1[Expression: 09_1_expression_activity.sh<br>Bowtie2 + featureCounts]
N1 -->|GTF from Prokka| O1[09_2_count_all_bins_featureCounts.sh]

%% Optional / extra analysis nodes
subgraph Extras
    B1
    P1[03_2_bin_summary.sh<br>bash summary]
    Q1[04_2_bin_quality_checkm_old.sh]
    R1[06_5_plot_functional_heatmaps_top20.R]
    S1[09_3_extract_ko_identifiers.sh]
    T1[eggnog_summaries.py]
    U1[count_reads.sh]
end

%% Edges for data dependencies
A1 --> B1
D3 --> E1
E1 --> F1
F1 --> G1
G1 --> I1
I1 --> K1
K1 --> S1
S1 --> R1

```