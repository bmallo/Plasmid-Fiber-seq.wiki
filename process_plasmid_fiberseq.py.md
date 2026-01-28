# Plasmid Fiber-seq BAM Processor

A Python pipeline for processing Fiber-seq BAM files with support for methylation filtering, plasmid-based read sorting, and nucleosome count analysis. Features parallel processing capabilities for efficient analysis of large BAM files.

## Overview

This tool processes BAM files from Fiber-seq experiments through a three-step pipeline:

1. **Methylation Filtering** (optional): Filter reads based on m6A methylation patterns with separate thresholds for genomic and plasmid chromosomes
2. **Plasmid Sorting**: Organize reads by chromosome with differential filtering rules for genomic vs. plasmid sequences
3. **Nucleosome Count Sorting** (optional): Group reads by nucleosome count for chromatin architecture analysis

## Features

- **Parallel Processing**: Multi-threaded execution for faster processing of large BAM files
- **Automatic Reference Detection**: Extracts reference FASTA path from BAM header
- **Differential Filtering**: Separate filtering rules for genomic chromosomes (chr1-22, chrX, chrY, chrM) vs. plasmid constructs
- **Flexible Methylation Ranges**: Independent methylation thresholds for genomic and plasmid DNA
- **Comprehensive Reporting**: Detailed filtering statistics and per-chromosome breakdowns
- **Organized Output Structure**: Hierarchical directory structure (genomic/plasmid/chromosome)

## Requirements

### Dependencies

- Python 3.12+
- pysam
- pyft (Fiber-seq toolkit)
- matplotlib
- seaborn
- tqdm
- samtools (command-line tool, must be in PATH)

### Installation
```bash
pip install pysam matplotlib seaborn tqdm
# Install pyft according to Fiber-seq toolkit documentation
# Install samtools: https://www.htslib.org/download/
```

## Usage

### Basic Command
```bash
# Automatic reference detection with parallel processing
python comprehensive_plasmid_processor.py input.bam -t 8
```

### Common Use Cases
```bash
# Full pipeline with custom methylation ranges and nucleosome sorting
python comprehensive_plasmid_processor.py input.bam \
  --genomic_methylation_range 0.1 0.8 \
  --plasmid_methylation_range 0.3 1.0 \
  --sort_by_nucleosomes \
  -t 8

# Specify custom reference FASTA
python comprehensive_plasmid_processor.py input.bam \
  --fasta /path/to/references.fasta \
  --genomic_methylation_range 0.2 0.9 \
  -t 4

# Skip methylation filtering (plasmid sorting only)
python comprehensive_plasmid_processor.py input.bam \
  --skip_methylation \
  --sort_by_nucleosomes

# Custom plasmid length tolerance
python comprehensive_plasmid_processor.py input.bam \
  --length_range 100 150 \
  --plasmid_methylation_range 0.4 1.0 \
  -t 8

# Allow partial plasmid alignments
python comprehensive_plasmid_processor.py input.bam \
  --exact_alignment 0 \
  -t 4
```

## Arguments

### Required Arguments

| Argument | Description |
|----------|-------------|
| `input_bam` | Path to the input BAM file (Fiber-seq data) |

### Reference Input (Mutually Exclusive)

| Argument | Description |
|----------|-------------|
| `--fasta` / `--reference_fasta` | Path to FASTA file (overrides BAM header detection) |
| `--reference_dict` | Manual dictionary in Python format (legacy) |
| *(none)* | **Default**: Automatically extract from BAM header |

### Optional Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--output_folder` | path | `./plasmid_bams_processed` | Output directory |
| `--genomic_methylation_range` | float float | `0.1 1.0` | Methylation range for genomic chromosomes (MIN MAX) |
| `--plasmid_methylation_range` | float float | `0.1 1.0` | Methylation range for plasmid chromosomes (MIN MAX) |
| `--methylation_range` | float float | `None` | Legacy: same range for both genomic and plasmid |
| `--length_range` | int int | `50 50` | Acceptable read length deviation for plasmids (LOWER UPPER) |
| `--exact_alignment` | 0 or 1 | `1` | Require exact plasmid alignment (start=0, end=ref_length) |
| `--sort_by_nucleosomes` | flag | disabled | Enable nucleosome count sorting |
| `--skip_methylation` | flag | disabled | Skip methylation filtering step |
| `-t` / `--threads` | int | `1` | Number of threads for parallel processing |
| `-v` / `--verbose` | flag | disabled | Enable verbose logging |

