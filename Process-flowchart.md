# Primary pipeline

|Step|Tool|Script|Important parameter setting|Input file(s)|Input path(s)|Output file(s)|Output path(s)|
|---|---|---|---|---|---|---|---|
|1|Trimmomatic|01_RNA_preprocessing_trimmomatic.sh|ILLUMINACLIP, SLIDINGWINDOW:4:15, MINLEN:36|SRR4342137.1/2.fastq.gz, SRR4342139.1/2.fastq.gz|`ga_data/raw_data/RNA_untrimmed`|*_paired.fastq.gz, *_unpaired.fastq.gz|`ga_data/trimmed_data`|
|2|FastQC|01_2_fastqc_trimmed_RNA.sh|-t 2|*.fastq.gz (trimmed)|`ga_data/trimmed_data`|*.html, *.zip|`ga_analyses/01_preprocessing/fastqc_trim`|
|3|MEGAHIT|02_genome_assembly_megahit.sh|--k-list 21,41,61,81,101, --min-contig-len 1000|SRR4342129_1/2 & SRR4342133_1/2.paired.trimmed.fastq.gz|`ga_data/raw_data/DNA_trimmed`|final.contigs.fa|`ga_analyses/02_assembly/full_megahit_out`|
|4|MetaBAT2|03_1_binning_metabat2.sh|-a depth.txt|final.contigs.fa, sorted BAM from SRR4342129 & SRR4342133|`ga_analyses/02_assembly`, `03_binning`|bin.*.fa|`proj/uppmax2025-3-3/nobackup/tobia/03_binning`|
|5|CheckM|**04_2_bin_quality_checkm.sh**|--reduced_tree, lineage_wf, qa|bin.*.fa|`03_binning`|bin_stats_ext.pkl, qa_results.tsv|`04_2_checkm`|
|6|GTDB-Tk|05_2_taxonomy_gtdbtk.sh|--skip_ani_screen|top_bins.fa|`05_selected_bins/top_bins_fa`|taxonomy summaries|`05_gtdbtk`|
|7|Prokka|06_1_loop__prokka.sh|--cpus 4|top_bins.fa|`05_selected_bins/top_bins_fa`|*_annotation.txt, .gff, .faa etc.|`06_annotations`|
|8|eggNOG-mapper|06_3_functional_eggnog.sh|--itype proteins, --cpu 4|*.faa from Prokka|`06_annotations`|*_emapper.annotations|`07_eggnog`|
|9|Bowtie2 + featureCounts|09_1_expression_activity.sh|-p 2, -B, -C, featureCounts -T 2 -p|SRR4342137_R1/2_paired.fastq.gz, final.contigs.fa, annotations.gtf|`trimmed_data`, `reference`, `alignment`|gene_counts.txt|`03_counts`|


# Support script

|Step|Tool|Script|Important parameter setting|Input file(s)|Input path(s)|Output file(s)|Output path(s)|
|---|---|---|---|---|---|---|---|
|A|FastQC|01_3_fastqc_compare_trimmed_vs_untrimmed.sh|-t 2|SRR4342137.1.fastq.gz, SRR4342137_R1_paired.fastq.gz|`raw_data/RNA_untrimmed`, `trimmed_data`|fastqc_summary_comparison.tsv|`01_preprocessing/fastqc_compare`|
|B|Summary|03_2_bin_summary.sh|grep, awk|bin.*.fa|`03_binning`|bin_summary.tsv|same|
|C|Bin filter|05_1_select_top_bins.sh|awk filters completeness ≥70, contamination ≤10|checkm_bin_summary.tsv|`04_quality_control`|top_bins.tsv|`05_selected_bins`|
|D|Prokka summary|06_2_summarize_prokka.sh|extract CDS/tRNA/bases info|*_annotation.txt|`06_annotations`|prokka_summary.tsv|same|
|E|KEGG/GO/COG|06_4_eggnog_summary.sh / eggnog_summaries.py|parse columns in .annotations|*_emapper.annotations|`07_eggnog`|cog_counts.tsv, kegg_counts.tsv, go_counts.tsv|`07_eggnog/summaries`|
|F|Heatmaps|06_5_plot_functional_heatmaps_top20.R|R plots top 20 functions|*_counts.tsv|`07_eggnog/summaries`|*.png|same|
|G|Utility|count_reads.sh|zcat + wc|*.fastq.gz|various|Number of reads (stdout)|—|
|H|**Metabolic pathway summary (missing)**|—|—|*_emapper.annotations (KEGG)|`07_eggnog`|— (e.g. KEGG modules, diagrams)|-|
|I|**Abundance per bin (optional)**|jgi_summarize_bam_contig_depths (inline in MetaBAT script)|—|mapped.sorted.bam|`03_binning`|depth.txt|`03_binning`|
|J|**Expression to bins mapping (optional)**|—|—|gene_counts.txt + bin-contig map|`03_counts`, `03_binning`|—|Not automated|


# Process flowchart

``` mermaid
flowchart TD
  A1[Trimmomatic\n01_RNA_preprocessing_trimmomatic.sh] --> A2[FastQC\n01_2_fastqc_trimmed_RNA.sh]
  A2 --> A3[FastQC Compare\n01_3_fastqc_compare_trimmed_vs_untrimmed.sh]

  B1[MEGAHIT\n02_genome_assembly_megahit.sh] --> C1[MetaBAT2\n03_1_binning_metabat2.sh]
  C1 --> D1[CheckM\n04_2_bin_quality_checkm.sh]
  D1 --> D2[Select Top Bins\n05_1_select_top_bins.sh]
  D2 --> E1[GTDB-Tk\n05_2_taxonomy_gtdbtk.sh]

  D2 --> F1[Prokka\n06_1_loop__prokka.sh]
  F1 --> F2[Prokka Summary\n06_2_summarize_prokka.sh]
  F1 --> G1[eggNOG-mapper\n06_3_functional_eggnog.sh]
  G1 --> G2[eggNOG Summary\n06_4_eggnog_summary.sh]
  G2 --> G3[Plot Heatmaps\n06_5_plot_functional_heatmaps_top20.R]
  G1 --> G4[KEGG Mapper Format\n09_3_extract_ko_identifiers.sh]

  A1 --> H1[Expression Analysis\n09_1_expression_activity.sh]
  F1 --> H1
  B1 --> H1
  H1 --> H2[Count all bins\n09_2_count_all_bins_featureCounts.sh]

  C1 --> I1[Bin Summary\n03_2_bin_summary.sh]
  A1 --> J1[Read Count Utility\ncount_reads.sh]

```