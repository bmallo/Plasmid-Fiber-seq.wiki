<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MPRA Variant-Barcode Tagger</h1>
<p>A Python script for processing plasmid Fiber-seq Massively Parallel Reporter Assay (MPRA) libraries. This script identifies variants in promoter regions, extracts barcodes, and generates comprehensive QC reports.</p>
<h2>Overview</h2>
<p>The MPRA Variant-Barcode Tagger processes BAM files from plasmid Fiber-seq of MPRA libraries. It:</p>
<ol>
<li><strong>Identifies variants</strong> (SNVs, insertions, deletions) in a defined promoter region</li>
<li><strong>Extracts barcodes</strong> from a specified region within each read</li>
<li><strong>Tags reads</strong> with variant and barcode information</li>
<li><strong>Resolves barcode-variant associations</strong> using consensus voting</li>
<li><strong>Generates QC reports</strong> with statistics and diagnostic plots</li>
</ol>
<h2>Installation</h2>
<h3>Dependencies</h3>
<pre><code class="language-bash">pip install pysam matplotlib numpy
</code></pre>
<h3>Requirements</h3>
<ul>
<li>Python 3.8+</li>
<li>PacBio BAM files with <code>=/X</code> CIGAR operations (standard for PacBio HiFi data)</li>
<li>Reference FASTA file (indexed with <code>samtools faidx</code>)</li>
</ul>
<h2>Quick Start</h2>
<pre><code class="language-bash">python mpra_variant_barcode_tagger.py input.bam reference.fasta \
    --promoter-chrom plasmid \
    --promoter-start 100 \
    --promoter-end 500 \
    --barcode-start 3294 \
    --barcode-end 3309
</code></pre>
<h2>Usage</h2>
<h3>Complete Argument Reference</h3>

Argument | Required | Default | Description
-- | -- | -- | --
input_bam | Yes | - | Input BAM file. Should be coordinate-sorted and indexed.
reference_fasta | Yes | - | Reference FASTA file. Must be indexed with samtools faidx.
--promoter-chrom | Yes | - | Chromosome/contig name for the promoter region (must match reference).
--promoter-start | Yes | - | Start position of promoter region (1-based, inclusive).
--promoter-end | Yes | - | End position of promoter region (1-based, inclusive).
--barcode-start | Yes | - | Start position of barcode region (1-based, inclusive).
--barcode-end | Yes | - | End position of barcode region (1-based, inclusive).
--output-dir | No | variant_calling | Base output directory. Will be created if it doesn't exist.
--sample-name | No | Derived from input BAM | Sample name used for output file prefixes. Auto-strips common suffixes like .sorted, _aligned.
--min-base-quality | No | 20 | Minimum Phred-scaled base quality score for variant calls. Variants at positions with quality below this threshold are not called.
--expected-barcode-length | No | 15 | Expected barcode length in base pairs. Used for validation.
--min-barcode-length | No | 13 | Minimum acceptable barcode length. Reads with shorter barcodes (due to indels) are excluded.
--consensus-threshold | No | 0.9 | Minimum proportion (0.0-1.0) of reads required for barcode consensus calling. Barcodes below this threshold are marked as ambiguous.
--top-variants-nucleosome | No | 10 | Number of top variants (by read count) to include in nucleosome distribution plots, in addition to WT.
--expected-variant-types | No | snv,ins,del | Comma-separated list of variant types to include in expected coverage calculation. Options: snv, ins, del.
--no-index | No | False | Flag to skip automatic BAM indexing of output file.
--save-pngs | No | False | Flag to save individual PNG files for each plot in addition to HTML/PDF reports.
--quiet | No | False | Suppress progress output. Only errors and warnings are displayed.
--verbose | No | False | Enable verbose/debug logging for troubleshooting.


