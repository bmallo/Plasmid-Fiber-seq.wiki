<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plasmid Fiber-seq BAM Processor</h1>
<p>A processor for plasmid Fiber-seq data that filters reads, adds nucleosome tags, and generates QC reports.</p>
<h2>Features</h2>
<ul>
<li><strong>Methylation filtering</strong> - Configurable m6A methylation thresholds for genomic and plasmid reads</li>
<li><strong>Plasmid-specific filters</strong> - Length tolerance and full-alignment requirements</li>
<li><strong>Nucleosome tagging</strong> - Adds <code>nc</code> (nucleosome count) and <code>bn</code> (bp per nucleosome) tags</li>
<li><strong>Automatic chromosome classification</strong> - Separates genomic chromosomes from plasmids</li>
<li><strong>QC outputs</strong> - Summary dashboard, distribution plots, and detailed filtering report</li>
</ul>
<h2>Requirements</h2>
<h3>Dependencies</h3>
<pre><code class="language-bash"># Create conda environment
conda create -n fiberseq_plasmid python=3.11
conda activate fiberseq_plasmid

# Install packages
conda install -c conda-forge -c bioconda pysam matplotlib seaborn tqdm samtools
pip install pyft
</code></pre>
<h3>Required packages</h3>

Package | Purpose
-- | --
pysam | BAM file reading/writing
pyft | Fiber-seq data extraction (m6A, nucleosomes)
matplotlib | QC plot generation
seaborn | Plot styling
tqdm | Progress bars
samtools | BAM indexing and read counting


<h3>Filter cascade</h3>
<pre><code>Input read
    │
    ├─ Skip if chrUn/_random
    │
    ├─ Methylation filter (genomic or plasmid threshold)
    │   └─ Fail → excluded
    │
    ├─ [Plasmid only] Length filter
    │   └─ Fail → excluded
    │
    ├─ [Plasmid only] Alignment filter (if exact_alignment=1)
    │   └─ Fail → excluded
    │
    └─ Pass → write to chromosome-specific BAM
</code></pre>
<h3>Methylation calculation</h3>
<p>Methylation percentage is calculated as:</p>
<pre><code>methylation = (number of m6A calls) / (A + T count in sequence)
</code></pre>
<p>Reads pass the filter if their methylation falls within the specified range (inclusive).</p>
<h3>Plasmid filters</h3>
<p><strong>Length filter</strong>: Read length must be within tolerance of reference length.</p>
<pre><code>(reference_length - lower_tolerance) ≤ read_length ≤ (reference_length + upper_tolerance)
</code></pre>
<p><strong>Alignment filter</strong> (when <code>exact_alignment=1</code>): Read must span the entire plasmid.</p>
<pre><code>read_start == 0 AND read_end == reference_length
</code></pre>
<h2>Example workflow</h2>
<pre><code class="language-bash"># 1. Align reads to combined reference (genomic + plasmid)
pbmm2 align reference.fa reads.bam aligned.bam --preset FIBERSEQ --sort

# 2. Process with plasmid_processor
python plasmid_processor.py aligned.bam \
    --fasta reference.fa \
    --output_folder results/ \
    --plasmid_methylation_range 0.2 1.0

# 3. Check the report
cat results/report/aligned_filtering_report.txt

# 4. Use filtered plasmid BAM for downstream analysis
samtools view results/plasmid/LDLR/LDLR_aligned.bam | head
</code></pre>
<h2>Troubleshooting</h2>
<h3>"Reference not found in BAM header"</h3>
<p>The script attempts to extract the reference path from the BAM header's <code>@PG</code> tags. If this fails:</p>
<pre><code class="language-bash"># Specify reference explicitly
python plasmid_processor.py input.bam --fasta /path/to/reference.fa
</code></pre>
<h3>"pyft not found" or import errors</h3>
<pre><code class="language-bash"># Install pyft
pip install pyft

