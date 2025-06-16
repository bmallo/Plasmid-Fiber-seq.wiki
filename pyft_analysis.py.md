# Plasmid Fiber-seq analysis utility functions

This module provides functions to extract and analyze nucleosome positioning, methylation patterns, and read statistics from Plasmid Fiber-seq data using the pyft package.

## Required Libraries
- **pyft**: Python Fiber Tools for fiber sequencing analysis
- **pysam**: Python interface for SAM/BAM files
- **pandas**: Data manipulation and analysis
- **matplotlib**: Plotting library

## Core Analysis Functions

### Nucleosome Analysis

#### `get_nuc_lengths(fiberbam)`
Extracts nucleosome lengths from all reads in a fiber BAM file.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: All nucleosome lengths across all reads

**Output:** Prints summary statistics including read count, nucleosome count, mean, median, and mode.

#### `get_nuc_lengths_by_nuc_count(samfile)`
Groups nucleosome lengths by nucleosome count per read using BAM tags.

**Parameters:**
- `samfile`: pysam.AlignmentFile object

**Returns:**
- `dict`: Dictionary with nucleosome counts as keys and lists of lengths as values

**Requirements:** Fiber-seq BAM file containing 'nc' tag (nucleosome count, add using add_nc_tag.py)
 
#### `get_npr(fiberbam)`
Calculates nucleosomes per read (NPR) statistics.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: Number of nucleosomes per read for each read

**Output:** Prints read count, mean NPR, and mode.

### Read Statistics

#### `get_read_lengths(fiberbam)`
Extracts read length statistics from the BAM file.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: Read lengths for all reads

**Output:** Prints summary statistics including read count, mean, median, and mode.

#### `get_bpn(fiberbam)`
Calculates base pairs per nucleosome (BPN) for each read.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: BPN values for reads with nucleosomes

**Output:** Prints summary statistics including read count, mean, median, and mode.

**Note:** Skips reads with zero nucleosomes.

### Methylation Analysis

#### `get_percent_methylated(fiberbam)`
Calculates the percentage of methylated sites (m6A) relative to AT content.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: Percentage methylation for each read

**Formula:** `(m6A count) / (A + T count)`

### MSP (Methylation-Sensitive Patches) Analysis

#### `get_msp_lengths(fiberbam)`
Extracts MSP length statistics from fiber sequencing data.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: All MSP lengths across all reads

**Output:** Prints summary statistics including read count, mean, median, and mode.

#### `get_msp_counts(fiberbam)`
Counts MSPs per read.

**Parameters:**
- `fiberbam`: pyft Fiberbam object

**Returns:**
- `list`: Number of MSPs per read

**Output:** Prints summary statistics including read count, mean, median, and mode.

## Utility Functions

### `analyze_bam(input_bam, analysis_module)`
Generic wrapper function for running analysis modules on BAM files.

**Parameters:**
- `input_bam` (str): Full path to the input BAM file
- `analysis_module` (function): Analysis function to apply (e.g., `get_nuc_lengths`)

**Returns:**
- Result from the specified analysis module

**Example Usage:**
```python
# Analyze nucleosome lengths
nuc_lengths = analyze_bam("sample.bam", get_nuc_lengths)

# Analyze read lengths  
read_lengths = analyze_bam("sample.bam", get_read_lengths)
```

### `get_npr_df(bamfile)`
Creates a comprehensive DataFrame with nucleosome per read statistics.

**Parameters:**
- `bamfile` (str): Path to BAM file

**Returns:**
- `pandas.DataFrame`: DataFrame with columns:
  - `read_length`: Length of each read
  - `nucleosome_count`: Number of nucleosomes per read
  - `nucleosome_lengths`: List of nucleosome lengths for each read
  - `mean_nucleosome_length`: Average nucleosome length per read

**Error Handling:** Handles division by zero and type errors by setting mean to "N/A".

## Usage Examples

```python
# Basic nucleosome analysis
fiberbam = pyft.Fiberbam("sample.bam")
nuc_lengths = get_nuc_lengths(fiberbam)

# Create comprehensive NPR dataframe
npr_data = get_npr_df("sample.bam")
print(npr_data.head())

# Analyze methylation patterns
methylation_levels = get_percent_methylated(fiberbam)

# Use the generic analyzer
bpn_values = analyze_bam("sample.bam", get_bpn)
```

## Data Requirements

### BAM File Tags
Some functions require specific BAM tags:
- **'nc'**: Nucleosome count per read (add using add_nc_tag.py script)
- **'nl'**: Nucleosome lengths (list) (default in fiber-seq BAM files)

## Output Format

Most analysis functions print summary statistics to stdout in the format:
```
read_count = X, nuc_count = Y, mean = Z, median = A, mode = B
```

Functions return lists or dictionaries that can be used for further analysis or visualization.

## Notes

- All length measurements are in base pairs
- Statistical calculations use Python's `statistics` module