## Input Requirements

### BAM File Requirements

- Must contain Fiber-seq data with `ns` tag (nucleosome start positions)
- Should contain `m6a` tag for methylation filtering
- Must be coordinate-sorted if used with downstream tools
- BAM header should contain `@PG` tags with reference path (for automatic detection)

### Reference FASTA

The script can obtain reference information in three ways (priority order):

1. **Manual dictionary** (--reference_dict): `'{"chr1": 248956422, "pUC19": 2686}'`
2. **Specified FASTA file** (--fasta): `/path/to/reference.fasta`
3. **BAM header extraction** (default): Automatically extracts from `@PG` CL tags

## Output Structure
```
plasmid_bams_processed/
├── genomic/
│   ├── chr1/
│   │   ├── chr1_sample.bam
│   │   ├── chr1_sample.bam.bai
│   │   └── sorted_by_nuc_count/
│   │       ├── 0_nucleosomes.bam
│   │       ├── 1_nucleosomes.bam
│   │       └── ...
│   ├── chr2/
│   └── ...
├── plasmid/
│   ├── pUC19/
│   │   ├── pUC19_sample.bam
│   │   ├── pUC19_sample.bam.bai
│   │   └── sorted_by_nuc_count/
│   │       └── ...
│   └── ...
├── figures/
│   ├── sample_plasmid_read_counts.png
│   └── reads_vs_nucleosome_count-chr1.png
├── report/
│   └── sample_filtering_report.txt
└── sample_methylation_filtered.bam
```

## Filtering Rules

### Genomic Chromosomes (chr1-22, chrX, chrY, chrM, chrEBV)

- **Methylation**: Custom range (default: 0.1-1.0)
- **Length**: NO restrictions (all read lengths accepted)
- **Alignment**: NO restrictions (any alignment position)

### Plasmid Chromosomes (all others)

- **Methylation**: Custom range (default: 0.1-1.0)
- **Length**: Within specified range of reference length (default: ±50 bp)
- **Alignment**: Optional exact alignment requirement (default: enabled)

### Excluded Chromosomes

- Chromosomes starting with `chrUn_`
- Chromosomes ending with `_random`

## Performance

### Parallel Processing

The script supports multi-threaded execution with near-linear speedup for large BAM files:

**Methylation Filtering:**
- Work is parallelized by chromosome
- Speedup scales with number of chromosomes
- Optimal: thread count ≤ number of chromosomes

**Nucleosome Sorting:**
- Each chromosome is processed independently
- Near-perfect parallelization
- Optimal: thread count ≤ number of chromosomes with reads

### Benchmarks

Approximate processing times for a 10 GB BAM file (human genome + plasmids):

| Threads | Methylation Filter | Total Pipeline* |
|---------|-------------------|-----------------|
| 1       | ~45 min           | ~60 min         |
| 4       | ~12 min           | ~15 min         |
| 8       | ~6 min            | ~8 min          |
| 16      | ~4 min            | ~5 min          |

*Including plasmid sorting and nucleosome sorting

### Performance Tips
```bash
# For human genome (24 chromosomes + plasmids), 8-16 threads is efficient
python comprehensive_plasmid_processor.py input.bam -t 12

# For small genomes with few chromosomes, fewer threads may suffice
python comprehensive_plasmid_processor.py bacterial.bam -t 2

# Use all available CPU cores (Linux/Mac)
python comprehensive_plasmid_processor.py input.bam -t $(nproc)

# Windows PowerShell
python comprehensive_plasmid_processor.py input.bam -t $env:NUMBER_OF_PROCESSORS
```

## Output Files

### BAM Files

All output BAM files are automatically indexed (.bai files created).

**Methylation-filtered BAM:**
- `{sample}_methylation_filtered.bam`: Reads passing methylation filter

**Chromosome-sorted BAMs:**
- `genomic/{chrom}/{chrom}_{sample}.bam`: Genomic chromosome reads
- `plasmid/{chrom}/{chrom}_{sample}.bam`: Plasmid reads

