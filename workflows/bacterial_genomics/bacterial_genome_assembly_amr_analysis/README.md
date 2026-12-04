# Bacterial Genome Assembly and Antimicrobial Resistance Analysis

This Galaxy workflow is intended to analyze bacterial samples provided as either paired-end FASTQ reads or preassembled FASTA genomes. Select one input mode per run; do not mix reads and assemblies in the same collection.

This workflow combines several workflows that could be used independently.

## Overview

The workflow supports two modes:

1. **Paired-end reads:** quality control and trimming, taxonomy and contamination checks, de novo assembly with Shovill, and downstream assembly analyses.
2. **Preassembled genomes:** quality and taxonomy/contamination checks on supplied FASTA assemblies, followed by downstream analyses without read trimming or de novo assembly.

Downstream analyses include genome annotation, antimicrobial-resistance and virulence-gene detection, amd cgMLST allele calling. Tools and reference databases must be available on the Galaxy instance where the workflow is run.

## Inputs

| Input | Description |
| --- | --- |
| **Input mode: paired-end FASTQ reads?** | Set to **Yes** for paired-end FASTQ reads or **No** for preassembled FASTA genomes. The current default is Yes. |
| **Input samples** | Provide one collection matching the selected mode. For reads, use a `list:paired` collection; for assemblies, use a `list` collection with one FASTA per sample. Supported formats are `fastqsanger`, `fastqsanger.gz`, `fasta`, and `fasta.gz`. |
| **Kraken2/Bracken taxonomy database** | Database used for taxonomic classification and abundance estimation. |
| **Run Bakta annotation?** | Enables or skips Bakta functional annotation. |
| **Bakta database** | Database used by Bakta for genome annotation, if enabled. |
| **PlasmidFinder database** | Database used to identify plasmid replicons. |
| **AMRFinderPlus database for Bakta** | AMRFinderPlus database supplied to Bakta, if enabled. |
| **StarAMR database bundle** | Database bundle used by StarAMR. |
| **StarAMR/PointFinder species** | Species selection for StarAMR PointFinder point-mutation analysis. |
| **AMRFinderPlus taxonomic group** | Taxonomic group used for AMRFinderPlus point-mutation analysis. |
| **AMRFinderPlus database** | Database used by AMRFinderPlus for resistance-gene and point-mutation detection. |
| **ABRicate virulence database** | Database used by ABRicate for virulence-gene screening. |
| **cgMLST reference allele scheme** | Reference scheme used by CoreProfiler. |

Database identifiers may be specific to a Galaxy instance. Use values available on your server and record the database versions used.

## Workflow outline

### Paired-end FASTQ mode

1. Split paired reads from any unpaired elements and unzip the forward and reverse read collections.
2. Run read quality control, adapter trimming, taxonomy classification, and abundance estimation.
3. Assemble trimmed reads with Shovill.
4. Assess the assemblies and run cgMLST, genome annotation, and resistance/virulence analyses.

### Preassembled FASTA mode

1. Run assembly quality and taxonomy/contamination checks on the supplied FASTA collection.
2. Run genome annotation, resistance/virulence analyses, and cgMLST,  without read trimming or de novo assembly.

### Downstream analyses

- **Assembly quality control:** QUAST and CheckM2, with Kraken2/Bracken taxonomy and abundance analyses where configured.
- **Genome annotation:** ISEScan, Integron Finder, PlasmidFinder, and optional Bakta annotation.
- **Resistance and virulence screening:** StarAMR, AMRFinderPlus, and ABRicate. MultiQC summarizes selected reports.
- **cgMLST:** CoreProfiler allele calling using the selected reference allele scheme.

## Outputs

The workflow currently exposes selected outputs from its subworkflows. Availability depends on input mode and whether Bakta is enabled:

- **Read trimming report (Fastp HTML)** — paired-read mode.
- **Assembly quality reports (QUAST HTML and CheckM2 tabular)** — preassembled-genome or Shovill-assembly mode.
- **Genome annotation summary (Bakta)** — when Bakta is enabled.
- **AMR and virulence MultiQC report (HTML)**.
- **CoreProfiler allele-calling report**.

The selected assembly collection is used internally by the downstream subworkflows but is not currently exposed as a top-level workflow output. The raw-read subworkflow also generates additional reports that are not all exposed at the top level.


## Validation and release checklist

Before using this workflow for production analyses or submitting it to IWC:

1. Test paired-read mode with a small `list:paired` FASTQ collection.
2. Test preassembled-genome mode with a small `list` of FASTA assemblies.
3. Confirm that only the intended branch runs and that the selected assembly collection reaches cgMLST, annotation, and AMR analysis.
4. Add a Planemo test file named `bacterial_genome_assembly_amr_analysis-tests.yml` with tests for both input modes and assertions for key outputs.
5. Run:

   ```bash
   planemo workflow_lint bacterial_genome_assembly_amr_analysis.ga
   planemo test bacterial_genome_assembly_amr_analysis.ga
   ```

**Items to verify before release:** the `Enable paired-read path` Map parameter value step currently has two mappings for `false`; confirm that it maps `true` to `true` and `false` to `false`. The preassembled-genome QC outputs also appear to have their QUAST and CheckM2 labels assigned to the opposite output names. Correct these mappings/labels and verify both modes with tests.

## Authors and license

Created by ABRomics and contributors:

- Pierre Marin — [0000-0002-8304-138X](https://orcid.org/0000-0002-8304-138X)
- Clea Siguret — [0009-0005-6140-0379](https://orcid.org/0009-0005-6140-0379)
- Hugo Lefeuvre — [0009-0005-6834-4058](https://orcid.org/0009-0005-6834-4058)
- Bérénice Batut — [0000-0001-9852-1987](https://orcid.org/0000-0001-9852-1987)

License: **AGPL-3.0-or-later**. Ensure that this license and the included subworkflow licenses are appropriate for redistribution.