<h3>Variant ID Format</h3>
<ul>
<li><strong>SNVs:</strong> <code>{position}:{ref}&gt;{alt}</code> (e.g., <code>245:A&gt;G</code>)</li>
<li><strong>Insertions:</strong> <code>{position}:+{seq}</code> (e.g., <code>245:+ACG</code>)</li>
<li><strong>Deletions:</strong> <code>{position}:{length}{seq}</code> (e.g., <code>245:3ACG</code>)</li>
</ul>
<h3>Report Files</h3>
<h4><code>_stats.tsv</code></h4>
<p>Overall processing statistics including read counts, pass rates, and variant summaries.</p>
<h4><code>_variants.tsv</code></h4>
<p>Per-variant statistics with columns:</p>
<ul>
<li><code>variant_id</code>: Unique variant identifier</li>
<li><code>read_count</code>: Number of reads containing this variant</li>
<li><code>barcode_count</code>: Number of unique barcodes associated with this variant</li>
<li><code>variant_type</code>: SNV, insertion, or deletion</li>
<li><code>is_transition</code>: For SNVs, whether it's a transition (A↔G, C↔T)</li>
</ul>
<h4><code>_barcode_variant_map.tsv</code></h4>
<p>Barcode-to-variant mapping with consensus resolution:</p>
<ul>
<li><code>barcode</code>: Barcode sequence</li>
<li><code>consensus_variant</code>: Resolved variant assignment</li>
<li><code>is_ambiguous</code>: Whether consensus threshold was not met</li>
<li><code>vote_proportion</code>: Proportion of reads supporting the consensus</li>
<li><code>total_reads</code>: Total reads with this barcode</li>
<li><code>all_variants</code>: JSON object with all observed variants and counts</li>
</ul>
<h4><code>_expected_coverage.tsv</code></h4>
<p>Expected vs observed variant coverage:</p>
<ul>
<li><strong>SNVs:</strong> Expected = <code>promoter_length × 3</code> (each position can have 3 substitutions)</li>
<li><strong>Single-bp insertions:</strong> Expected = <code>promoter_length × 4</code> (each position can have A, C, G, or T inserted)</li>
<li><strong>Single-bp deletions:</strong> Expected = <code>promoter_length × 1</code> (each position can be deleted)</li>
</ul>
<h2>QC Plots</h2>
<p>The HTML and PDF reports include the following diagnostic plots:</p>
<h3>Read Classification</h3>
<ul>
<li><strong>Variants per Read Distribution:</strong> Histogram showing how many variants each read contains</li>
<li><strong>Read Classification Pie Chart:</strong> Breakdown of WT, single-variant, and multi-variant reads</li>
</ul>
<h3>Variant Analysis</h3>
<ul>
<li><strong>SNV Read Counts:</strong> Bar chart of top 50 SNVs by read count</li>
<li><strong>Insertion Read Counts:</strong> Bar chart of top 50 insertions by read count</li>
<li><strong>Deletion Read Counts:</strong> Bar chart of top 50 deletions by read count</li>
<li><strong>Position Coverage:</strong> Stacked bar chart showing variant counts at each promoter position</li>
<li><strong>Per-Position Variant Frequency:</strong> Percentage of reads with variants at each position</li>
</ul>
<h3>Barcode Analysis</h3>
<ul>
<li><strong>Barcodes per Variant:</strong> Distribution of unique barcode counts per variant</li>
<li><strong>Barcode Resolution Status:</strong> Resolved vs ambiguous barcode assignments</li>
</ul>
<h3>Expected Coverage</h3>
<ul>
<li><strong>Expected vs Observed Coverage:</strong> Comparison of theoretical maximum variants vs observed</li>
</ul>
<h3>Nucleosome Analysis</h3>
<ul>
<li><strong>Nucleosome Distribution by Variant:</strong> Histograms of nucleosome counts (from <code>nc</code> tag) for WT and top variants</li>
</ul>
<h2>Barcode Consensus Resolution</h2>
<p>When the same barcode is associated with different variants across reads, the script uses majority voting:</p>
<ol>
<li>Count reads for each variant associated with a barcode</li>
<li>If the most common variant has ≥ <code>consensus_threshold</code> (default 90%) of reads, assign that variant</li>
<li>Otherwise, mark the barcode as "ambiguous"</li>
</ol>
<p><strong>Example:</strong></p>
<pre><code>Barcode ACGTACGTACGTACG:
  - Variant ["245:A&gt;G"]: 95 reads (95%)
  - Variant ["245:A&gt;G", "301:C&gt;T"]: 5 reads (5%)
  → Resolved to ["245:A&gt;G"] (95% &gt; 90% threshold)
