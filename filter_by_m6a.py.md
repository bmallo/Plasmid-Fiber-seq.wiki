# filter_by_m6a.py

A Python script for filtering reads from Fiber-seq BAM files based on the percent of m6a methylation.

## Features

- **Methylation-based filtering**: Filter reads by m6A methylation percentage
- **Chromosome-specific filtering**: Optionally filter by specific chromosomes
- **Comprehensive tracking**: Track filtering parameters in output BAM header
- **Progress tracking**: Real-time progress bars
- **Robust error handling**: Input validation and dependency checking

## Dependencies

- Python 3.6+
- samtools (must be in PATH)
- Required Python packages:
  - `pyft` (for fiber-seq data handling)
  - `pysam` (for BAM header operations)
  - `tqdm` (for progress bars)

## Usage

### Basic Usage

```bash
python filter_by_m6a.py input.bam output.bam
```

### Command Line Options

```
python filter_by_m6a.py [-h] [--chromosomes CHROMOSOMES] 
                        [--methylation_range MIN MAX] [--skip_header] 
                        [--verbose] input_bam_path output_bam_path
```

#### Required Arguments
- `input_bam_path`: Path to the input BAM file
- `output_bam_path`: Path to the output BAM file

#### Optional Arguments
- `--chromosomes`: Comma-separated list of chromosomes to include (default: all)
- `--methylation_range MIN MAX`: Methylation percentage range (default: 0.1 1.0)
- `--skip_header`: Skip adding enhanced command information to BAM header (use if BAM file is large)
- `--verbose, -v`: Enable verbose logging output
- `--help, -h`: Show help message and exit

## Examples

### Filter by methylation range only
```bash
# Keep reads with 10-100% methylation (default)
python filter_by_m6a.py input.bam output.bam

# Keep reads with 5-80% methylation
python filter_by_m6a.py input.bam output.bam --methylation_range 0.05 0.8
```

### Filter by specific chromosomes
```bash
# Keep only chr1 and chr2
python filter_by_m6a.py input.bam output.bam --chromosomes chr1,chr2

# Keep autosomes only
python filter_by_m6a.py input.bam output.bam --chromosomes chr1,chr2,chr3,chr4,chr5,chr6,chr7,chr8,chr9,chr10,chr11,chr12,chr13,chr14,chr15,chr16,chr17,chr18,chr19,chr20,chr21,chr22
```

### Combine filters with verbose output
```bash
python filter_by_m6a.py input.bam output.bam \
    --chromosomes chr1,chr2,chr3 \
    --methylation_range 0.2 0.9 \
    --verbose
```

### Skip enhanced header modification (faster for large files)
```bash
python filter_by_m6a.py input.bam output.bam --skip_header
```

### BAM Header Enhancement
By default, the script adds comprehensive provenance information to the output BAM header:

```
@PG	ID:m6a_filter_1	PN:filter_by_m6a.py	VN:1.0	
    CL:python filter_by_m6a.py input.bam output.bam --verbose | 
    PARAMS: input=input.bam; output=output.bam; methylation_range=0.1-1.0 (default); 
    chromosomes=all (default); flags=verbose,enhanced_header; 
    timestamp=2025-06-12_14:30:25; user=researcher; host=bioserver01 | 
    RESULTS: total_reads=1,234,567; passed=456,789; pass_rate=37.02%
```

This includes:
- Original command line
- All parameters used (with default indicators)
- Execution metadata (timestamp, user, host)
- Filtering results summary

## Algorithm Details

### Methylation Calculation
For each read, the methylation percentage is calculated as:
```
methylation_percentage = m6a_sites / (A_count + T_count)
```

Where:
- `m6a_sites`: Number of identified m6A methylation sites
- `A_count + T_count`: Total number of adenine and thymine bases in the read

### Edge Cases
- Reads with no A or T bases are assigned 0% methylation
- Reads are filtered based on both methylation percentage and chromosome (if specified)
- All filters must pass for a read to be included in the output

## Performance Considerations

- **Large files**: The script handles large BAM files efficiently with progress tracking
- **Memory usage**: Processes reads one at a time to minimize memory footprint
- **Header modification**: Uses `samtools reheader` for fast header updates
- **Indexing**: Automatically creates BAM index for output file