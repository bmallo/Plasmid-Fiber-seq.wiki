# precompute_null_stats.py

## Overview

`precompute_null_stats.py` is a Python script designed to precompute and store statistical metrics (means and standard deviations) from null distribution data. This precomputation approach optimizes performance for downstream applications that need to repeatedly access these statistical values.

The script reads a pickled pandas DataFrame where each cell contains a null distribution (typically an array or list of values), calculates the mean and standard deviation of each distribution, and saves these values in separate dictionary files for efficient lookup.

## Requirements

- Python 3.6 or higher
- Required packages:
  - pandas
  - numpy
  - argparse (standard library)
  - os (standard library)
  - time (standard library)
  - pickle (standard library)

## Installation

No installation is required beyond ensuring that the required packages are available in your Python environment.

```bash
pip install pandas numpy
```

## Usage

### Command Line Interface

```bash
python precompute_null_stats.py PATH_TO_NULL_DISTRIBUTION [--output-dir OUTPUT_DIRECTORY]
```

#### Arguments

- `PATH_TO_NULL_DISTRIBUTION`: (Required) Path to the pickled pandas DataFrame containing null distributions
- `--output-dir OUTPUT_DIRECTORY`: (Optional) Directory where output files will be saved. If not specified, files will be saved in the same directory as the input file.

### Example

```bash
# Basic usage
python precompute_null_stats.py data/null_distributions.pkl

# Specify output directory
python precompute_null_stats.py data/null_distributions.pkl --output-dir results/precomputed_stats
```

## Input Format

The script expects a pickled pandas DataFrame where:
- Each cell contains a null distribution (typically a numpy array or list of numeric values)
- The DataFrame's index and columns define the coordinates for each distribution

Example input DataFrame structure:
```
             Feature1       Feature2       ...
Condition1   [values...]    [values...]    ...
Condition2   [values...]    [values...]    ...
...          ...            ...            ...
```

## Output Files

The script generates three pickled files:

1. **Means Dictionary**: Contains the mean value for each cell
   - Filename format: `{original_filename}_means_dict_{timestamp}.pkl`
   - Dictionary structure: `{(row, col): mean_value, ...}`

2. **Standard Deviations Dictionary**: Contains the standard deviation for each cell
   - Filename format: `{original_filename}_stds_dict_{timestamp}.pkl`
   - Dictionary structure: `{(row, col): std_value, ...}`

3. **Metadata**: Contains information about the original DataFrame dimensions
   - Filename format: `{original_filename}_metadata_{timestamp}.pkl`
   - Dictionary structure: 
     ```python
     {
         'index': [list of row indices],
         'columns': [list of column names],
         'shape': (num_rows, num_columns)
     }
     ```

The timestamp format is `YYYYMMDD-HHMMSS` to ensure uniqueness and traceability.

## Return Values

The `precompute_null_stats_as_dict` function returns a tuple of three strings:
- Path to the means dictionary file
- Path to the standard deviations dictionary file
- Path to the metadata file

## Function Details

### `precompute_null_stats_as_dict(null_distribution_pickle_path, output_dir=None)`

Precomputes statistical metrics for each cell in the null distribution DataFrame.

**Parameters:**
- `null_distribution_pickle_path` (str): Path to the pickled DataFrame containing null distributions
- `output_dir` (str, optional): Directory to save the pickled dictionaries. If None, uses the input file's directory.

**Returns:**
- Tuple of file paths: `(means_dict_path, stds_dict_path, metadata_path)`

**Process:**
1. Loads the null distribution DataFrame from the pickle file
2. Calculates mean and standard deviation for each cell
3. Creates a metadata dictionary with dimension information
4. Saves all dictionaries as pickle files with timestamped filenames
5. Returns the paths to the saved files

## Error Handling

The script includes comprehensive error handling:
- Informative error messages for file loading failures
- Creation of output directories if they don't exist
- Proper exit codes (0 for success, 1 for error)

## Performance Considerations

- For large DataFrames, this script may require significant memory as it processes each cell individually
- The precomputation tradeoff increases upfront processing time to reduce downstream lookup time
- Consider running with increased memory allocation for very large datasets

## Use Cases

This script is particularly useful for:
- Preprocessing null distributions for statistical testing
- Preparing lookup tables for rapid z-score calculations
- Creating reference datasets for permutation testing
- Optimizing computational performance for repeated statistical queries

## License

[Add appropriate license information here]