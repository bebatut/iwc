# AMR gene detection workflow for assembled bacterial genomes

This workflow detects antimicrobial resistance (AMR) and virulence genes from a bacterial genome assembly. It runs StarAMR, AMRFinderPlus, and ABRicate, summarizes and normalizes selected AMR results, and aggregates reports in a MultiQC HTML report and ToolDistillator JSON outputs.

## Inputs and parameters

- **Input sequence fasta:** one assembled genome in FASTA format.
- **StarAMR database:** select the database configuration for ResFinder, PointFinder, and PlasmidFinder searches.
- **Species for point mutation analysis using PointFinder:** select the species supported by the selected PointFinder database.
- **Taxonomy group point mutation:** select the AMRFinderPlus taxonomy group for point-mutation analysis.
- **AMR genes detection database:** select the AMRFinderPlus database configuration for AMR gene detection.
- **Virulence genes detection database:** select the ABRicate database used for virulence gene detection.

The database and species parameters are required. Choose values compatible with the organism and the databases available in the Galaxy instance running the workflow.

## Outputs

- **StarAMR results:** ResFinder, PointFinder, and PlasmidFinder reports; MLST typing; summary and detailed summary tables; BLAST hits; settings and Excel reports.
- **AMRFinderPlus results:** AMR gene report, point-mutation report, and nucleotide sequences for detected genes.
- **ABRicate report:** tabular virulence-gene findings.
- **hAMRonized and argNorm results:** a summarized StarAMR ResFinder report and argNorm-normalized tables for the ResFinder and AMRFinderPlus results.
- **MultiQC HTML report:** an overview of the StarAMR, AMRFinderPlus, and ABRicate reports.
- **ToolDistillator JSON outputs:** individual tool results and a combined summary JSON.

## Related workflows

Use this workflow for an assembled bacterial genome in FASTA format. For paired short-read metagenomic data, use the [raw-read AMR analysis workflow](../../../microbiome/metagenomic-raw-reads-amr-analysis/README.md), which profiles metagenomic reads and predicts and normalizes ARGs.

