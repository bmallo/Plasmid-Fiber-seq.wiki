


# BAM Variant Tagger

A Python tool for extracting and analyzing single nucleotide variants (SNVs), insertions, and deletions from PacBio BAM files. The script processes reads within a specified genomic region, identifies variants by parsing CIGAR strings, and adds variant information as BAM tags.

## Features

- **Variant Detection**: Identifies SNVs, insertions, and deletions from PacBio BAM files
- **CIGAR String Parsing**: Uses sequence match (=) and mismatch (X) operations for accurate variant calling
- **Flexible Output**: Generates annotated BAM files with variant tags plus detailed reports
- **SNV-Specific BAMs**: Creates separate BAM files for each unique SNV
- **Single-Variant Filtering**: Isolates reads containing only one specific variant
- **Parallel Processing**: Multi-threaded support for faster processing of large datasets
- **Transition/Transversion Analysis**: Calculates Ti/Tv ratios for quality assessment
- **Comprehensive Reporting**: Detailed statistics and logging capabilities

## Requirements

- Python 3.6+
- pysam
- tqdm
- multiprocessing support

## Installation

```bash
pip install pysam tqdm
```

## Basic Usage

```bash
python bam_variant_tagger.py input.bam output.bam reference.fasta chr1 1000 2000 --snv --insertion --deletion
```

## Command Line Arguments

### Required Arguments

| Argument | Description |
|----------|-------------|
| `bam_file` | Input BAM file path |
| `output_bam_file` | Output BAM file path |
| `reference_fasta` | Reference FASTA file path |
| `reference_chrom` | Reference chromosome name |
| `start` | Start position (1-based, inclusive) |
| `end` | End position (1-based, inclusive) |

### Variant Type Options

| Flag | Description |
|------|-------------|
| `--snv` | Include single nucleotide variants |
| `--insertion` | Include insertion variants |
| `--deletion` | Include deletion variants |

*Note: At least one variant type must be specified.*

### Output Options

| Option | Default | Description |
|--------|---------|-------------|
| `--snv-output` | `<output_prefix>_snvs.txt` | File for unique SNVs and counts |
| `--vr-output` | `<output_prefix>_vr_tags.txt` | File for unique VR tags and counts |
| `--report-output` | `<output_prefix>_report.txt` | Summary report file |

### BAM Generation Options

| Option | Default | Description |
|--------|---------|-------------|
| `--write-snv-bams` | False | Generate separate BAM files for each SNV |
| `--snv-bam-dir` | `sorted_by_SNV` | Directory for SNV-specific BAM files |
| `--min-snv-bam-coverage` | 1 | Minimum coverage to create SNV BAM |

### Single-Variant Filtering

| Option | Description |
|--------|-------------|
| `--single-variant-cutoff` | Threshold for single-variant reads (count if ≥1, proportion if 0-1) |
| `--single-variant-bam-dir` | Directory for single-variant BAM files |

### Performance Options

| Option | Default | Description |
|--------|---------|-------------|
| `--threads` | 1 | Number of parallel processes |
| `--chunk-size` | 100 | SNVs processed per chunk in parallel mode |

### Reporting Options

| Option | Default | Description |
|--------|---------|-------------|
| `--min-coverage` | 500 | Coverage threshold for high-coverage reporting |
| `--bam-log` | Auto-generated | Detailed BAM file creation log |
| `--verbose` | False | Enable detailed logging |
| `--quiet` | False | Minimize output (errors and progress only) |

## Output Files

### Annotated BAM File

The main output BAM contains all original reads with an additional `VR` tag:

- **VR Tag**: JSON-encoded list of variants found in each read
- **Wild-type reads**: Tagged with `"WT"` if no variants detected
- **Multi-variant reads**: Array of all detected variants

### Variant Reports

**SNV Output File** (`_snvs.txt`):
```
SNV_ID          Count   Type
1001:A>G        1234    Transition
1050:C>T        987     Transition
1075:G>A        856     Transition
```

**VR Tag Output File** (`_vr_tags.txt`):
```
VR_Tag                          Count
["1001:A>G"]                    500
["1001:A>G", "1050:C>T"]        234
"WT"                            1000
```

### Summary Report

Comprehensive analysis including:
- Read processing statistics
- Variant type distributions
- Transition/transversion ratios
- Coverage statistics
- BAM file generation summary

### SNV-Specific BAM Files

When `--write-snv-bams` is enabled, creates individual BAM files for each SNV containing:
- All reads carrying that specific SNV
- Additional analysis tags (SV, UC, MC, VP)
- Variant combination statistics

### Single-Variant BAM Files

When single-variant filtering is enabled, creates BAM files containing only reads with exactly one variant and no others.

## Variant ID Formats

- **SNVs**: `position:ref>alt` (e.g., `1001:A>G`)
- **Insertions**: `position:+sequence` (e.g., `1050:+ATG`)
- **Deletions**: `position:lengthsequence` (e.g., `1075:3AGC`)

## BAM Tags Added

| Tag | Description |
|-----|-------------|
| `VR` | JSON array of variants in the read |
| `SV` | Single variant proportion (SNV BAMs only) |
| `UC` | Unique combination count (SNV BAMs only) |
| `MC` | Most common variant combination (SNV BAMs only) |
| `VP` | Variant position percentages (SNV BAMs only) |

## Examples

### Basic SNV Analysis
```bash
python bam_variant_tagger.py input.bam output.bam ref.fasta chr1 1000 2000 --snv
```

### Comprehensive Variant Analysis
```bash
python bam_variant_tagger.py input.bam output.bam ref.fasta chr1 1000 2000 \
    --snv --insertion --deletion \
    --write-snv-bams \
    --snv-bam-dir variant_bams \
    --threads 8
```

### Single-Variant Analysis
```bash
python bam_variant_tagger.py input.bam output.bam ref.fasta chr1 1000 2000 \
    --snv \
    --single-variant-cutoff 0.8 \
    --single-variant-bam-dir single_variants \
    --threads 4
```

### High-Throughput Processing
```bash
python bam_variant_tagger.py large_input.bam output.bam ref.fasta chr1 1 100000 \
    --snv --insertion --deletion \
    --write-snv-bams \
    --min-snv-bam-coverage 10 \
    --threads 16 \
    --chunk-size 200 \
    --quiet
```

## Technical Notes

### PacBio BAM Compatibility

The script is specifically designed for PacBio BAM files and expects:
- CIGAR operations: `=` (sequence match) and `X` (sequence mismatch)
- **Does not support**: `M` (alignment match) operations, which violate PacBio BAM specifications

### Coordinate System

- **Input coordinates**: 1-based, inclusive
- **Internal processing**: 0-based for efficiency
- **Output variants**: 1-based positions

### Transition/Transversion Classification

- **Transitions**: A↔G, C↔T changes
- **Transversions**: All other base changes
- **Ti/Tv Ratio**: Useful for assessing data quality (typical range: 2.0-2.1 for human genomes)

## Logging

Three verbosity levels available:
- **Default**: Standard progress and summary information
- **Verbose** (`--verbose`): Detailed processing information
- **Quiet** (`--quiet`): Minimal output with progress bars only

## Troubleshooting

### Common Issues

1. **"Chromosome not found"**: Verify chromosome names match between BAM and reference FASTA
2. **"Forbidden ALIGNMENT_MATCH"**: Input BAM contains `M` CIGAR operations (not PacBio standard)
3. **Memory errors**: Reduce region size or increase available memory
4. **Slow performance**: Increase `--threads` and adjust `--chunk-size`