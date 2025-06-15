# Plasmid Fiber-seq BAM Processing

A Python script for processing plasmid fiber-seq BAM files with methylation filtering, chromosome-based sorting, and optional sorting by nucleosome count.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Pipeline Steps](#pipeline-steps)
- [Chromosome Classification](#chromosome-classification)
- [Output Structure](#output-structure)
- [Command Line Options](#command-line-options)
- [Examples](#examples)
- [Report Format](#report-format)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)

## Overview

The plasmid_fiberseq_processing.py script is designed to analyze plasmid fiber-seq BAM files containing both genomic and plasmid DNA reads. It applies filtering based on percent m6a methylation, read length, and alignment characteristics, then sorts reads by chromosome (with each plasmid as a unique chromosome) and optionally by nucleosome count.

### Key Capabilities

- **Automatic Reference Detection**: Extracts FASTA paths from BAM headers to automatically detect plasmid reference lengths for read length filtering
- **Dual Methylation Filtering**: Optional separate thresholds for genomic vs plasmid chromosomes  
- **Automatic Chromosome Classification**: Distinguishes genomic (chr1-22, chrX/Y/M, chrEBV) from plasmid chromosomes
- **Type-Specific Filtering**: Genomic (methylation only) vs plasmid (methylation + length + alignment)
- **Comprehensive Reporting**: Detailed statistics and filtering reports
- **Nucleosome Analysis**: Optional BAM files sorted by nucleosome count per chromosome

## Features

- **🧬 Methylation Filtering**: Separate m6A methylation ranges for plasmid and genomic reads
- **📊 Flexible Chromosome Handling**: Supports various naming conventions and custom classifications
- **🔧 Adaptive Filtering**: Different rules for genomic vs plasmid reads (eg. no length limit for genomic reads)
- **📈 Complete Analysis**: Nucleosome sorting, visualization plots, and detailed statistics
- **🗂️ Organized Output**: Hierarchical structure with automatic indexing and reports

## Installation

### Prerequisites

**Required Python packages:**
- pyft
- pysam
- matplotlib
- seaborn
- tqdm

**Additional Requirements:**
- samtools

## Quick Start

### Basic Usage

```bash
# Process BAM file with default settings
python plasmid_fiberseq_processing.py input.bam

# With custom methylation ranges
python plasmid_fiberseq_processing.py input.bam \
    --genomic_methylation_range 0.0 1.0 \
    --plasmid_methylation_range 0.1 1.0

# Full pipeline with nucleosome count sorting
python plasmid_fiberseq_processing.py input.bam \
    --genomic_methylation_range 0.0 1.0 \
    --plasmid_methylation_range 0.1 1.0 \
    --sort_by_nucleosomes \
    --verbose
```

## Usage

### Command Syntax

```bash
python plasmid_fiberseq_processing.py INPUT_BAM [OPTIONS]
```

### Required Arguments

- `INPUT_BAM`: Path to the input fiber-seq BAM file

### Reference Input Options (Choose One)

The reference is used to obtain chromosome lengths for plasmid read length filtering:

1. **Automatic Detection (Default)**: Extracts reference from BAM header
2. **Specify FASTA file**: `--fasta reference.fasta`
3. **Manual dictionary**: `--reference_dict '{"chr1": 248956422, "pUC19": 2686}'`

## Pipeline Steps

### Step 1: Methylation Filtering (Optional)

Filters reads based on m6A methylation percentage:

- **Genomic chromosomes**: Uses `--genomic_methylation_range`
- **Plasmid chromosomes**: Uses `--plasmid_methylation_range`
- **Same cutoff for genomic and plasmid chromosomes**: Uses `--methylation_range`
- **Calculation**: `methylation_percentage = m6a_count / (A_count + T_count)`

**Skip with**: `--skip_methylation`

### Step 2: Chromosome Sorting

Sorts reads by chromosome with type-specific filtering:

#### Genomic Chromosomes
- ✅ Apply methylation filter (if enabled)
- ✅ Accept all read lengths (regardless of read length)
- ✅ Accept any alignment position along the chromosome

#### Plasmid Chromosomes
- ✅ Apply methylation filter (if enabled)
- ✅ Apply length filter (`--length_range`)
- ✅ Apply alignment filter (`--exact_alignment`, requiring reads to span the full plasmid reference sequence)

### Step 3: Nucleosome Count Sorting (Optional)

Groups reads by nucleosome count.

**Enable with**: `--sort_by_nucleosomes`

## Chromosome Classification

### Genomic Chromosomes

Automatically classified as genomic:

- **Human autosomes**: chr1, chr2, ..., chr22
- **Sex chromosomes**: chrX, chrY
- **Mitochondrial**: chrM, chrMT
- **Viral**: chrEBV
- **Alternative formats**: 1, 2, ..., 22, X, Y, M, MT, EBV
- **Descriptive names**: chromosome1, chromosome_X, etc.

### Plasmid Chromosomes

All chromosomes not matching genomic patterns are classified as plasmids:

- Common examples: pUC19, pEF-GFP, custom plasmids
- Custom naming: Any non-genomic chromosome name

### Special Handling

- **Skipped chromosomes**: chrUn_* and *_random are automatically excluded
- **Case insensitive**: chrX = chrx = X = x

## Output Structure

```
output_folder/
├── genomic/                     # Genomic chromosome BAMs
│   ├── chr1/
│   │   └── chr1_sample.bam
│   ├── chr2/
│   │   └── chr2_sample.bam
│   ├── chrEBV/
│   │   └── chrEBV_sample.bam
│   └── ...
├── plasmid/                     # Plasmid chromosome BAMs
│   ├── pUC19/
│   │   ├── pUC19_sample.bam
│   │   └── sorted_by_nuc_count/ # (if enabled)
│   │       ├── 0_nucleosomes.bam
│   │       ├── 1_nucleosomes.bam
│   │       └── ...
│   └── ...
├── figures/                     # Analysis plots
│   ├── sample_plasmid_read_counts.png
│   └── reads_vs_nucleosome_count-*.png
├── report/                      # Processing reports
│   └── sample_filtering_report.txt
└── sample_methylation_filtered.bam # (if methylation filtering enabled)
```

## Command Line Options

### Reference Input
```bash
--fasta FASTA_FILE              # Specify reference FASTA file
--reference_dict DICT           # Manual chromosome length dictionary
```

### Output Options
```bash
--output_folder FOLDER          # Output directory (default: plasmid_bams_processed)
```

### Methylation Filtering
```bash
--genomic_methylation_range MIN MAX    # Genomic methylation range (default: 0.1 1.0)
--plasmid_methylation_range MIN MAX    # Plasmid methylation range (default: 0.1 1.0)
--methylation_range MIN MAX            # Same range for both genomic and plasmid
--skip_methylation                     # Skip methylation filtering
```

### Plasmid Filtering
```bash
--length_range LOWER UPPER      # Length tolerance for plasmids (default: 50 50)
--exact_alignment {0,1}         # Require exact alignment of plasmid to the refererence. 0 = False, 1 = True (default: 1)
```

### Additional Options
```bash
--sort_by_nucleosomes          # Enable nucleosome count sorting
--verbose, -v                  # Enable verbose logging
```

## Examples

### Example 1: Basic Processing
```bash
python plasmid_fiberseq_processing.py experiment.bam
```
- Uses automatic reference detection
- Default methylation ranges (0.1-1.0 for both)
- Standard plasmid filtering
- No nucleosome sorting

### Example 2: Custom Methylation Ranges
```bash
python plasmid_fiberseq_processing.py experiment.bam \
    --genomic_methylation_range 0.05 0.85 \
    --plasmid_methylation_range 0.2 0.95
```
- Looser genomic methylation filter (5-85%)
- Stricter plasmid methylation filter (20-95%)

### Example 3: Relaxed Plasmid Filtering
```bash
python plasmid_fiberseq_processing.py experiment.bam \
    --length_range 100 150 \
    --exact_alignment 0
```
- Allow ±100-150 bp length variation for plasmids
- Accept any alignment position (not just full-length)

### Example 4: Full Analysis Pipeline
```bash
python plasmid_fiberseq_processing.py experiment.bam \
    --genomic_methylation_range 0.1 0.8 \
    --plasmid_methylation_range 0.3 1.0 \
    --length_range 75 75 \
    --sort_by_nucleosomes \
    --output_folder /path/to/results \
    --verbose
```
- Custom methylation ranges
- ±75 bp length tolerance for plasmids
- Include nucleosome count sorting
- Custom output directory
- Verbose logging

### Example 5: Specific Reference File
```bash
python plasmid_fiberseq_processing.py experiment.bam \
    --fasta /path/to/custom_reference.fasta \
    --genomic_methylation_range 0.15 0.9
```
- Override automatic reference detection
- Use specific FASTA file
- Custom genomic methylation range

### Example 6: Skip Methylation Filtering
```bash
python plasmid_fiberseq_processing.py experiment.bam \
    --skip_methylation \
    --sort_by_nucleosomes
```
- Skip methylation filtering entirely
- Only apply length/alignment filters for plasmids
- Include nucleosome sorting

## Report Format

The pipeline generates a comprehensive filtering report in `output_folder/report/sample_filtering_report.txt`:

### Report Sections

1. **Run Information**
   - Timestamp, script version, file paths
   - System information, Python version

2. **Filtering Parameters**
   - All applied filters with detailed descriptions
   - Chromosome type handling

3. **Chromosome Classifications**
   - Lists of genomic and plasmid chromosomes found
   - Classification rationale

4. **Processing Results**
   - Total input/output reads
   - Pass rates by chromosome type
   - Overall statistics

5. **Methylation Filtering Statistics** (if enabled)
   - Detailed breakdown by chromosome type
   - Pass/fail rates and counts

6. **Per-Chromosome Breakdown**
   - Individual chromosome statistics
   - Read counts and processing status

7. **Output BAM Files**
   - List of generated files with paths
   - Read counts per file

8. **Filtering Rules Applied**
   - Clear explanation of all filters used
   - Different rules for genomic vs plasmid

9. **Quick Reference**
   - Complete command line for reproducibility

## Troubleshooting

### Common Issues

#### 1. "samtools not found"
```
Error: samtools not found. Please install samtools and ensure it's in your PATH.
```
**Solution**: Install samtools and add it to your PATH:
```bash
# Check if samtools is installed
which samtools

# If not found, install it
conda install -c bioconda samtools
# or
sudo apt-get install samtools  # Ubuntu/Debian
```

#### 2. "No reads passed methylation filtering"
```
Error: No reads passed methylation filtering. Pipeline stopped.
```
**Solutions**:
- Check methylation ranges: `--genomic_methylation_range 0.0 1.0 --plasmid_methylation_range 0.0 1.0`
- Skip methylation filtering: `--skip_methylation`
- Verify input BAM has m6A methylation data

#### 3. "Could not extract reference FASTA path from BAM header"
```
Error: Could not extract reference FASTA path from BAM header
```
**Solutions**:
- Provide FASTA file: `--fasta /path/to/reference.fasta`
- Use manual dictionary: `--reference_dict '{"chr1": 248956422, "pUC19": 2686}'`

#### 4. "Reference file does not exist"
```
Error: Reference file extracted from BAM header does not exist: /old/path/reference.fa
```
**Solution**: BAM header contains outdated path. Override with:
```bash
--fasta /correct/path/to/reference.fasta
```

#### 5. Empty Output Files
If some chromosomes have 0 reads:
- Check chromosome names match between BAM and reference
- Verify filtering parameters aren't too strict
- Use `--verbose` for detailed logging

### Validation Steps

1. **Check input BAM**:
   ```bash
   samtools view -H input.bam | grep @SQ  # Check chromosome names
   samtools view -c input.bam             # Check read count
   ```

2. **Verify reference**:
   ```bash
   samtools faidx reference.fasta         # Index FASTA
   cut -f1,2 reference.fasta.fai          # Show chromosome lengths
   ```

3. **Test with minimal filtering**:
   ```bash
   python script.py input.bam \
       --genomic_methylation_range 0.0 1.0 \
       --plasmid_methylation_range 0.0 1.0 \
       --exact_alignment 0 \
       --verbose
   ```

## Technical Details

### Dependencies

- **pyft**: Fiber-seq BAM file handling
- **pysam**: SAM/BAM file operations
- **matplotlib/seaborn**: Visualization
- **tqdm**: Progress bars
- **Standard library**: os, argparse, logging, subprocess, etc.

### Methylation Calculation

```python
def calculate_methylation_percentage(fiber):
    at_count = fiber.seq.count('A') + fiber.seq.count('T')
    m6a_count = len(fiber.m6a.starts)
    return m6a_count / at_count if at_count > 0 else 0.0
```

### File Format Support

- **Input**: BAM files with fiber-seq data and m6A methylation tags
- **Output**: Standard BAM files with proper indexing
- **Reference**: FASTA files with standard chromosome naming

### Logging Levels

- **INFO**: Standard processing information
- **DEBUG**: Detailed processing steps (use `--verbose`)
- **WARNING**: Non-fatal issues (e.g., missing chromosomes)
- **ERROR**: Fatal errors that stop processing