**Nucleosome-sorted BAMs** (if enabled):
- `genomic/{chrom}/sorted_by_nuc_count/{N}_nucleosomes.bam`
- `plasmid/{chrom}/sorted_by_nuc_count/{N}_nucleosomes.bam`

### Figures

- `{sample}_plasmid_read_counts.png`: Bar plot of reads per chromosome
- `reads_vs_nucleosome_count-{chrom}.png`: Read distribution by nucleosome count

### Report

Comprehensive text report including:
- Run parameters and settings
- Chromosome classifications
- Filtering statistics (overall and per-chromosome)
- Methylation filtering pass rates
- Output file locations
- Command to reproduce analysis

Example report location: `report/{sample}_filtering_report.txt`

## Chromosome Classification

The script automatically classifies chromosomes:

### Genomic Chromosomes

- Human autosomes: chr1-chr22, 1-22
- Sex chromosomes: chrX, chrY, X, Y
- Mitochondrial: chrM, chrMT, M, MT
- Viral: chrEBV, EBV
- Alternative contigs with standard prefixes: chr1_alt, chr2_patch, etc.

### Plasmid Chromosomes

All other sequences (e.g., pUC19, SV40_Full, custom constructs)

### Classification Examples
```
chr1           → genomic
chr22          → genomic
chrX           → genomic
chrM           → genomic
pUC19          → plasmid
SV40_Full      → plasmid
my_construct   → plasmid
chrUn_GL000195 → excluded (skipped)
chr1_random    → excluded (skipped)
```

## Examples

### Example 1: Basic Processing with Parallel Execution
```bash
python comprehensive_plasmid_processor.py fiber_seq_data.bam -t 8
```

**Output:**
- Automatic reference detection from BAM header
- Default methylation filtering (0.1-1.0 for both genomic and plasmid)
- Chromosome-sorted BAM files
- 8 threads for parallel processing

### Example 2: Custom Methylation Ranges with Nucleosome Sorting
```bash
python comprehensive_plasmid_processor.py fiber_seq_data.bam \
  --genomic_methylation_range 0.15 0.85 \
  --plasmid_methylation_range 0.30 1.00 \
  --sort_by_nucleosomes \
  -t 12
```

**Output:**
- Genomic reads: 15-85% methylation
- Plasmid reads: 30-100% methylation
- Additional nucleosome count sorting
- 12 threads for faster processing

### Example 3: Plasmid-Only Analysis (Skip Methylation)
```bash
python comprehensive_plasmid_processor.py fiber_seq_data.bam \
  --skip_methylation \
  --length_range 100 100 \
  --exact_alignment 1 \
  --sort_by_nucleosomes \
  -t 4
```

**Output:**
- No methylation filtering
- Plasmid reads must be within ±100 bp of reference length
- Exact alignment required for plasmids
- Nucleosome count sorting enabled

### Example 4: Custom Reference FASTA
```bash
python comprehensive_plasmid_processor.py fiber_seq_data.bam \
  --fasta /data/references/hg38_with_plasmids.fasta \
  --genomic_methylation_range 0.20 0.90 \
  --output_folder /results/experiment_001 \
  -t 16 \
  --verbose
```

**Output:**
- Uses specified FASTA file
- Custom output directory
- Verbose logging enabled
- 16 threads for maximum parallelization

### Example 5: Relaxed Plasmid Filtering
```bash
python comprehensive_plasmid_processor.py fiber_seq_data.bam \
  --plasmid_methylation_range 0.0 1.0 \
  --length_range 200 200 \
  --exact_alignment 0 \
  -t 8
```

**Output:**
- Accept all plasmid methylation levels (0-100%)
- Allow ±200 bp length variation for plasmids
- Accept partial plasmid alignments
- Genomic chromosomes use default methylation filter

## Troubleshooting

### Common Issues

**Issue: "samtools not found"**
```bash
# Install samtools
# Ubuntu/Debian:
sudo apt-get install samtools

# macOS:
brew install samtools

# Or from source: https://www.htslib.org/download/
```

**Issue: "Could not extract reference FASTA path from BAM header"**
```bash
# Solution 1: Provide FASTA explicitly
python comprehensive_plasmid_processor.py input.bam --fasta reference.fasta

# Solution 2: Use manual dictionary (legacy)
python comprehensive_plasmid_processor.py input.bam \
  --reference_dict '{"chr1": 248956422, "pUC19": 2686}'
```