</code></pre>
<h2>Snakemake Integration</h2>
<p>Example Snakemake rule:</p>
<pre><code class="language-python">rule tag_mpra_reads:
    input:
        bam="aligned/{sample}.bam",
        bai="aligned/{sample}.bam.bai",
        ref="reference/plasmid.fasta"
    output:
        bam="variant_calling/{sample}.tagged.bam",
        bai="variant_calling/{sample}.tagged.bam.bai",
        stats="variant_calling/report/{sample}_stats.tsv",
        html="variant_calling/report/{sample}_report.html"
    params:
        promoter_chrom=config["promoter_chrom"],
        promoter_start=config["promoter_start"],
        promoter_end=config["promoter_end"],
        barcode_start=config["barcode_start"],
        barcode_end=config["barcode_end"]
    log:
        "logs/{sample}_variant_tagger.log"
    shell:
        """
        python mpra_variant_barcode_tagger.py \
            {input.bam} {input.ref} \
            --promoter-chrom {params.promoter_chrom} \
            --promoter-start {params.promoter_start} \
            --promoter-end {params.promoter_end} \
            --barcode-start {params.barcode_start} \
            --barcode-end {params.barcode_end} \
            --output-dir variant_calling \
            --sample-name {wildcards.sample} \
            2&gt; {log}
        """
</code></pre>
<h2>Filtering Reads Downstream</h2>
<h3>Filter by Variant Type</h3>
<pre><code class="language-python">import pysam
import json

with pysam.AlignmentFile("sample.tagged.bam", "rb") as bam:
    for read in bam:
        pv = read.get_tag("PV")
        
        # Get only single-variant reads
        if read.get_tag("VC") == 1:
            print(f"{read.query_name}: {pv}")
        
        # Get only WT reads
        if pv == "WT":
            print(f"WT read: {read.query_name}")
        
        # Get reads with a specific variant
        if pv != "WT":
            variants = json.loads(pv)
            if "245:A&gt;G" in variants:
                print(f"Found target variant in {read.query_name}")
</code></pre>
<h3>Filter Using samtools</h3>
<pre><code class="language-bash"># This requires a custom script since samtools can't parse JSON tags directly
# But you can use the VC (variant count) tag for simple filtering:

# Get reads with exactly 1 variant (requires pysam or similar)
python -c "
import pysam
with pysam.AlignmentFile('input.bam') as fin, pysam.AlignmentFile('single_variant.bam', 'wb', template=fin) as fout:
    for r in fin:
        if r.has_tag('VC') and r.get_tag('VC') == 1:
            fout.write(r)
"
</code></pre>
<h2>Technical Details</h2>
<h3>CIGAR Parsing</h3>
<p>This tool is optimized for PacBio BAM files that use the extended CIGAR operations:</p>
<ul>
<li><code>=</code> (sequence match) - bases match reference</li>
<li><code>X</code> (sequence mismatch) - SNVs</li>
<li><code>I</code> (insertion)</li>
<li><code>D</code> (deletion)</li>
</ul>
<p>The legacy <code>M</code> (alignment match) operation is not supported and will cause reads to be excluded.</p>
<h3>Quality Filtering</h3>
<ul>
<li>Variant calls require base quality ≥ <code>--min-base-quality</code> (default Q20)</li>
<li>For insertions, the minimum quality across all inserted bases must meet the threshold</li>
<li>Deletions have no quality requirement (no bases to assess)</li>
</ul>
<h3>Read Exclusion</h3>
<p>Reads are excluded from the output BAM for the following reasons:</p>
<ul>
<li>Unmapped</li>
<li>Secondary alignment</li>
<li>Supplementary alignment</li>
<li>No coverage of promoter region</li>
<li>No coverage of barcode region</li>
<li>Barcode too short (&lt; <code>--min-barcode-length</code>)</li>
<li>Forbidden CIGAR operation (M)</li>
</ul>
<p>The exclusion report provides a complete breakdown of excluded reads by reason.</p>
<h2>Citation</h2>
<p>If you use this tool in your research, please cite:</p>
<pre><code>[Citation information to be added]
</code></pre>
<h2>License</h2>
<p>[License information to be added]</p>
<h2>Contributing</h2>
<p>[Contribution guidelines to be added]</p></body></html><!--EndFragment-->
</body>
</html>