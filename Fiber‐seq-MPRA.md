# Fiber-seq MPRA Footprint Analysis 

A Python package for MPRA footprint analysis with multiprocessing support, designed for analyzing changes in footprint patterns around genetic variants.

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Package Architecture](#package-architecture)
- [Command-Line Interface](#command-line-interface)
- [Python API](#python-api)
- [Input File Formats](#input-file-formats)
- [Output Files](#output-files)
- [Configuration Options](#configuration-options)
- [Performance Optimization](#performance-optimization)
- [Troubleshooting](#troubleshooting)
- [Examples](#examples)
- [API Reference](#api-reference)

## Overview

The Footprint Analysis package processes BED files containing SNP footprint data, groups variants by genomic position, and creates comparison heatmaps showing enrichment patterns. It's specifically designed for analyzing fiber-seq MPRA (Massively Parallel Reporter Assay) data to understand how genetic variants affect protein-DNA interactions.

### Key Features

- **Multi-sample processing** with automatic grouping by SNP position
- **Statistical analysis** with p-value calculation and FDR correction
- **Comparative visualization** showing WT vs variant enrichment
- **Multiprocessing support** for fast analysis of large datasets
- **Flexible input formats** supporting both single SNP and merged position files
- **External data integration** from TSV files with log2 fold-change values
- **Comprehensive plotting** with customizable heatmaps and metadata overlays

### Scientific Applications

- Analysis of regulatory variant effects on transcription factor binding
- MPRA data analysis for functional genomics studies
- Protein-DNA interaction pattern analysis
- Footprint enrichment studies around genetic variants

## Installation

### Prerequisites

- Python 3.6 or higher
- Required Python packages (automatically installed):
  - numpy ≥ 1.20.0
  - pandas ≥ 1.3.0
  - matplotlib ≥ 3.3.0
  - seaborn ≥ 0.11.0
  - scipy ≥ 1.7.0
  - tqdm ≥ 4.60.0

### Installation Steps

1. **Clone or download the package:**
   ```bash
   git clone <repository-url>
   cd MPRA_footprint_analysis/fiberseq_MPRA_analysis
   ```

2. **Install in development mode:**
   ```bash
   pip install -e .
   ```

3. **Verify installation:**
   ```bash
   python -c "import footprint_analysis; print('Installation successful!')"
   ```

### FiberHMM Integration

The package integrates with FiberHMM_functions for core genomics operations. The integration module automatically locates the FiberHMM_functions.py file in your project directory.

## Quick Start

### Complete Workflow (Recommended)

The package now provides an integrated workflow from raw BED files to final analysis:

```bash
# Step 1: Generate control data from WT BED file
python -m fiberseq_MPRA generate-control \
    --input-bed WT_control.bed \
    --output control.pkl \
    --ref-seq-length 4718 \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --subsample-size 5000 \
    --num-iterations 1000 \
    --parallel

# Step 2: Generate null distribution statistics
python -m fiberseq_MPRA generate-null \
    --input-bed WT_control.bed \
    --output-means null_means.pkl \
    --output-stds null_stds.pkl \
    --ref-seq-length 4718 \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --subsample-size 5000 \
    --num-iterations 1000 \
    --parallel

# Step 3: Run main footprint analysis
python -m fiberseq_MPRA main \
    --input-dir variant_bed_files/ \
    --control-pkl control.pkl \
    --null-means-pkl null_means.pkl \
    --null-stds-pkl null_stds.pkl \
    --output-dir results/ \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --plot-both \
    --apply-fdr \
    --processes 8
```

### Quick Analysis (if you already have control and null files)

```bash
# Run analysis with pre-generated inputs
python -m fiberseq_MPRA main \
    --input-dir ./bed_files \
    --control-pkl ./control.pkl \
    --null-means-pkl ./null_means.pkl \
    --null-stds-pkl ./null_stds.pkl \
    --output-dir ./results
```

## Package Architecture

### Directory Structure

```
fiberseq_MPRA/
├── __init__.py              # Package initialization
├── __main__.py              # Main CLI entry point with subcommands
├── main.py                  # Main analysis command
├── core/                    # Core functionality
│   ├── __init__.py
│   ├── data_processing.py   # Data processing functions
│   ├── file_io.py          # File I/O operations
│   └── fiberhmm_integration.py  # FiberHMM integration
├── preprocessing/          # Input data generation
│   ├── __init__.py
│   ├── control_generator.py # Generate control data from WT BED
│   └── null_generator.py   # Generate null distribution statistics
├── analysis/               # Statistical analysis
│   ├── __init__.py
│   └── statistics.py       # P-value calculation, FDR correction
├── visualization/          # Plotting and visualization
│   ├── __init__.py
│   └── plots.py           # Heatmap generation
└── utils/                 # Utility functions
    ├── __init__.py
    └── helpers.py         # Helper functions and orchestration
```

### Core Modules

**Preprocessing (`preprocessing/`)**
- Control data generation from WT BED files
- Null distribution statistics computation
- Parameter validation and optimization

**Data Processing (`core/data_processing.py`)**
- Sample processing and footprint analysis
- Multiprocessing coordination
- Integration with FiberHMM functions

**File I/O (`core/file_io.py`)**
- BED file reading and parsing
- Pickle file handling for large datasets
- TSV file integration for external data
- Filename parsing for SNP information

**Statistics (`analysis/statistics.py`)**
- P-value calculation using precomputed null distributions
- Benjamini-Hochberg FDR correction
- Statistical significance testing

**Visualization (`visualization/plots.py`)**
- Heatmap generation with customizable parameters
- Multi-panel plotting for position groups
- Legend and metadata integration

## Command-Line Interface

The package provides multiple commands for different stages of analysis:

```bash
# View all available commands
python -m fiberseq_MPRA --help

# Get help for specific commands
python -m fiberseq_MPRA main --help
python -m fiberseq_MPRA generate-control --help
python -m fiberseq_MPRA generate-null --help
```

### Main Analysis Command

Run the primary footprint analysis with pre-generated control and null data:

```bash
python -m fiberseq_MPRA main [arguments]
```

### Control Data Generation Command

Generate control data from WT BED files:

```bash
python -m fiberseq_MPRA generate-control [arguments]
```

### Null Distribution Generation Command

Generate null distribution statistics for statistical testing:

```bash
python -m fiberseq_MPRA generate-null [arguments]
```

## Main Analysis Arguments

### Required Arguments

| Argument | Description |
|----------|-------------|
| `--input-dir` | Directory containing BED files to process |
| `--control-pkl` | Path to pickled control dataframe |
| `--null-means-pkl` | Path to pickled null distribution means |
| `--null-stds-pkl` | Path to pickled null distribution standard deviations |
| `--output-dir` | Directory for output plots |

## Preprocessing Commands

### Control Data Generation

Generate control data from WT BED files for use as baseline comparison:

#### Required Arguments
| Argument | Description |
|----------|-------------|
| `--input-bed` | Path to WT BED file from FiberHMM |
| `--output` | Output path for control pickle file |

#### Main Analysis Optional Arguments
| Argument | Default | Description |
|----------|---------|-------------|
| `--ref-seq-length` | 4718 | Reference sequence length |
| `--subsample-size` | 5000 | Number of reads per subsample |
| `--num-iterations` | 1000 | Number of iterations for averaging |
| `--row-min` | None | Minimum footprint size |
| `--row-max` | None | Maximum footprint size |
| `--col-min` | None | Minimum genomic position |
| `--col-max` | None | Maximum genomic position |
| `--bin-size` | None | Bin size for footprint sizes |
| `--processes` | Auto | Number of processes for parallel processing |
| `--parallel` | False | Use parallel processing |

#### Example Usage
```bash
# Basic control data generation
python -m fiberseq_MPRA generate-control \
    --input-bed WT_control.bed \
    --output control.pkl \
    --parallel

# With specific parameters
python -m fiberseq_MPRA generate-control \
    --input-bed WT_control.bed \
    --output control.pkl \
    --ref-seq-length 4718 \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --subsample-size 5000 \
    --num-iterations 1000 \
    --processes 8 \
    --parallel
```

### Null Distribution Generation

Generate null distribution statistics for statistical significance testing:

#### Required Arguments
| Argument | Description |
|----------|-------------|
| `--input-bed` | Path to control BED file from FiberHMM |
| `--output-means` | Output path for null means pickle file |
| `--output-stds` | Output path for null standard deviations pickle file |

#### Optional Arguments
| Argument | Default | Description |
|----------|---------|-------------|
| `--ref-seq-length` | 4718 | Reference sequence length |
| `--subsample-size` | 5000 | Number of reads per subsample |
| `--num-iterations` | 1000 | Number of iterations (use 10000+ for precise p-values) |
| `--row-min` | None | Minimum footprint size |
| `--row-max` | None | Maximum footprint size |
| `--col-min` | None | Minimum genomic position |
| `--col-max` | None | Maximum genomic position |
| `--bin-size` | None | Bin size for footprint sizes |
| `--processes` | Auto | Number of processes for parallel processing |
| `--parallel` | False | Use parallel processing |

#### Example Usage
```bash
# Basic null distribution generation
python -m fiberseq_MPRA generate-null \
    --input-bed WT_control.bed \
    --output-means null_means.pkl \
    --output-stds null_stds.pkl \
    --parallel

# For high-precision p-values
python -m fiberseq_MPRA generate-null \
    --input-bed WT_control.bed \
    --output-means null_means.pkl \
    --output-stds null_stds.pkl \
    --num-iterations 10000 \
    --parallel
```

#### Data Processing Options

| Argument | Default | Description |
|----------|---------|-------------|
| `--ref-seq-length` | 4718 | Length of reference sequence |
| `--row-min` | 1 | Minimum footprint size |
| `--row-max` | 400 | Maximum footprint size |
| `--col-min` | 3000 | Minimum position in analysis window |
| `--col-max` | 3600 | Maximum position in analysis window |
| `--bin-size` | 10 | Bin size for footprint sizes |
| `--min-coverage` | None | Minimum reads required per BED file |

#### Visualization Options

| Argument | Default | Description |
|----------|---------|-------------|
| `--vmin` | 2 | Minimum value for heatmap color scale |
| `--vmax` | 10 | Maximum value for heatmap color scale |
| `--xticks` | 50 | Interval for x-axis ticks |
| `--cmap` | "magma" | Colormap for heatmaps |
| `--plot-wt` | False | Plot WT enrichment (default: variant) |
| `--plot-both` | False | Plot both WT and variant enrichment |

#### Statistical Options

| Argument | Default | Description |
|----------|---------|-------------|
| `--apply-fdr` | False | Apply Benjamini-Hochberg FDR correction |
| `--fdr-threshold` | 0.05 | FDR threshold for significance |

#### Performance Options

| Argument | Default | Description |
|----------|---------|-------------|
| `--processes` | Auto | Number of processes for parallel processing |
| `--no-mp` | False | Disable multiprocessing |

#### External Data Integration

| Argument | Default | Description |
|----------|---------|-------------|
| `--tsv-file` | None | TSV file with log2-FC values for display |
| `--metadata-pkl` | None | Metadata file with dimension information |

## Python API

### High-Level Interface

```python
from footprint_analysis.utils.helpers import process_and_plot_grouped_samples

# Process samples and generate plots
process_and_plot_grouped_samples(
    input_directory="./bed_files",
    control_pickle_path="./control.pkl",
    null_means_dict_path="./null_means.pkl",
    null_stds_dict_path="./null_stds.pkl",
    output_directory="./results",
    plot_both=True,
    apply_fdr=True
)
```

### Core Functions

```python
from footprint_analysis.core.file_io import load_analysis_dictionaries
from footprint_analysis.analysis.statistics import calculate_pvalues_one_tailed_dict
from footprint_analysis.visualization.plots import plot_fp_heatmap

# Load data
control_df, means_dict, stds_dict = load_analysis_dictionaries(
    control_pkl_path, means_pkl_path, stds_pkl_path
)

# Calculate p-values
pvalues = calculate_pvalues_one_tailed_dict(
    enrichment_df, means_dict, stds_dict, apply_fdr=True
)

# Create heatmap
fig, ax = plot_fp_heatmap(
    pvalues, vmin=2, vmax=10, title="Footprint Enrichment"
)
```

### File Processing

```python
from footprint_analysis.core.file_io import parse_bed_filename, read_values_from_tsv

# Parse BED filename
original_pos, genomic_pos, ref_base, var_base, is_merged, _, _ = parse_bed_filename(
    "3188_G_T_single_fp.bed"
)

# Read TSV data
log2fc_data = read_values_from_tsv("log2fc_values.tsv")
```

## Input File Formats

### BED Files

BED files should contain footprint data with the following expected format:

```
chr1    1000    1150    read_1    100    +    1000    150    0,150    1    150,    0,
chr1    2000    2300    read_2    200    +    2000    300    0,300    1    300,    0,
```

**Filename Convention:**
- Single SNPs: `{position}_{ref_base}_{var_base}_single_fp.bed`
- Merged positions: `merged_{pos1}_{pos2}_fp.bed`

Example filenames:
- `3188_G_T_single_fp.bed`
- `merged_3239_3242_fp.bed`

### Control Data (Pickle Files)

**Control DataFrame** (`control.pkl`):
- Pandas DataFrame with footprint size bins as rows and positions as columns
- Contains baseline footprint frequencies
- Shape typically (40, 600) for 40 size bins and 600 positions

**Null Statistics** (`null_means.pkl`, `null_stds.pkl`):
- Python dictionaries with (row, column) keys
- Pre-computed null distribution statistics for each position/size combination
- Used for p-value calculation

### TSV Files (Optional)

External data files with log2 fold-change values:

```
chromosome    position    Ref    Alt    Tags    DNA    RNA    Value    P-Value
chr1         11089544     G      T      tag1    1.2    0.8    2.5      0.001
chr1         11089532     A      C      tag2    1.5    1.1   -1.3      0.05
```

Required columns: `position`, `Ref`, `Alt`, `Value`
Optional columns: `P-Value` for additional statistical information

## Output Files

### Heatmap Plots

Generated PNG files with descriptive names:
- `position_{genomic_pos}_{ref}_{var}_comparison.png`
- `position_{genomic_pos}_merged_{pos1}_{pos2}_comparison.png`

### Plot Features

- **Color scale**: -log10(p-value) with customizable range
- **SNP indicators**: White dashed lines showing variant positions
- **Legends**: Read counts, log2-FC values, and p-values when available
- **Multi-panel layouts**: WT vs variant comparisons
- **FDR annotations**: When FDR correction is applied

### Directory Structure

```
results/
├── position_11089544_C_A_comparison.png
├── position_11089532_T_G_comparison.png
└── position_11089482_G_C_comparison.png
```

## Configuration Options

### Analysis Parameters

**Sequence Parameters:**
- `ref_seq_length`: Length of the reference plasmid sequence
- `row_range`: Range of footprint sizes to analyze
- `col_range`: Genomic region of interest

**Binning Parameters:**
- `bin_size`: Groups footprint sizes into bins for analysis
- Recommended: 10 bp bins for good resolution vs noise balance

**Quality Control:**
- `min_coverage`: Exclude samples with insufficient reads
- Helps maintain analysis quality and statistical power

### Statistical Parameters

**P-value Calculation:**
- Uses pre-computed null distributions for efficiency
- One-tailed tests for enrichment significance
- Handles multiple testing burden

**FDR Correction:**
- Benjamini-Hochberg procedure for multiple testing correction
- Adjustable significance threshold (default: 0.05)
- Automatically adjusts visualization parameters

### Visualization Parameters

**Color Mapping:**
- `vmin`/`vmax`: Control dynamic range of heatmaps
- `cmap`: Choose from matplotlib colormaps
- Recommended: "magma", "viridis", "plasma"

**Layout Options:**
- `plot_both`: Compare WT and variant side-by-side
- `xticks`: Control x-axis label density
- Automatic legend positioning and formatting

## Performance Optimization

### Multiprocessing

The package supports parallel processing for both data processing and visualization:

```python
# Automatic CPU detection
process_and_plot_grouped_samples(..., use_multiprocessing=True)

# Manual process specification
process_and_plot_grouped_samples(..., n_processes=8)

# Disable for debugging
process_and_plot_grouped_samples(..., use_multiprocessing=False)
```

### Memory Management

**Efficient Data Structures:**
- Dictionary-based null statistics for fast lookups
- Lazy loading of BED files
- Automatic garbage collection

**Large Dataset Handling:**
- Streaming BED file processing
- Chunk-based analysis for memory efficiency
- Progress tracking with tqdm

### Performance Benchmarks

**Typical Performance (8-core system):**
- Small datasets (5 samples, 100 reads): < 5 seconds
- Medium datasets (10 samples, 500 reads): < 30 seconds  
- Large datasets (20+ samples, 1000+ reads): < 5 minutes

**Memory Usage:**
- Base processing: < 500 MB
- Large datasets: < 2 GB peak usage
- Scales linearly with number of positions analyzed

## Troubleshooting

### Common Issues

**Import Errors:**
```bash
# Solution: Install package in development mode
pip install -e .

# Or set PYTHONPATH
export PYTHONPATH="/path/to/fiberseq_MPRA:$PYTHONPATH"
```

**FiberHMM Integration Issues:**
```bash
# Check if FiberHMM_functions.py is found
python -c "from fiberseq_MPRA.core.fiberhmm_integration import test_fiberhmm_import; test_fiberhmm_import()"
```ONPATH"
```

**FiberHMM Integration Issues:**
```bash
# Check if FiberHMM_functions.py is found
python -c "from footprint_analysis.core.fiberhmm_integration import test_fiberhmm_import; test_fiberhmm_import()"
```

**Memory Issues:**
- Reduce dataset size for testing
- Use `--no-mp` to disable multiprocessing
- Check available RAM with system monitor

**Visualization Issues:**
```bash
# Set non-interactive backend
export MPLBACKEND=Agg
```

### Debug Mode

Enable verbose output for troubleshooting:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Performance Issues

**Slow Processing:**
- Enable multiprocessing with `--processes`
- Check disk I/O performance
- Verify sufficient RAM availability

**Large Output Files:**
- Adjust `vmin`/`vmax` to reduce color complexity
- Use compressed PNG format
- Consider SVG for vector graphics

## Examples

## Complete Workflow Examples

### Example 1: Complete Pipeline from WT BED File

```bash
# Step 1: Generate control data
python -m fiberseq_MPRA generate-control \
    --input-bed WT_fiber_seq.bed \
    --output data/control.pkl \
    --ref-seq-length 4718 \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --subsample-size 5000 \
    --num-iterations 1000 \
    --parallel

# Step 2: Generate null distributions
python -m fiberseq_MPRA generate-null \
    --input-bed WT_fiber_seq.bed \
    --output-means data/null_means.pkl \
    --output-stds data/null_stds.pkl \
    --ref-seq-length 4718 \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --subsample-size 5000 \
    --num-iterations 1000 \
    --parallel

# Step 3: Run main analysis
python -m fiberseq_MPRA main \
    --input-dir variant_bed_files/ \
    --control-pkl data/control.pkl \
    --null-means-pkl data/null_means.pkl \
    --null-stds-pkl data/null_stds.pkl \
    --output-dir results/ \
    --row-min 1 --row-max 400 \
    --col-min 3000 --col-max 3600 \
    --bin-size 10 \
    --plot-both \
    --apply-fdr \
    --processes 8
```

### Example 2: Basic SNP Analysis

```bash
# Analyze SNPs in a specific genomic region
python -m fiberseq_MPRA main \
    --input-dir ./snp_beds \
    --control-pkl ./controls/control_background.pkl \
    --null-means-pkl ./nulls/means.pkl \
    --null-stds-pkl ./nulls/stds.pkl \
    --output-dir ./results/basic_analysis \
    --col-min 3000 --col-max 3600 \
    --plot-both
```

### Example 3: High-Resolution Analysis

```bash
# Generate high-precision null distributions
python -m fiberseq_MPRA generate-null \
    --input-bed WT_control.bed \
    --output-means high_precision_means.pkl \
    --output-stds high_precision_stds.pkl \
    --num-iterations 100000 \
    --parallel

# Fine-grained analysis with small bins
python -m fiberseq_MPRA main \
    --input-dir ./data/high_res_beds \
    --control-pkl ./data/control.pkl \
    --null-means-pkl high_precision_means.pkl \
    --null-stds-pkl high_precision_stds.pkl \
    --output-dir ./results/high_resolution \
    --bin-size 5 \
    --row-min 50 --row-max 200 \
    --vmin 1 --vmax 15 \
    --apply-fdr
```

### Example 4: Integration with External Data

```bash
# Include log2-FC values from MPRA experiment
python -m fiberseq_MPRA main \
    --input-dir ./mpra_beds \
    --control-pkl ./mpra_control.pkl \
    --null-means-pkl ./nulls/mpra_means.pkl \
    --null-stds-pkl ./nulls/mpra_stds.pkl \
    --output-dir ./results/mpra_analysis \
    --tsv-file ./mpra_log2fc_results.tsv \
    --apply-fdr --fdr-threshold 0.01 \
    --min-coverage 100
```

### Example 5: Python API Usage

```python
# Complete workflow using Python API
from fiberseq_MPRA.preprocessing.control_generator import generate_control_data_parallel
from fiberseq_MPRA.preprocessing.null_generator import generate_null_statistics_parallel
from fiberseq_MPRA.utils.helpers import process_and_plot_grouped_samples
from fiberseq_MPRA.core.file_io import read_ft_data_single
import pandas as pd

# Step 1: Load WT data
wt_df = read_ft_data_single('WT_control.bed')

# Step 2: Generate control data
control_df = generate_control_data_parallel(
    wt_df,
    num_iterations=1000,
    subsample_size=5000,
    ref_seq_length=4718,
    row_range=(1, 400),
    col_range=(3000, 3600),
    bin_size=10
)

# Step 3: Generate null statistics
means_dict, stds_dict, shape = generate_null_statistics_parallel(
    wt_df,
    num_iterations=1000,
    subsample_size=5000,
    ref_seq_length=4718,
    row_range=(1, 400),
    col_range=(3000, 3600),
    bin_size=10
)

# Step 4: Save preprocessing results
control_df.to_pickle('control.pkl')
import pickle
with open('null_means.pkl', 'wb') as f:
    pickle.dump(means_dict, f)
with open('null_stds.pkl', 'wb') as f:
    pickle.dump(stds_dict, f)

# Step 5: Run main analysis
process_and_plot_grouped_samples(
    input_directory='./variant_bed_files',
    control_pickle_path='control.pkl',
    null_means_dict_path='null_means.pkl', 
    null_stds_dict_path='null_stds.pkl',
    output_directory='./results',
    row_range=(1, 400),
    col_range=(3000, 3600),
    bin_size=10,
    plot_both=True,
    apply_fdr=True,
    use_multiprocessing=True
)
```

```python
from footprint_analysis.visualization.plots import plot_fp_heatmap
import matplotlib.pyplot as plt

# Create custom heatmap
fig, ax = plot_fp_heatmap(
    pvalue_df,
    vmin=0, vmax=20,
    cmap='plasma',
    title='Custom SNP Analysis',
    snp_position=188,
    snp_ref_base='G',
    snp_var_base='T',
    read_count=1500,
    output_directory='./custom_plots'
)

# Add custom annotations
ax.axhline(y=20, color='white', linestyle=':', alpha=0.7)
ax.text(200, 25, 'Binding Site', color='white', fontsize=12)

plt.tight_layout()
plt.savefig('./custom_plots/annotated_heatmap.png', dpi=300)
```

## API Reference

### Core Functions

#### `process_and_plot_grouped_samples()`

Main orchestration function for complete analysis pipeline.

**Parameters:**
- `input_directory` (str): Path to BED files
- `control_pickle_path` (str): Path to control data
- `null_means_dict_path` (str): Path to null distribution means
- `null_stds_dict_path` (str): Path to null distribution stds
- `output_directory` (str): Output directory for plots
- `row_range` (tuple): (min, max) footprint sizes
- `col_range` (tuple): (min, max) genomic positions
- `bin_size` (int): Footprint size binning
- `vmin`, `vmax` (float): Heatmap color scale limits
- `plot_both` (bool): Plot WT and variant enrichment
- `apply_fdr` (bool): Apply FDR correction
- `use_multiprocessing` (bool): Enable parallel processing

#### `generate_control_data_parallel()`

Generate control data from WT BED files using parallel processing.

**Parameters:**
- `input_df` (pd.DataFrame): WT BED dataframe
- `num_iterations` (int): Number of iterations for averaging
- `subsample_size` (int): Number of reads per subsample
- `ref_seq_length` (int): Reference sequence length
- `row_range` (tuple): (min, max) footprint sizes
- `col_range` (tuple): (min, max) genomic positions
- `bin_size` (int): Footprint size binning
- `num_processes` (int): Number of parallel processes

**Returns:**
- `pd.DataFrame`: Average footprint distribution for control

#### `generate_null_statistics_parallel()`

Generate null distribution statistics using parallel processing.

**Parameters:**
- `input_df` (pd.DataFrame): Control BED dataframe
- `num_iterations` (int): Number of iterations
- `subsample_size` (int): Number of reads per subsample
- `ref_seq_length` (int): Reference sequence length
- `row_range` (tuple): (min, max) footprint sizes
- `col_range` (tuple): (min, max) genomic positions
- `bin_size` (int): Footprint size binning
- `num_processes` (int): Number of parallel processes

**Returns:**
- `tuple`: (means_dict, stds_dict, shape) for statistical testing

#### `calculate_pvalues_one_tailed_dict()`

Calculate enrichment p-values using precomputed null distributions.

**Parameters:**
- `enrichment_df` (pd.DataFrame): Enrichment values
- `null_means_dict` (dict): Null distribution means
- `null_stds_dict` (dict): Null distribution standard deviations
- `apply_fdr` (bool): Apply FDR correction
- `fdr_threshold` (float): Significance threshold

**Returns:**
- `pd.DataFrame`: -log10(p-values) for enrichment

#### `plot_fp_heatmap()`

Generate footprint enrichment heatmap.

**Parameters:**
- `df` (pd.DataFrame): Data for heatmap
- `vmin`, `vmax` (float): Color scale limits
- `cmap` (str): Matplotlib colormap
- `title` (str): Plot title
- `xticks` (int): X-axis tick interval
- `snp_position` (int): SNP position for indicator line
- `read_count` (int): Number of reads for legend

**Returns:**
- `tuple`: (figure, axis) objects

#### `parse_bed_filename()`

Extract SNP information from BED filename.

**Parameters:**
- `filename` (str): BED filename

**Returns:**
- `tuple`: (original_pos, genomic_pos, ref_base, var_base, is_merged, second_pos, second_genomic)

### File I/O Functions

#### `load_analysis_dictionaries()`

Load all required data files for analysis.

**Parameters:**
- `control_pickle_path` (str): Control data path
- `null_means_dict_path` (str): Null means path
- `null_stds_dict_path` (str): Null stds path
- `metadata_path` (str, optional): Metadata path

**Returns:**
- `tuple`: (control_df, null_means_dict, null_stds_dict)

#### `read_values_from_tsv()`

Read external log2-FC values from TSV file.

**Parameters:**
- `tsv_file_path` (str): Path to TSV file

**Returns:**
- `dict`: Mapping of (position, ref, alt) to {'log2_fc': value, 'pvalue': value}

### Utility Functions

#### `read_ft_data_single()`

Read a single BED file with FiberHMM format validation.

**Parameters:**
- `bed_file` (str): Path to BED file

**Returns:**
- `pd.DataFrame`: Processed BED dataframe with duplicate removal

#### `format_sample_name()`

Format sample names for display with complemented bases.

**Parameters:**
- `sample_name` (str): Sample name like "3191_G_T"

**Returns:**
- `str`: Formatted name like "C→A"

## Contributing

### Development Setup

```bash
# Clone repository
git clone <repository-url>
cd footprint_analysis

# Install in development mode
pip install -e .

# Install development dependencies
pip install pytest pytest-cov black flake8
```

### Running Tests

```bash
# Run test suite
python -m pytest tests/

# Run with coverage
python -m pytest --cov=footprint_analysis tests/

# Run performance tests
python performance_test_script.py
```

### Code Style

The project follows PEP 8 style guidelines:

```bash
# Format code
black footprint_analysis/

# Check style
flake8 footprint_analysis/
```

### Submitting Changes

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Ensure all tests pass
5. Submit a pull request

## License

This package is released under the MIT License. See LICENSE file for details.

## Citation

If you use this package in your research, please cite:

```
@software{fiberseq_mpra,
  title={Fiberseq MPRA Analysis: A Python Package for SNP Footprint Analysis},
  author={Your Name},
  year={2025},
  url={https://github.com/yourusername/fiberseq_MPRA}
}
```

## Support

For questions, issues, or feature requests:

- Open an issue on GitHub
- Contact the development team
- Check the troubleshooting section above

## Changelog

### Version 1.0.0
- Initial release
- Core footprint analysis functionality
- Multiprocessing support
- FDR correction implementation
- Comprehensive visualization features