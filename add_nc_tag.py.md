# BAM Nucleosome Count Tagger

A Python script that adds nucleosome count tags to BAM files.

## Description

This script processes BAM (Binary Alignment Map) files to add a new tag `nc` (nucleosome count) to each alignment. The nucleosome count is calculated based on the length of the existing `ns` (nucleosome start) tag. This is useful for visualizing reads by nucleosome count in IGV.

## Usage

```bash
python add_nc_tag.py input.bam output.bam
```

### Arguments

- `input.bam`: Path to the input BAM file
- `output.bam`: Path where the output BAM file will be written

## How it works

1. Opens the input BAM file for reading
2. Creates an output BAM file with the same header as the input
3. For each alignment in the input file:
   - Checks if the alignment has an `ns` tag
   - If present, calculates the nucleosome count as the length of the `ns` tag value
   - If absent, sets the nucleosome count to 0
   - Adds the `nc` tag with the calculated count as an integer value
   - Writes the modified alignment to the output file
4. Closes both files

## Output

The output BAM file will contain all original data plus the new `nc` tag for each alignment, representing the nucleosome count based on the `ns` tag length.

## Notes

- The script preserves all existing tags and data in the BAM file
- The `nc` tag is added as an integer type
- Input and output files must be specified as separate files (in-place modification is not supported)