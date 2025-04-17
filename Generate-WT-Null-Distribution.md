# Null Distribution Generation Script Documentation

## Overview

The Null Distribution Generation Script is a specialized Python tool designed to establish a statistical baseline for analyzing differential footprint occupancy in genomic data. It works by generating a null distribution of differences in footprint occupancy between randomly drawn, non-overlapping subsamples from a control dataset. 

Unlike standard analytical approaches, this script empirically determines the background noise level in footprint data by repeatedly measuring differences between equivalent subsamples. The resulting distribution represents the expected random variation in footprint occupancy when no true biological difference exists, enabling statistically rigorous evaluation of experimental results.

## Purpose

This script addresses the challenge of determining when observed differences in footprint occupancy between experimental conditions represent genuine biological effects rather than random sampling variation. By creating a comprehensive null distribution from a control dataset, researchers can:

1. Calculate p-values and z-scores for observed differences
2. Establish statistical significance thresholds
3. Control for false discovery in multi-hypothesis testing
4. Account for position-specific and footprint size-specific variability

## Key Features

- Support for both sequential and parallel processing
- Configurable subsample size and iteration count
- Flexible filtering options for footprint sizes and positions
- Progress tracking with estimated completion time
- Comprehensive command-line interface
- Built-in error handling and output directory creation

## Dependencies

The script requires the following Python libraries:
- pandas
- numpy
- tqdm (for progress bars)
- multiprocessing (for parallel processing)
- argparse (for command-line argument parsing)
- FiberHMM_functions (custom module with genomic analysis functions)

## Input

The primary input is a BED file containing footprint data from FiberHMM. The BED file should contain at least the following columns:
- chromosome (chrom)
- start position (start)
- end position (end)
- name
- block starts (blockStarts)
- block sizes (blockSizes)

## Processing Pipeline

1. **Data Loading**: Reads and preprocesses the BED file, filtering out invalid entries and removing duplicate reads
2. **Subsampling**: For each iteration, randomly selects two non-overlapping subsets of reads
3. **Footprint Extraction**: Processes each subsample to identify circular reads and extract footprint information
4. **Normalization**: Calculates the proportion of reads at each footprint size and position
5. **Difference Calculation**: Computes the difference between the two normalized subsamples
6. **Distribution Collection**: Repeats the process many times to build a comprehensive null distribution
7. **Output**: Saves the final distribution as a pickle file

## Functions

### `read_ft_data_single(bed_file)`
Loads and preprocesses a BED file containing footprint data.

**Parameters:**
- `bed_file` (str): Path to the BED file

**Returns:**
- DataFrame containing preprocessed BED data

### `get_subsampled_delta_df(input_df, subsample_size, ref_seq_length, row_range, col_range, bin_size)`
Takes two non-overlapping random subsamples and calculates the difference in footprint occupancy.

**Parameters:**
- `input_df` (DataFrame): The BED DataFrame
- `subsample_size` (int, default=5000): Number of reads per subsample
- `ref_seq_length` (int, default=4718): Length of the reference sequence
- `row_range` (tuple or None): Range of rows to include
- `col_range` (tuple or None): Range of columns to include
- `bin_size` (int or None): Bin size for footprint sizes

**Returns:**
- DataFrame containing differences in proportions between the two subsamples

### `process_single_iteration(bed_df, subsample_size, ref_seq_length, row_range, col_range, bin_size, iteration_idx=None)`
Processes a single iteration of the delta calculation for parallel processing.

**Parameters:**
- `bed_df` (DataFrame): The BED DataFrame
- Other parameters: Same as `get_subsampled_delta_df`
- `iteration_idx` (int, optional): Index of the iteration

**Returns:**
- DataFrame containing differences for this iteration

### `collect_delta_df_samples(...)`
Processes multiple iterations sequentially and collects the results.

**Parameters:**
- `input_df` (DataFrame): The BED DataFrame
- `num_iterations` (int, default=1000): Number of iterations to perform
- `subsample_size` (int, default=5000): Number of reads per subsample
- `ref_seq_length` (int, default=4718): Length of the reference sequence
- `row_range` (tuple, default=None): Range of rows to include
- `col_range` (tuple, default=None): Range of columns to include
- `bin_size` (int, default=None): Bin size for footprint sizes

**Returns:**
- DataFrame containing lists of differences across all iterations

### `collect_delta_df_samples_parallel(...)`
Parallel version of `collect_delta_df_samples` that distributes iterations across multiple processes.

**Parameters:**
- Same as `collect_delta_df_samples`, plus:
- `num_processes` (int, optional): Number of processes to use

**Returns:**
- Same as `collect_delta_df_samples`

### `main()`
Main function to execute the null distribution generation workflow.

## Command-Line Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--sample_path` | Path to FiberHMM BED file | (Required) |
| `--output` | Output file path | (Required) |
| `--ref_seq_length` | Reference sequence length | 4718 |
| `--subsample_size` | Size of each subsample | 5000 |
| `--num_iterations` | Number of iterations | 100 (10,000 recommended for p-values to 0.001) |
| `--row_min` | Minimum row value | None |
| `--row_max` | Maximum row value | None |
| `--col_min` | Minimum column value | None |
| `--col_max` | Maximum column value | None |
| `--bin_size` | Bin size for footprint sizes | None |
| `--num_processes` | Number of processes to use | CPU count |
| `--parallel` | Use parallel processing | False |

## Usage Example

```bash
python null_distribution.py \
  --sample_path /path/to/control_sample.bed \
  --output results/null_distribution.pkl \
  --ref_seq_length 4718 \
  --subsample_size 5000 \
  --num_iterations 1000 \
  --row_min 10 \
  --row_max 50 \
  --col_min 100 \
  --col_max 200 \
  --bin_size 10 \
  --num_processes 4 \
  --parallel
```

## Output

The script produces a pickle file containing a pandas DataFrame where:
- Rows represent footprint sizes (optionally filtered by `row_range`)
- Columns represent genomic positions (optionally filtered by `col_range`)
- Each cell contains a list of difference values from all iterations, forming the null distribution

## Statistical Applications

The null distribution can be used to:
1. Calculate the mean and standard deviation for each position/size combination
2. Convert observed differences to z-scores: `z = (observed_diff - null_mean) / null_std`
3. Calculate p-values from the empirical distribution or from the z-scores
4. Apply multiple testing correction (e.g., Benjamini-Hochberg) to control false discovery rate

## Performance Considerations

- For p-values of 0.001 or smaller, at least 10,000 iterations are recommended
- For large datasets or many iterations, use the `--parallel` flag to enable multi-process execution
- The `--num_processes` parameter can be adjusted based on available computing resources
- Progress bars provide real-time feedback on processing status and estimated completion time

## Related Components

This script relies on external functions from the FiberHMM_functions module, including:
- `grab_circular_reads`: Identifies circular reads in the dataset
- `prep_dfs_for_subtraction`: Transforms footprint data into count matrices
- `filter_fp_df`: Filters footprint data based on size and position criteria

## Author Information

- **Author**: Ben Mallory
- **Last Updated**: March 15, 2025
- **Institution**: (Implied) Stergachis Lab