**Issue: "No reads passed methylation filtering"**
```bash
# Check methylation ranges are appropriate for your data
# Try broader ranges or skip methylation filtering
python comprehensive_plasmid_processor.py input.bam --skip_methylation
```

**Issue: Poor parallel performance**
```bash
# Don't use more threads than chromosomes
# For human genome (24 chroms), use ≤24 threads
python comprehensive_plasmid_processor.py input.bam -t 24

# Check system resources (CPU, RAM)
htop  # or top on macOS/Linux
```

**Issue: "Chromosome X not found in reference"**
- Check that your BAM and FASTA files use consistent chromosome naming
- The script will log warnings for chromosomes in BAM but not in reference
- These reads will be skipped (not an error, just informational)

### Memory Considerations

The script processes reads in a streaming fashion, but parallel processing increases memory usage:

- **Single-threaded**: ~1-2 GB RAM
- **8 threads**: ~4-8 GB RAM
- **16 threads**: ~8-16 GB RAM

For very large BAM files with limited RAM:
```bash
# Use fewer threads
python comprehensive_plasmid_processor.py huge_file.bam -t 4
```

## Advanced Usage

### Working with Non-Human Genomes

The chromosome classification can be adapted for other organisms:
```python
# For mouse (edit classify_chromosome function if needed):
python comprehensive_plasmid_processor.py mouse_data.bam \
  --fasta mm10_with_plasmids.fasta
```

The script will classify standard mouse chromosomes (chr1-chr19, chrX, chrY, chrM) as genomic.

### Integration with Snakemake
```python
rule process_fiber_seq:
    input:
        bam="data/{sample}.bam",
        fasta="references/genome_with_plasmids.fasta"
    output:
        directory("results/{sample}/plasmid_bams_processed")
    threads: 16
    shell:
        """
        python comprehensive_plasmid_processor.py {input.bam} \
            --fasta {input.fasta} \
            --output_folder {output} \
            --genomic_methylation_range 0.1 0.8 \
            --plasmid_methylation_range 0.3 1.0 \
            --sort_by_nucleosomes \
            -t {threads}
        """
```

### Batch Processing
```bash
#!/bin/bash
# Process multiple BAM files

for bam in data/*.bam; do
    sample=$(basename "$bam" .bam)
    echo "Processing $sample..."
    
    python comprehensive_plasmid_processor.py "$bam" \
        --output_folder "results/${sample}" \
        --genomic_methylation_range 0.1 0.8 \
        -t 8
done
```

## Output Interpretation

### Filtering Report

The comprehensive report includes:

1. **Run Information**: Timestamp, sample name, parameters used
2. **Chromosome Classifications**: Which chromosomes are genomic vs. plasmid
3. **Processing Results**: Total reads in/out, pass rates
4. **Methylation Statistics**: Detailed breakdown by chromosome type
5. **Per-Chromosome Breakdown**: Read counts for each chromosome
6. **Output File List**: All generated BAM files with paths

### Quality Control

Check these metrics in the report:

- **Overall pass rate**: Should be reasonable (typically 30-80%)
- **Genomic vs. plasmid balance**: Depends on your experiment
- **Per-chromosome read counts**: Ensure chromosomes of interest have adequate coverage
- **Methylation pass rates**: Very low rates may indicate incorrect thresholds

## Citation

If you use this tool in your research, please cite:

*[Your publication information here]*

## License

*[Your license information here]*

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Contact

For questions, issues, or feature requests:
- Open an issue on GitHub
- Contact: [Your contact information]

## Version History

### v3.0 - Threaded (Current)
- Added parallel processing support with `-t/--threads` option
- Significant performance improvements for large BAM files
- Updated filtering report to include thread information

### v2.0
- Added automatic reference FASTA detection from BAM headers
- Implemented separate methylation ranges for genomic vs. plasmid
- Improved chromosome classification logic
- Enhanced logging and error reporting

### v1.0
- Initial release
- Basic methylation filtering, plasmid sorting, nucleosome sorting
- Manual reference dictionary input only

## Acknowledgments

Built using:
- [pysam](https://pysam.readthedocs.io/) - BAM file processing
- [pyft](https://github.com/fiberseq/fibertools) - Fiber-seq data handling
- [samtools](http://www.htslib.org/) - BAM manipulation