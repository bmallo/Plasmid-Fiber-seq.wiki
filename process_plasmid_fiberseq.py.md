# Plasmid Fiber-seq BAM Processor

A streamlined pipeline for processing Fiber-seq BAM files containing plasmid and genomic reads. Filters reads by m6A methylation, separates by chromosome, applies plasmid-specific quality filters, and adds nucleosome count tags.

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Modes](#usage-modes)
  - [Standalone Mode](#standalone-mode)
  - [Parallel Mode with Snakemake](#parallel-mode-with-snakemake)
- [Command Reference](#command-reference)
- [Output Files](#output-files)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Overview

The pipeline consists of two scripts:

| Script | Purpose |
|--------|---------|
| `plasmid_processor_v2.py` | Main processing script - filters reads, adds tags, generates BAMs |
| `merge_plasmid_stats.py` | Merges statistics from parallel runs, generates combined reports |

### What it does

1. **Filters reads** by m6A methylation percentage (configurable thresholds)
2. **Separates reads** into genomic vs plasmid chromosomes
3. **Applies plasmid-specific filters**: length tolerance and alignment completeness
4. **Adds BAM tags**: `nc` (nucleosome count) and `bn` (basepairs per nucleosome)
5. **Generates QC plots**: read counts, nucleosome distributions, methylation histograms
6. **Produces a filtering report** with detailed statistics

---

## Installation

### Conda Environment

Create a conda environment with all required dependencies:

```bash
# Create environment
conda create -n plasmid_fiberseq python=3.10

# Activate
conda activate plasmid_fiberseq

# Install dependencies
conda install -c conda-forge -c bioconda \
    pysam \
    matplotlib \
    seaborn \
    tqdm \
    samtools

# Install pyft (Python bindings for fibertools-rs)
pip install pyft

# For parallel processing (optional but recommended)
conda install -c bioconda -c conda-forge snakemake
```

### Verify Installation

```bash
# Check all dependencies
python -c "import pysam, pyft, matplotlib, seaborn, tqdm; print('All packages OK')"
samtools --version | head -1
snakemake --version  # If using parallel mode
```

### Required Files

- `plasmid_processor_v2.py` - Main processing script
- `merge_plasmid_stats.py` - Stats merging script (for parallel mode)

---

## Quick Start

### Basic Usage

```bash
# Process a BAM file (reference auto-detected from BAM header)
python plasmid_processor_v2.py input.bam

# Specify reference FASTA explicitly
python plasmid_processor_v2.py input.bam --fasta reference.fa

# Custom output location
python plasmid_processor_v2.py input.bam --output_folder results/my_sample
```

### View Help

```bash
python plasmid_processor_v2.py --help
```

---

## Usage Modes

### Standalone Mode

Process all chromosomes in a single run. Best for small datasets or initial testing.

```bash
python plasmid_processor_v2.py input.bam \
    --fasta reference.fa \
    --output_folder results/ \
    --sample_name my_sample \
    --genomic_methylation_range 0.1 1.0 \
    --plasmid_methylation_range 0.1 1.0
```

**Output structure:**
```
results/
├── genomic/
│   └── chr1/
│       └── chr1_my_sample.bam
├── plasmid/
│   └── pEF-GFP/
│       └── pEF-GFP_my_sample.bam
├── figures/
│   ├── my_sample_qc_dashboard.png
│   ├── my_sample_read_counts_by_chromosome.png
│   └── my_sample_methylation_distribution.png
└── report/
    └── my_sample_filtering_report.txt
```

### Parallel Mode with Snakemake

Process each chromosome independently for significant speedup on large datasets.

#### Directory Structure

```
project/
├── Snakefile
├── config/
│   └── config.yaml
├── scripts/
│   ├── plasmid_processor_v2.py
│   └── merge_plasmid_stats.py
├── input/
│   ├── sample1.bam
│   └── sample1.bam.bai
└── results/          # Created by pipeline
```

#### Config File (config/config.yaml)

```yaml
# Samples to process (BAM files in input/ without .bam extension)
samples:
  - sample1

# Reference FASTA
reference_fasta: "/path/to/reference.fa"

# Chromosomes to process in parallel
plasmids:
  - "pEF-GFP"
  - "pUC19"

# Optional: genomic chromosomes (if needed)
genomic_chromosomes: []

# Filtering parameters
genomic_methylation_range: [0.1, 1.0]
plasmid_methylation_range: [0.1, 1.0]
length_range: [50, 50]
exact_alignment: 1
skip_methylation: false
```

#### Snakefile

```python
configfile: "config/config.yaml"

SAMPLES = config["samples"]
CHROMOSOMES = config["plasmids"] + config.get("genomic_chromosomes", [])

rule all:
    input:
        expand("results/{sample}/report/{sample}_filtering_report.txt", sample=SAMPLES)

rule process_chromosome:
    input:
        bam = "input/{sample}.bam",
        bai = "input/{sample}.bam.bai"
    output:
        bam = "results/{sample}/by_chrom/{chrom}/{chrom}_{sample}.bam",
        stats = "results/{sample}/by_chrom/{chrom}/{chrom}_stats.json"
    params:
        outdir = "results/{sample}/by_chrom/{chrom}",
        ref = config["reference_fasta"]
    shell:
        """
        python scripts/plasmid_processor_v2.py {input.bam} \
            --fasta {params.ref} \
            --chromosome {wildcards.chrom} \
            --output_folder {params.outdir} \
            --sample_name {wildcards.sample} \
            --stats_json {output.stats}
        """

rule merge_stats:
    input:
        stats = expand("results/{{sample}}/by_chrom/{chrom}/{chrom}_stats.json", 
                      chrom=CHROMOSOMES)
    output:
        report = "results/{sample}/report/{sample}_filtering_report.txt"
    params:
        outdir = "results/{sample}",
        ref = config["reference_fasta"]
    shell:
        """
        python scripts/merge_plasmid_stats.py {input.stats} \
            --output_folder {params.outdir} \
            --sample_name {wildcards.sample} \
            --fasta {params.ref}
        """
```

#### Running the Pipeline

```bash
# Dry run - see what will execute
snakemake -n

# Run locally with 4 parallel jobs
snakemake --cores 4

# Run on SLURM cluster
snakemake --profile slurm --jobs 50

# Rerun failed jobs
snakemake --cores 4 --rerun-incomplete
```

#### Identify Chromosomes in Your BAM

```bash
# List chromosomes with read counts
samtools idxstats input.bam | awk '$3 > 0 {print $1, $3, "reads"}'
```

---

## Command Reference

### plasmid_processor_v2.py

```
usage: plasmid_processor_v2.py [-h] [--fasta FILE] [--output_folder DIR]
                               [--sample_name NAME] [--chromosome CHROM]
                               [--stats_json FILE] [--skip_plots] [--skip_report]
                               [--genomic_methylation_range MIN MAX]
                               [--plasmid_methylation_range MIN MAX]
                               [--length_range LOWER UPPER]
                               [--exact_alignment {0,1}]
                               [--skip_methylation] [--threads N] [--verbose]
                               input_bam
```

| Argument | Description | Default |
|----------|-------------|---------|
| `input_bam` | Input BAM file (required) | - |
| `--fasta` | Reference FASTA file | Auto-detect from BAM |
| `--output_folder` | Output directory | `./processed_bams` |
| `--sample_name` | Sample name for output files | BAM filename |
| `--chromosome` | Process only this chromosome (parallel mode) | All |
| `--stats_json` | Output stats to JSON (parallel mode) | None |
| `--skip_plots` | Skip QC plot generation | False |
| `--skip_report` | Skip report generation | False |
| `--genomic_methylation_range` | Min/max methylation for genomic reads | 0.1 1.0 |
| `--plasmid_methylation_range` | Min/max methylation for plasmid reads | 0.1 1.0 |
| `--length_range` | Length tolerance (bp) for plasmid reads | 50 50 |
| `--exact_alignment` | Require full plasmid alignment (0/1) | 1 |
| `--skip_methylation` | Disable methylation filtering | False |
| `--threads` | Threads for BAM indexing | 1 |
| `--verbose` | Enable debug logging | False |

### merge_plasmid_stats.py

```
usage: merge_plasmid_stats.py [-h] --output_folder DIR --sample_name NAME
                              [--fasta FILE] [--verbose]
                              stats_files [stats_files ...]
```

| Argument | Description |
|----------|-------------|
| `stats_files` | JSON stats files to merge |
| `--output_folder` | Output directory for merged results |
| `--sample_name` | Sample name for output files |
| `--fasta` | Reference FASTA (for chromosome lengths) |

---

## Output Files

### BAM Files

Per-chromosome BAM files with added tags:
- `nc` (integer): Nucleosome count on the read
- `bn` (float): Basepairs per nucleosome

### QC Plots

| File | Description |
|------|-------------|
| `*_qc_dashboard.png` | Combined summary with multiple panels |
| `*_read_counts_by_chromosome.png` | Bar plot of reads per chromosome |
| `*_methylation_distribution.png` | Histogram of methylation percentages |
| `*_{chrom}_nucleosome_distribution.png` | Per-chromosome nucleosome histograms |

### Report

Text file containing:
- Run parameters and configuration
- Input/output read counts
- Filtering statistics (pass/fail by filter type)
- Per-chromosome breakdown

### Stats JSON (parallel mode)

JSON file containing all statistics, used for merging parallel runs.

---

## Configuration

### Methylation Filtering

Reads are filtered based on m6A methylation percentage (m6A count / A+T count):

```bash
# Keep reads with 10-100% methylation (default)
--genomic_methylation_range 0.1 1.0
--plasmid_methylation_range 0.1 1.0

# More stringent: 30-80% for plasmids
--plasmid_methylation_range 0.3 0.8

# Disable methylation filtering
--skip_methylation
```

### Plasmid Length Filtering

Plasmid reads must be within a tolerance of the reference length:

```bash
# Allow ±50bp from reference length (default)
--length_range 50 50

# Stricter: ±20bp
--length_range 20 20

# Looser: -100bp to +200bp
--length_range 100 200
```

### Exact Alignment

Require plasmid reads to span the entire reference (start at 0, end at reference length):

```bash
# Require exact alignment (default)
--exact_alignment 1

# Allow partial alignments
--exact_alignment 0
```

---

## Troubleshooting

### "pyft not found"

```bash
pip install pyft
```

If that fails, you may need Rust installed:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
pip install pyft
```

### "Reference not found in BAM header"

Specify the reference explicitly:
```bash
python plasmid_processor_v2.py input.bam --fasta /path/to/reference.fa
```

### "Chromosome X not found in reference"

Check available chromosomes:
```bash
samtools idxstats input.bam | cut -f1
```

Ensure the chromosome name in `--chromosome` matches exactly.

### Snakemake "MissingInputException"

Ensure BAM index exists:
```bash
samtools index input/sample.bam
```

### Memory errors

For large BAMs, increase available memory or process fewer chromosomes in parallel:
```bash
snakemake --cores 2 --resources mem_mb=16000
```

---

## Citation

If you use this pipeline, please cite the Stergachis Lab and the fibertools-rs project.

## License

MIT License

## Contact

Stergachis Lab, University of Washington