# If that fails, you may need Rust installed
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
pip install pyft
</code></pre>
<h3>Low pass rate</h3>
<p>Check the filtering report to identify which filter is excluding reads:</p>
<pre><code class="language-bash">grep -A10 "FILTERING BREAKDOWN" results/report/*_filtering_report.txt
</code></pre>
<p>Common causes:</p>
<ul>
<li><strong>Methylation filter too strict</strong> - Widen the range or use <code>--skip_methylation</code></li>
<li><strong>Length filter too strict</strong> - Increase <code>--length_range</code></li>
<li><strong>Exact alignment failing</strong> - Use <code>--exact_alignment 0</code> for partial alignments</li>
</ul>
<h3>Memory usage</h3>
<p>The script streams through the BAM file and doesn't load all reads into memory. However, methylation values are stored for QC plots. For very large files, memory usage scales with the number of output reads.</p>
<h2>Citation</h2>
<p>If you use this tool, please cite the Stergachis Lab and the <a href="https://github.com/fiberseq/fibertools-rs">fibertools-rs</a> project.</p>
<h2>License</h2>
<p>MIT License</p></body></html><!--EndFragment-->
</body>
</html># Plasmid Fiber-seq BAM Processor

A single-pass BAM processor for Fiber-seq plasmid data that filters reads, adds nucleosome tags, and generates QC reports.

## Features

- **Single-pass processing** - Efficient streaming through BAM files
- **Methylation filtering** - Configurable m6A methylation thresholds for genomic and plasmid reads
- **Plasmid-specific filters** - Length tolerance and full-alignment requirements
- **Nucleosome tagging** - Adds `nc` (nucleosome count) and `bn` (bp per nucleosome) tags
- **Automatic chromosome classification** - Separates genomic chromosomes from plasmids
- **QC outputs** - Summary dashboard, distribution plots, and detailed filtering report

## Requirements

### Dependencies

```bash
# Create conda environment
conda create -n fiberseq_plasmid python=3.11
conda activate fiberseq_plasmid

# Install packages
conda install -c conda-forge -c bioconda pysam matplotlib seaborn tqdm samtools
pip install pyft
```

### Required packages

| Package | Purpose |
|---------|---------|
| pysam | BAM file reading/writing |
| pyft | Fiber-seq data extraction (m6A, nucleosomes) |
| matplotlib | QC plot generation |
| seaborn | Plot styling |
| tqdm | Progress bars |
| samtools | BAM indexing and read counting |

## Installation

```bash
# Clone or download the script
wget https://raw.githubusercontent.com/your-repo/plasmid_processor.py

# Verify installation
python plasmid_processor.py --help
```

## Usage

### Basic usage

```bash
# Reference auto-detected from BAM header
python plasmid_processor.py input.bam

# Specify reference explicitly
python plasmid_processor.py input.bam --fasta reference.fa

# Custom output location
python plasmid_processor.py input.bam --fasta reference.fa --output_folder results/
```

### Filtering options

```bash
# Custom methylation thresholds
python plasmid_processor.py input.bam --fasta reference.fa \
    --genomic_methylation_range 0.1 0.8 \
    --plasmid_methylation_range 0.3 1.0

# Relaxed plasmid length tolerance (±100bp)
python plasmid_processor.py input.bam --fasta reference.fa \
    --length_range 100 100

# Allow partial plasmid alignments
python plasmid_processor.py input.bam --fasta reference.fa \
    --exact_alignment 0

# Skip methylation filtering entirely
python plasmid_processor.py input.bam --fasta reference.fa \
    --skip_methylation
```

## Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `input_bam` | Input BAM file (required) | - |
| `--fasta` | Reference FASTA file | Auto-detect from BAM header |
| `--output_folder` | Output directory | `./processed_bams` |
| `--sample_name` | Sample name for output files | Extracted from BAM filename |
| `--genomic_methylation_range` | Min/max methylation fraction for genomic reads | `0.1 1.0` |
| `--plasmid_methylation_range` | Min/max methylation fraction for plasmid reads | `0.1 1.0` |
| `--methylation_range` | Set both ranges at once | - |
| `--length_range` | Plasmid length tolerance in bp (lower upper) | `50 50` |
| `--exact_alignment` | Require reads to span entire plasmid (0/1) | `1` |
| `--skip_methylation` | Disable methylation filtering | `false` |
| `--verbose`, `-v` | Enable debug logging | `false` |

## Output

### Directory structure

```
output_folder/
├── genomic/
│   ├── chr1/
│   │   └── chr1_sample.bam
│   └── chr2/
│       └── chr2_sample.bam
├── plasmid/
│   └── LDLR/
│       └── LDLR_sample.bam
├── figures/
│   ├── sample_qc_dashboard.png
│   ├── sample_read_counts_by_chromosome.png
│   ├── sample_methylation_distribution.png
│   └── sample_LDLR_nucleosome_distribution.png
└── report/
    └── sample_filtering_report.txt
```

### BAM tags added

| Tag | Type | Description |
|-----|------|-------------|
| `nc` | int | Number of nucleosomes on the read |
| `bn` | float | Basepairs per nucleosome (read length / nucleosome count) |

### QC plots

- **Summary dashboard** - Combined overview with read disposition, counts by type, and distributions
- **Chromosome read counts** - Bar plots of reads per chromosome (genomic and plasmid)
- **Methylation distribution** - Histograms of methylation percentages
- **Nucleosome distribution** - Per-chromosome histograms of nucleosome counts

## Filtering logic

### Chromosome classification

Chromosomes are automatically classified as:

| Type | Pattern | Examples |
|------|---------|----------|
| Genomic | Standard chromosome names | chr1-22, chrX, chrY, chrM |
| Plasmid | Non-standard names | LDLR, pUC19, pEF-GFP |
| Skipped | Random/unknown contigs | chrUn_*, *_random |

### Filter cascade

```
Input read
    │
    ├─ Skip if chrUn/_random
    │
    ├─ Methylation filter (genomic or plasmid threshold)
    │   └─ Fail → excluded
    │
    ├─ [Plasmid only] Length filter
    │   └─ Fail → excluded
    │
    ├─ [Plasmid only] Alignment filter (if exact_alignment=1)
    │   └─ Fail → excluded
    │
    └─ Pass → write to chromosome-specific BAM
```

### Methylation calculation

Methylation percentage is calculated as:

```
methylation = (number of m6A calls) / (A + T count in sequence)
```

Reads pass the filter if their methylation falls within the specified range (inclusive).

### Plasmid filters

**Length filter**: Read length must be within tolerance of reference length.
```
(reference_length - lower_tolerance) ≤ read_length ≤ (reference_length + upper_tolerance)
```

**Alignment filter** (when `exact_alignment=1`): Read must span the entire plasmid.
```
read_start == 0 AND read_end == reference_length
```

## Example workflow

```bash
# 1. Align reads to combined reference (genomic + plasmid)
pbmm2 align reference.fa reads.bam aligned.bam --preset FIBERSEQ --sort

# 2. Process with plasmid_processor
python plasmid_processor.py aligned.bam \
    --fasta reference.fa \
    --output_folder results/ \
    --plasmid_methylation_range 0.2 1.0

# 3. Check the report
cat results/report/aligned_filtering_report.txt

# 4. Use filtered plasmid BAM for downstream analysis
samtools view results/plasmid/LDLR/LDLR_aligned.bam | head
```

## Troubleshooting

### "Reference not found in BAM header"

The script attempts to extract the reference path from the BAM header's `@PG` tags. If this fails:

```bash
# Specify reference explicitly
python plasmid_processor.py input.bam --fasta /path/to/reference.fa
```

### "pyft not found" or import errors

```bash
# Install pyft
pip install pyft

# If that fails, you may need Rust installed
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
pip install pyft
```

### Low pass rate

Check the filtering report to identify which filter is excluding reads:

```bash
grep -A10 "FILTERING BREAKDOWN" results/report/*_filtering_report.txt
```

Common causes:
- **Methylation filter too strict** - Widen the range or use `--skip_methylation`
- **Length filter too strict** - Increase `--length_range`
- **Exact alignment failing** - Use `--exact_alignment 0` for partial alignments

### Memory usage

The script streams through the BAM file and doesn't load all reads into memory. However, methylation values are stored for QC plots. For very large files, memory usage scales with the number of output reads.

## Citation

If you use this tool, please cite the Stergachis Lab and the [[fibertools-rs](https://github.com/fiberseq/fibertools-rs)](https://github.com/fiberseq/fibertools-rs) project.

## License

MIT License