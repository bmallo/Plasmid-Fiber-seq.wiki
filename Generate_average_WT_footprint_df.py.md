<html>
<body>
<!--StartFragment--><h1 class="text-2xl font-bold mt-1 text-text-100" level="1">Generate Average WT footprint Dataframe</h1>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Overview</h2>
<p class="whitespace-pre-wrap break-words">This script generates a standardized wild-type (WT) footprint occupancy reference for consistent variant comparisons across multiple Fiber-seq datasets. By drawing numerous subsamples of a specified size from a large WT Fiber-seq read population, the script calculates the proportion of reads with specific footprint sizes at each read position. It then averages these values across all subsamples to produce a comprehensive reference dataframe containing the mean occupancy value at each position along the WT sequence. This standardized reference enables consistent and reliable comparisons when analyzing footprint distributions across different variant Fiber-seq datasets.
The script's statistical approach through multiple iterations of subsampling helps control for sampling variability and produces a more stable representation of the characteristic footprint distribution patterns along the WT sequence.
</p>
<p class="whitespace-pre-wrap break-words">Unlike related null distribution analysis which focuses on differences between pairs of subsamples, this script specifically calculates the average occupancy from individual subsamples across multiple iterations.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Key Features</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Supports both sequential and parallel processing modes</li>
<li class="whitespace-normal break-words" index="1">Configurable subsample size and number of iterations</li>
<li class="whitespace-normal break-words" index="2">Flexible filtering options for footprint sizes and positions</li>
<li class="whitespace-normal break-words" index="3">Progress tracking with estimated completion time</li>
<li class="whitespace-normal break-words" index="4">Comprehensive command-line interface</li>
<li class="whitespace-normal break-words" index="5">Built-in error handling and output directory creation</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Dependencies</h2>
<p class="whitespace-pre-wrap break-words">The script requires the following Python libraries:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">pandas</li>
<li class="whitespace-normal break-words" index="1">numpy (imported through FiberHMM_functions)</li>
<li class="whitespace-normal break-words" index="2">tqdm (for progress bars)</li>
<li class="whitespace-normal break-words" index="3">multiprocessing (for parallel processing)</li>
<li class="whitespace-normal break-words" index="4">argparse (for command-line argument parsing)</li>
<li class="whitespace-normal break-words" index="5">FiberHMM_functions (custom module with genomic analysis functions)</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Input</h2>
<p class="whitespace-pre-wrap break-words">The primary input is a BED file containing footprint data from FiberHMM. The BED file should contain at least the following columns:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">chromosome (chrom)</li>
<li class="whitespace-normal break-words" index="1">start position (start)</li>
<li class="whitespace-normal break-words" index="2">end position (end)</li>
<li class="whitespace-normal break-words" index="3">name</li>
<li class="whitespace-normal break-words" index="4">block starts (blockStarts)</li>
<li class="whitespace-normal break-words" index="5">block sizes (blockSizes)</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Processing Pipeline</h2>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Data Loading</strong>: Reads and preprocesses the BED file, filtering out invalid entries and removing duplicate reads</li>
<li class="whitespace-normal break-words" index="1"><strong>Subsampling</strong>: For each iteration, randomly selects a subset of reads of specified size</li>
<li class="whitespace-normal break-words" index="2"><strong>Footprint Extraction</strong>: Processes each subsample to identify circular reads and extract footprint information</li>
<li class="whitespace-normal break-words" index="3"><strong>Normalization</strong>: Divides footprint counts by subsample size to normalize the data</li>
<li class="whitespace-normal break-words" index="4"><strong>Aggregation</strong>: Collects results across all iterations and calculates the average distribution</li>
<li class="whitespace-normal break-words" index="5"><strong>Output</strong>: Saves the final distribution as a pickle file</li>
</ol>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Functions</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">read_ft_data_single(bed_file)</code></h3>
<p class="whitespace-pre-wrap break-words">Loads and preprocesses a BED file containing footprint data.</p>
<p class="whitespace-pre-wrap break-words"><strong>Parameters:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">bed_file</code> (str): Path to the BED file</li>
</ul>
<p class="whitespace-pre-wrap break-words"><strong>Returns:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">DataFrame containing preprocessed BED data</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">process_single_sample(input_df, subsample_size, ref_seq_length, row_range, col_range, bin_size, iteration_idx=None)</code></h3>
<p class="whitespace-pre-wrap break-words">Processes a single subsample iteration.</p>
<p class="whitespace-pre-wrap break-words"><strong>Parameters:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">input_df</code> (DataFrame): The BED DataFrame</li>
<li class="whitespace-normal break-words" index="1"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">subsample_size</code> (int): Number of reads to include in the subsample</li>
<li class="whitespace-normal break-words" index="2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ref_seq_length</code> (int): Length of the reference sequence</li>
<li class="whitespace-normal break-words" index="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">row_range</code> (tuple or None): Range of rows to include</li>
<li class="whitespace-normal break-words" index="4"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">col_range</code> (tuple or None): Range of columns to include</li>
<li class="whitespace-normal break-words" index="5"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">bin_size</code> (int or None): Bin size for footprint sizes</li>
<li class="whitespace-normal break-words" index="6"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">iteration_idx</code> (int, optional): Index of the iteration (for tracking purposes)</li>
</ul>
<p class="whitespace-pre-wrap break-words"><strong>Returns:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">DataFrame containing filtered footprint counts for this iteration</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">collect_single_sample_average(...)</code></h3>
<p class="whitespace-pre-wrap break-words">Processes multiple single samples sequentially and collects the average footprint occupancy.</p>
<p class="whitespace-pre-wrap break-words"><strong>Parameters:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">input_df</code> (DataFrame): The BED DataFrame</li>
<li class="whitespace-normal break-words" index="1"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">num_iterations</code> (int, default=1000): Number of iterations to perform</li>
<li class="whitespace-normal break-words" index="2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">subsample_size</code> (int, default=5000): Number of reads per subsample</li>
<li class="whitespace-normal break-words" index="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ref_seq_length</code> (int, default=4718): Length of the reference sequence</li>
<li class="whitespace-normal break-words" index="4"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">row_range</code> (tuple, default=None): Range of rows to include</li>
<li class="whitespace-normal break-words" index="5"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">col_range</code> (tuple, default=None): Range of columns to include</li>
<li class="whitespace-normal break-words" index="6"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">bin_size</code> (int, default=None): Bin size for footprint sizes</li>
</ul>
<p class="whitespace-pre-wrap break-words"><strong>Returns:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">DataFrame containing average footprint occupancy across all iterations</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">collect_single_sample_average_parallel(...)</code></h3>
<p class="whitespace-pre-wrap break-words">Parallel version of <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">collect_single_sample_average</code> that distributes iterations across multiple processes.</p>
<p class="whitespace-pre-wrap break-words"><strong>Parameters:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Same as <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">collect_single_sample_average</code>, plus:</li>
<li class="whitespace-normal break-words" index="1"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">num_processes</code> (int, optional): Number of processes to use</li>
</ul>
<p class="whitespace-pre-wrap break-words"><strong>Returns:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Same as <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">collect_single_sample_average</code></li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">main()</code></h3>
<p class="whitespace-pre-wrap break-words">Main function to execute the footprint analysis workflow.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Command-Line Arguments</h2>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Argument | Description | Default
-- | -- | --
--sample_path | Path to FiberHMM BED file | (Required)
--output | Output file path | (Required)
--ref_seq_length | Reference sequence length | 4718
--subsample_size | Size of each subsample | 5000
--num_iterations | Number of iterations | 100
--row_min | Minimum row value | None
--row_max | Maximum row value | None
--col_min | Minimum column value | None
--col_max | Maximum column value | None
--bin_size | Bin size for footprint sizes | None
--num_processes | Number of processes to use | CPU count
--parallel | Use parallel processing | False

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Usage Example</h2>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">bash</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(56, 58, 66); font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(56, 58, 66); font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>python single_sample_average.py </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --sample_path /path/to/control_sample.bed </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --output results/footprint_average.pkl </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --ref_seq_length </span><span class="token" style="color: rgb(183, 107, 1);">4718</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --subsample_size </span><span class="token" style="color: rgb(183, 107, 1);">5000</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --num_iterations </span><span class="token" style="color: rgb(183, 107, 1);">1000</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --row_min </span><span class="token" style="color: rgb(183, 107, 1);">10</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --row_max </span><span class="token" style="color: rgb(183, 107, 1);">50</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --col_min </span><span class="token" style="color: rgb(183, 107, 1);">100</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --col_max </span><span class="token" style="color: rgb(183, 107, 1);">200</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --bin_size </span><span class="token" style="color: rgb(183, 107, 1);">10</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span><span>  --num_processes </span><span class="token" style="color: rgb(183, 107, 1);">8</span><span> </span><span class="token" style="color: rgb(56, 58, 66);">\</span><span>
</span></span><span>  --parallel</span></code></pre></div></div></pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Output</h2>
<p class="whitespace-pre-wrap break-words">The script produces a pickle file containing a pandas DataFrame with the average footprint occupancy distribution. This DataFrame has:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Rows representing footprint sizes (optionally filtered by <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">row_range</code>)</li>
<li class="whitespace-normal break-words" index="1">Columns representing genomic positions (optionally filtered by <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">col_range</code>)</li>
<li class="whitespace-normal break-words" index="2">Cell values containing the average normalized occupancy across all iterations</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Performance Considerations</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">For large datasets or many iterations, use the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">--parallel</code> flag to enable multi-process execution</li>
<li class="whitespace-normal break-words" index="1">The <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">--num_processes</code> parameter can be adjusted based on available computing resources</li>
<li class="whitespace-normal break-words" index="2">Progress bars provide real-time feedback on processing status and estimated completion time</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Related Components</h2>
<p class="whitespace-pre-wrap break-words">This script relies on external functions from the FiberHMM_functions module, including:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">grab_circular_reads</code>: Identifies circular reads in the dataset</li>
<li class="whitespace-normal break-words" index="1"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">prep_dfs_for_subtraction</code>: Transforms footprint data into count matrices</li>
<li class="whitespace-normal break-words" index="2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">filter_fp_df</code>: Filters footprint data based on size and position criteria</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Author Information</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Author</strong>: Ben Mallory</li>
<li class="whitespace-normal break-words" index="1"><strong>Last Updated</strong>: March 15, 2025</li>
<li class="whitespace-normal break-words" index="2"><strong>Institution</strong>: (Implied) Stergachis Lab</li></ul><!--EndFragment-->
</body>
</html>