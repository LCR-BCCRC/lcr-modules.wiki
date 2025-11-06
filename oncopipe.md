

<!-- -->

`oncopipe.``as_one_line`<span class="sig-paren">(</span>*text*<span class="sig-paren">)</span><a href="#oncopipe.as_one_line" class="headerlink"
title="Permalink to this definition">¶</a>
Collapses a triple-quoted string to one line.

Line endings do not need to be escaped like in a shell script. Spaces
and tabs are stripped from each side of each line to remove the
indentation included in triple-quoted strings.

This function is useful for long shell commands in a Snakefile,
especially if it contains quotes that would need to be escaped (e.g., in
an awk command).

|              |                                                     |
|--------------|-----------------------------------------------------|
| Returns:     | A single line (i.e., without line endings) of text. |
| Return type: | str                                                 |

<!-- -->

`oncopipe.``check_for_none_strings`<span class="sig-paren">(</span>*config*, *name*<span class="sig-paren">)</span><a href="#oncopipe.check_for_none_strings" class="headerlink"
title="Permalink to this definition">¶</a>
Warn the user if ‘None’/’null’ strings are found in config.

<!-- -->

`oncopipe.``check_for_update_strings`<span class="sig-paren">(</span>*config*, *name*<span class="sig-paren">)</span><a href="#oncopipe.check_for_update_strings" class="headerlink"
title="Permalink to this definition">¶</a>
Warn the user if ‘\_\_UPDATE\_\_’ strings are found in config.

<!-- -->

`oncopipe.``check_reference`<span class="sig-paren">(</span>*module_config*, *reference_key=None*<span class="sig-paren">)</span><a href="#oncopipe.check_reference" class="headerlink"
title="Permalink to this definition">¶</a>
Ensure that a required reference config (and file) is available.

If there is no ‘genome_build’ column in module_samples and there is only
one loaded reference, this function will assume that the loaded
reference is the reference to be used.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>module_config</strong> (<em>dict</em>) – The module-specific
configuration, corresponding to
config[‘lcr-modules’][‘&lt;module-name&gt;’].</li>
<li><strong>reference_key</strong> (<em>str,</em> <em>optional</em>) –
The key for a required reference file.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>None</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``cleanup_module`<span class="sig-paren">(</span>*module_config*<span class="sig-paren">)</span><a href="#oncopipe.cleanup_module" class="headerlink"
title="Permalink to this definition">¶</a>
Save module-specific configuration, sample, and runs to disk.

<!-- -->

`oncopipe.``combine_lists`<span class="sig-paren">(</span>*dictionary*, *as_dataframe=False*<span class="sig-paren">)</span><a href="#oncopipe.combine_lists" class="headerlink"
title="Permalink to this definition">¶</a>
Merges lists for matching keys in nested dictionary.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><p><strong>dictionary</strong> (<em>dict</em>) –</p>
<p>Nested dictionaries where the key names match up.</p>
<div class="highlight-default notranslate">
<div class="highlight">
<pre><code>{&#39;genome&#39;: {&#39;field1&#39;: [1, 2, 3],
            &#39;field2&#39;: [4, 5, 6]},
&#39;mrna&#39;: {&#39;field1&#39;: [11, 12, 13],
        &#39;field2&#39;: [14, 15, 16]}}</code></pre>
</div>
</div></li>
<li><strong>as_dataframe</strong> (<em>boolean,</em> <em>optional</em>)
– Whether the return value is coerced to pandas.DataFrame.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The type of the return value depends on
as_dataframe. If as_dataframe is False, the output will look like:</p>
<div class="highlight-default notranslate">
<div class="highlight">
<pre><code>{&#39;field1&#39;: [1, 2, 3, 11, 12, 13],
&#39;field2&#39;: [4, 5, 6, 14, 15, 16]}</code></pre>
</div>
</div>
<p>If as_dataframe is True, the output will look like:</p>
<div class="highlight-default notranslate">
<div class="highlight">
<pre><code>    field1  field2
0       1       4
1       2       5
2       3       6
3      11      14
4      12      15
5      13      16</code></pre>
</div>
</div></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>dict or pandas.DataFrame</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``compare_links`<span class="sig-paren">(</span>*src*, *dest*, *overwrite*<span class="sig-paren">)</span><a href="#oncopipe.compare_links" class="headerlink"
title="Permalink to this definition">¶</a>

<!-- -->

`oncopipe.``create_formatter`<span class="sig-paren">(</span>*wildcards*, *input*, *output*, *threads*, *resources*, *strict*<span class="sig-paren">)</span><a href="#oncopipe.create_formatter" class="headerlink"
title="Permalink to this definition">¶</a>
Create formatter function based on rule variables.

<!-- -->

`oncopipe.``discard_samples`<span class="sig-paren">(</span>*samples*, *\*\*filters*<span class="sig-paren">)</span><a href="#oncopipe.discard_samples" class="headerlink"
title="Permalink to this definition">¶</a>
Convenience wrapper around <span class="pre">`filter_samples`</span>.

<!-- -->

`oncopipe.``enable_set_functions`<span class="sig-paren">(</span>*config*<span class="sig-paren">)</span><a href="#oncopipe.enable_set_functions" class="headerlink"
title="Permalink to this definition">¶</a>
Enable the set\_\* oncopipe convenience functions.

|  |  |
|----|----|
| Parameters: | **config** (*dict*) – The Snakemake configuration nested dictionary. |

<!-- -->

`oncopipe.``filter_samples`<span class="sig-paren">(</span>*samples*, *invert=False*, *\*\*filters*<span class="sig-paren">)</span><a href="#oncopipe.filter_samples" class="headerlink"
title="Permalink to this definition">¶</a>
Subsets for rows with certain values in the given columns.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>samples</strong> (<em>pandas.DataFrame</em>) – The
samples.</li>
<li><strong>invert</strong> (<em>boolean</em>) – Whether to keep or
discard samples that match the filters.</li>
<li><strong>**filters</strong> (<em>key-value pairs</em>) – Columns
(keys) and the values they need to contain (values). Values can be any
value or a list of values.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>A subset of rows from the input data
frame.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>pandas.DataFrame</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``generate_pairs`<span class="sig-paren">(</span>*samples*, *unmatched_normal_ids=None*, *\*\*seq_types*<span class="sig-paren">)</span><a href="#oncopipe.generate_pairs" class="headerlink"
title="Permalink to this definition">¶</a>
Generate tumour-normal pairs using sensible defaults.

Each sequencing data type (<span class="pre">`seq_type`</span>) is
provided as separate arguments with a specified “pairing mode”. This
mode determines how the samples for that
<span class="pre">`seq_type`</span> are paired. Only the listed
<span class="pre">`seq_type`</span> values will be included in the
output. The available pairing modes are:

1.  <span class="pre">`matched_only`</span>: Only tumour samples with
    matched normal samples will be returned. In other words, unpaired
    tumour or normal samples will be omitted.

    <div class="code python highlight-default notranslate">

    <div class="highlight">

        generate_pairs(SAMPLES, genome='matched_only')

    </div>

    </div>

2.  <span class="pre">`allow_unmatched`</span>: All tumour samples will
    be returned whether they are paired with a matched normal sample or
    not. If they are not paired, they will be returned with an unmatched
    normal sample specified by the user. This mode must be specified
    alongside the ID for the sample to be paired with unpaired tumours
    as a tuple. This sample must be present in the
    <span class="pre">`samples`</span> table.

    <div class="code python highlight-default notranslate">

    <div class="highlight">

        generate_pairs(SAMPLES, genome=('allow_unmatched', 'PT003-N'))

    </div>

    </div>

3.  <span class="pre">`no_normal`</span>: All tumour samples will be
    returned without a paired normal sample. This is simply a shortcut
    for filtering for tumour samples, but this ensures that the column
    names will be consistent with other calls to
    <span class="pre">`generate_pairs()`</span>.

    <div class="code python highlight-default notranslate">

    <div class="highlight">

        generate_pairs(SAMPLES, mrna='no_normal')

    </div>

    </div>

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>samples</strong> (<em>pandas.DataFrame</em>) – The sample
table. This data frame must include the following columns: <span
class="pre"><code
class="docutils literal notranslate">sample_id</code></span>, <span
class="pre"><code
class="docutils literal notranslate">patient_id</code></span>, <span
class="pre"><code
class="docutils literal notranslate">seq_type</code></span>, and <span
class="pre"><code
class="docutils literal notranslate">tissue_status</code></span>
(‘normal’ or ‘tumour’/’tumor’). If <span class="pre"><code
class="docutils literal notranslate">genome_build</code></span> is
included, no tumour-normal pairs will be made between different genome
builds.</li>
<li><strong>unmatched_normal_ids</strong> (<em>dict,</em>
<em>optional</em>) – The mapping from seq_type and genome_build to the
unmatched normal sample IDs that should be used for unmatched analyses.
The keys must take the form of ‘{seq_type}–{genome_build}’.</li>
<li><strong>**seq_types</strong> (<em>{'matched_only',</em>
<em>'allow_unmatched',</em> <em>'no_normal'}</em>) – A mapping between
values of <span class="pre"><code
class="docutils literal notranslate">seq_type</code></span> and pairing
modes. See above for description of each pairing mode.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The tumour-normal pairs (one pair per row),
but the normal sample is omitted if the <span class="pre"><code
class="docutils literal notranslate">no_normal</code></span> pairing
mode is used. Every column in the input <span class="pre"><code
class="docutils literal notranslate">samples</code></span> data frame
will appear twice in the output, once for the tumour sample and once for
the normal sample, prefixed by <span class="pre"><code
class="docutils literal notranslate">tumour_</code></span> and <span
class="pre"><code
class="docutils literal notranslate">normal_</code></span>,
respectively. An additional column called <span class="pre"><code
class="docutils literal notranslate">pair_status</code></span> will
indicate whether the tumour-normal samples in the row are matched or
unmatched. If the normal sample is omitted due to the <span
class="pre"><code
class="docutils literal notranslate">no_normal</code></span> mode, this
column will be set to <span class="pre"><code
class="docutils literal notranslate">no_normal</code></span>.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>pandas.DataFrame</p></td>
</tr>
</tbody>
</table>

Examples

Among the samples in the <span class="pre">`SAMPLES`</span> data frame,
the <span class="pre">`genome`</span> tumour samples will be paired with
a matched normal samples if one exists or with the given unmatched
normal sample (<span class="pre">`PT003-N`</span>) if no matched normal
samples are present; the <span class="pre">`capture`</span> tumour
samples will only be paired with matched normal samples; and the
<span class="pre">`mrna`</span> tumour samples will be returned without
matched or unmatched normal samples.

<div class="highlight-default notranslate">

<div class="highlight">

    >>> PAIRS = generate_pairs(SAMPLES, genome=('allow_unmatched', 'PT003-N'),
    >>>                        capture='matched_only', mrna='no_normal')

</div>

</div>

<!-- -->

`oncopipe.``generate_runs`<span class="sig-paren">(</span>*samples*, *pairing_config=None*, *unmatched_normal_ids=None*, *subgroups=('seq_type'*, *'genome_build'*, *'patient_id'*, *'tissue_status')*<span class="sig-paren">)</span><a href="#oncopipe.generate_runs" class="headerlink"
title="Permalink to this definition">¶</a>
Produces a data frame of tumour runs from a data frame of samples.

Here, a ‘tumour run’ can consist of a tumour-only run or a paired run.
In the case of a paired run, it can either be with a matched or
unmatched normal sample.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>samples</strong> (<em>pandas.DataFrame</em>) – The
samples.</li>
<li><strong>pairing_config</strong> (<em>dict,</em> <em>optional</em>) –
Same as generate_runs_for_patient_wrapper(). If left unset (or None is
provided), this function will fallback on a default value (see
oncopipe.DEFAULT_PAIRING_CONFIG).</li>
<li><strong>unmatched_normal_ids</strong> (<em>dict,</em>
<em>optional</em>) – The mapping from seq_type and genome_build to the
unmatched normal sample IDs that should be used for unmatched analyses.
The keys must take the form of ‘{seq_type}–{genome_build}’.</li>
<li><strong>subgroups</strong> (<em>list of str,</em> <em>optional</em>)
– Same as group_samples().</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The generated runs with columns matching the
keys of the return value for generate_runs_for_patient().</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>pandas.DataFrame</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``generate_runs_for_patient`<span class="sig-paren">(</span>*patient_samples*, *run_paired_tumours*, *run_unpaired_tumours_with*, *unmatched_normal=None*, *unmatched_normals=None*, *run_paired_tumours_as_unpaired=False*, *\*\*kwargs*<span class="sig-paren">)</span><a href="#oncopipe.generate_runs_for_patient" class="headerlink"
title="Permalink to this definition">¶</a>
Generates a run for every tumour with and/or without a paired normal.

Note that ‘unpaired tumours’ in the argument names and documentation
refers to tumours without a matched normal sample.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>patient_samples</strong> (<em>dict</em>) – Lists of sample
IDs (str) organized by tissue_status (tumour vs normal) for a given
patient. The order of the samples in each list is irrelevant.</li>
<li><strong>run_paired_tumours</strong> (<em>boolean</em>) – Whether to
run paired tumours. Setting this to False is useful for naturally
unpaired analyses (e.g., for RNA-seq).</li>
<li><strong>run_unpaired_tumours_with</strong> (<em>{ None,</em>
<em>'no_normal',</em> <em>'unmatched_normal' }</em>) – What to pair with
unpaired tumours. This cannot be set to None if
run_paired_tumours_as_unpaired is True. Provide value for
unmatched_normal argument if this is set to ‘unmatched_normal’.</li>
<li><strong>unmatched_normal</strong> (<em>namedtuple,</em>
<em>optional</em>) – The normal sample to be used with unpaired tumours
when run_unpaired_tumours_with is set to ‘unmatched_normal’.</li>
<li><strong>unmatched_normals</strong> (<em>dict,</em>
<em>optional</em>) – The normal samples to be used with unpaired tumours
when run_unpaired_tumours_with is set to ‘unmatched_normal’. Unlike
unmatched_normal, this parameter expects a mapping from
“{seq_type}–{genome_build}” to Sample namedtuples. If this option is
provided, it will take precedence over unmatched_normal.</li>
<li><strong>run_paired_tumours_as_unpaired</strong> (<em>boolean,</em>
<em>optional</em>) – Whether paired tumours should also be run as
unpaired (i.e., separate from their matched normal sample). This is
useful for benchmarking purposes or preventing unwanted paired analyses
(e.g., in RNA-seq analyses intended to be tumour-only)</li>
<li><strong>**kwargs</strong> (<em>key-value pairs</em>) – Any
additional unused arguments (e.g, unmatched_normal_id).</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>Lists of sample features prefixed with tumour_
and normal_ for all tumours for the given patient. Depending on the
argument values, tumour-normal pairs may not be matching, and normal
samples may not be included. The ‘pair_status’ column specifies whether
a tumour is paired with a matched normal sample.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>dict</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``generate_runs_for_patient_wrapper`<span class="sig-paren">(</span>*patient_samples*, *pairing_config*<span class="sig-paren">)</span><a href="#oncopipe.generate_runs_for_patient_wrapper" class="headerlink"
title="Permalink to this definition">¶</a>
Runs generate_runs_for_patient for the current seq_type/genome_build.

This function is meant as a wrapper for generate_runs_for_patient(),
whose parameters depend on the sequencing data type (seq_type) and
genome_build of the samples at hand. It assumes that all samples for the
given patient share the same seq_type and genome_build.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>patient_samples</strong> (<em>dict</em>) – Same as
generate_runs_for_patient().</li>
<li><p><strong>pairing_config</strong> (<em>nested dict</em>) –</p>
<p>The top level is sequencing data types (seq_type; keys) mapped to
dictionaries (values) specifying argument values meant for
generate_runs_for_patient(). For example:</p>
<blockquote>
<div>
<dl>
<dt>{‘genome’: {‘run_unpaired_tumours_with’: ‘unmatched_normal’,</dt>
<dd>
’unmatched_normal’: Sample(…)},
</dd>
<dt>’mrna’: {‘run_paired_tumour’: False,</dt>
<dd>
’run_unpaired_tumours_with’: ‘no_normal’}}
</dd>
</dl>
</div>
</blockquote></li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>Same as generate_runs_for_patient().</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>dict</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``get_from_dict`<span class="sig-paren">(</span>*dictionary*, *list_of_keys*<span class="sig-paren">)</span><a href="#oncopipe.get_from_dict" class="headerlink"
title="Permalink to this definition">¶</a>
Access nested index/key in dictionary.

<!-- -->

`oncopipe.``get_reference`<span class="sig-paren">(</span>*module_config*, *reference_key*<span class="sig-paren">)</span><a href="#oncopipe.get_reference" class="headerlink"
title="Permalink to this definition">¶</a>

<!-- -->

`oncopipe.``group_samples`<span class="sig-paren">(</span>*samples*, *subgroups*<span class="sig-paren">)</span><a href="#oncopipe.group_samples" class="headerlink"
title="Permalink to this definition">¶</a>
Organizes samples into nested dictionary.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>samples</strong> (<em>pandas.DataFrame</em>) – The
samples.</li>
<li><strong>subgroups</strong> (<em>list of str</em>) – Columns of
samples by which to organize the samples. The order determines the
nesting order.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The number of levels is determined by the list
of subgroups. The number of ‘splits’ at each level is based on the
number of different values in the samples data frame for that column.
The ‘terminal’ values are lists of samples, which are stored as named
tuples containing all metadata for that row.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>nested dict</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``keep_samples`<span class="sig-paren">(</span>*samples*, *\*\*filters*<span class="sig-paren">)</span><a href="#oncopipe.keep_samples" class="headerlink"
title="Permalink to this definition">¶</a>
Convenience wrapper around <span class="pre">`filter_samples`</span>.

<!-- -->

`oncopipe.``list_files`<span class="sig-paren">(</span>*directory*, *file_ext*<span class="sig-paren">)</span><a href="#oncopipe.list_files" class="headerlink"
title="Permalink to this definition">¶</a>
Searches directory for all files with given extension.

The search is performed recursively. The function first tries to use the
faster find UNIX tool before falling back on a slower Python
implementation.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>directory</strong> (<em>str</em>) – The directory to search
in.</li>
<li><strong>file_ext</strong> (<em>str</em>) – The file extension
(excluding the period).</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The list of matching files.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>list of str</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``load_samples`<span class="sig-paren">(</span>*file_path*, *sep='\t'*, *to_lowercase=('tissue_status'*, *)*, *renamer=None*, *\*\*maps*<span class="sig-paren">)</span><a href="#oncopipe.load_samples" class="headerlink"
title="Permalink to this definition">¶</a>
Loads samples metadata with some light processing.

The advantage of using this function over pandas.read_table() directly
is that this function processes the data frame as follows:

> <div>
>
> 1.  Can convert columns to lowercase.
> 2.  Can rename columns using either a renamer function or a set of
>     key-value pairs where the values are the original names and the
>     keys are the desired names.
>
> </div>

If a renamer function is provided in addition to a set of key-value
pairs, the renamer function will be used first.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>file_path</strong> (<em>str</em>) – The path to the tabular
file containing the sample metadata (including any required
columns).</li>
<li><strong>sep</strong> (<em>str,</em> <em>optional</em>) – The column
separator.</li>
<li><strong>to_lowercase</strong> (<em>list of str,</em>
<em>optional</em>) – The columns to be converted to lowercase.</li>
<li><strong>renamer</strong> (<em>function</em> <em>or</em>
<em>dict-like,</em> <em>optional</em>) – A function that transforms each
column name or a dict-like object that maps the original names (keys) to
the desired names (values).</li>
<li><p><strong>**maps</strong> (<em>key-value pairs,</em>
<em>optional</em>) –</p>
<p>Pairs that specify the actual names (values) of the expected columns
(keys). For example, if you had a ‘sample’ column while lcr-modules
expects ‘sample_id’, you can use:</p>
<p>load_samples(…, sample_id = “sample”)</p></li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>pandas.DataFrame</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``locate_bam`<span class="sig-paren">(</span>*bam_directory=None*, *sample_keys=('sample_id'*, *'tumour_id'*, *'normal_id')*, *sample_bams=('sample_bam'*, *'tumour_bam'*, *'normal_bam')*<span class="sig-paren">)</span><a href="#oncopipe.locate_bam" class="headerlink"
title="Permalink to this definition">¶</a>
Locates BAM file for a given sample ID in a directory.

This function actually configures another function, which is returned to
be used by Snakemake.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>bam_directory</strong> (<em>str,</em> <em>optional</em>) –
The directory containing all BAM files. If None is provided, then the
default value of ‘data/’ will be used.</li>
<li><strong>sample_keys</strong> (<em>list of str,</em>
<em>optional</em>) – The possible wildcards that contain identifiers for
samples with BAM files.</li>
<li><strong>sample_bams</strong> (<em>list of str,</em>
<em>optional</em>) – The respective names for the BAM file located for
each sample in sample_keys in the dictionary returned by the input file
function. For example, the BAM file for the sample specified in
‘sample_id’ wildcard will be stored under the key ‘sample_bam’ in the
returned dictionary.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>A Snakemake-compatible input file function
taking wildcards as its only argument. This function will return a
dictionary of BAM files for any wildcards appearing in sample_keys under
the corresponding keys specified in sample_bams.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>function</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``prepare_symlink`<span class="sig-paren">(</span>*src*, *dest*<span class="sig-paren">)</span><a href="#oncopipe.prepare_symlink" class="headerlink"
title="Permalink to this definition">¶</a>

<!-- -->

`oncopipe.``relative_symlink`<span class="sig-paren">(</span>*src*, *dest*, *in_module=False*, *overwrite=True*<span class="sig-paren">)</span><a href="#oncopipe.relative_symlink" class="headerlink"
title="Permalink to this definition">¶</a>
Creates a relative symlink from any working directory.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>src</strong> (<em>str</em>) – The source file or directory
path.</li>
<li><strong>dest</strong> (<em>str</em>) – The destination file path.
This can also be a destination directory, and the destination symlink
name will be identical to the source file name (unless directory).</li>
<li><strong>in_module</strong> (<em>boolean</em>) – If both the src and
dest file are within a module results directory, setting this option to
True will keep symlinks contained to the module directory. Always set to
False for links that point outside module results directory. Example:
dest = results/module/99-outputs/sample.vcf src =
results/module/03-stomestep/sample.vcf
results/module/99-outputs/sample.vcf -&gt;
../03-somestep.sample.vcf</li>
<li><strong>overwrite</strong> (<em>boolean</em>) – Whether to overwrite
the destination file if it exists.</li>
</ul></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``retry`<span class="sig-paren">(</span>*value*, *multiplier=1.5*, *max_value=100000*<span class="sig-paren">)</span><a href="#oncopipe.retry" class="headerlink"
title="Permalink to this definition">¶</a>
Creates callable that increases resource value on retries.

This function is intended for use with resources, especially memory
(mem_mb).

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>value</strong> (<em>int</em>) – The value that will be
multiplied on retries. This value will be used as is in the first
try.</li>
<li><strong>multiplier</strong> (<em>float</em>) – The factor that the
value will be multiplied by on retries. This should usually be a number
between 1 and 3.</li>
<li><strong>max_value</strong> (<em>int</em>) – The maximum value that
should be returned by this function, even on retries. This is meant to
prevent excessively high requests that will never be accommodated by the
cluster.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The function that can be provided to the
resource directive in a snakemake rule.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>function, which returns integer
values</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``set_input`<span class="sig-paren">(</span>*module*, *name*, *value*<span class="sig-paren">)</span><a href="#oncopipe.set_input" class="headerlink"
title="Permalink to this definition">¶</a>
Use given value for an input file in a module.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>module</strong> (<em>str</em>) – The module name.</li>
<li><strong>name</strong> (<em>str</em>) – The name of input file field.
This is usually taken from the module’s configuration YAML file.</li>
<li><strong>value</strong> (<em>str</em> <em>or</em> <em>function</em>)
– The value to provide for the named input file. In most cases, this
value will be a plain string, but you can also provide an input file
function as per the Snakemake documentation, where the function would
return strings. In all cases, the strings can make use of the wildcards
that are usually listed in the configuration file.</li>
</ul></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``set_samples`<span class="sig-paren">(</span>*module*, *\*samples*<span class="sig-paren">)</span><a href="#oncopipe.set_samples" class="headerlink"
title="Permalink to this definition">¶</a>
Use given samples for a module.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>module</strong> (<em>str</em>) – The module name. This can
also be <span class="pre"><code
class="docutils literal notranslate">"_shared"</code></span> for a value
that should be inherited by all modules.</li>
<li><strong>*samples</strong> (<em>list of pandas.DataFrame</em>) – One
or more pandas data frames that will be concatenated before being used
by the module. These data frames should contain sample tables as
described in the documentation.</li>
</ul></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``set_value`<span class="sig-paren">(</span>*value*, *\*keys*<span class="sig-paren">)</span><a href="#oncopipe.set_value" class="headerlink"
title="Permalink to this definition">¶</a>
Update lcr-modules configuration using simpler syntax.

This function will automatically create dictionaries if accessing a key
that doesn’t exist and notify the user.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>value</strong> (<em>anything</em>) – The value to be set at
the location specified by <span class="pre"><code
class="docutils literal notranslate">*keys</code></span>.</li>
<li><strong>*keys</strong> (<em>list of str</em>) – All subsequent
arguments will be collected into a list of strings, which specify the
location where to set <span class="pre"><code
class="docutils literal notranslate">value</code></span>. You do not
need to include the <span class="pre"><code
class="docutils literal notranslate">"lcr-modules"</code></span> key; it
is assumed that you are accessing keys therein.</li>
</ul></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``setup_module`<span class="sig-paren">(</span>*name*, *version*, *subdirectories*<span class="sig-paren">)</span><a href="#oncopipe.setup_module" class="headerlink"
title="Permalink to this definition">¶</a>
Prepares and validates configuration for the given module.

This function performs a number of convenient tasks:

> <div>
>
> 1.  It ensures that the CFG variable doesn’t exist. This is intended
>     as a safeguard since the modules use CFG as a convenient
>     shorthand.
> 2.  It ensures that Snakemake meets the required version.
> 3.  It ensures that the required configuration is loaded.
> 4.  It initializes the module configuration with the \_shared
>     configuration, but recursively overwrites values from the
>     module-specific configuration. In other words, the specific
>     overrides the general.
> 5.  It ensures that the module configuration has the expected fields
>     to avoid errors downstream.
> 6.  It’s updates any strings containing placeholders such as
>     {REPODIR}, {MODSDIR}, and {SCRIPTSDIR} with the actual values.
> 7.  It validates the samples table using all of the schema YAML files
>     in the module’s schemas/ folder.
> 8.  It configures, numbers, and creates the output and log
>     subdirectories.
> 9.  It generates a table of runs consisting of tumour- normal pairs in
>     case that’s useful.
> 10. It will automatically filter the samples for those whose seq_type
>     appear in pairing_config.
>
> </div>

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>name</strong> (<em>str</em>) – The name of the module.</li>
<li><strong>version</strong> (<em>str</em>) – The semantic version of
the module.</li>
<li><strong>subdirectories</strong> (<em>list of str</em>) – The
subdirectories of the module output directory where the results will be
produced. They will be numbered incrementally and created on disk. This
should include ‘inputs’ and ‘outputs’.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The module-specific configuration, including
any shared configuration from config[‘lcr-modules’][‘_shared’].</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>dict</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``setup_subdirs`<span class="sig-paren">(</span>*module_config*, *subdirectories*, *scratch_subdirs=()*<span class="sig-paren">)</span><a href="#oncopipe.setup_subdirs" class="headerlink"
title="Permalink to this definition">¶</a>
Numbers and creates module output subdirectories.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>module_config</strong> (<em>dict</em>) – The module-specific
configuration.</li>
<li><strong>subdirectories</strong> (<em>list of str</em>) – The names
(without numbering) of the output subdirectories.</li>
<li><p><strong>scratch_subdirs</strong> (<em>list of str,</em>
<em>optional</em>) –</p>
<p>A subset of subdirectories that should be symlinked into the given
scratch directory, specified under:</p>
<blockquote>
<div>
config[“lcr_modules”][“_shared”][“scratch_directory”]
</div>
</blockquote>
<p>This should not include ‘inputs’ and ‘outputs’, which only contain
symlinks.</p></li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>The updated module-specific configuration with
the paths to the numbered output subdirectories.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>dict</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``switch_on_column`<span class="sig-paren">(</span>*column*, *samples*, *options*, *match_on='tumour'*, *format=True*, *strict=False*<span class="sig-paren">)</span><a href="#oncopipe.switch_on_column" class="headerlink"
title="Permalink to this definition">¶</a>
Pick an option based on the value of a column for a sample.

The function finds the relevant row in samples for either the tumour
(the default) or normal sample, which is determined by the match_on
argument. To find the row, the seq_type and tumour_id (or normal_id)
wildcards are required.

The following special keys are available:

\_default
If you provide a value under the key ‘\_default’ in options, this value
will be used if the column value is not among the other keys in options
(instead of defaulting to “”).

\_prefix, \_suffix
If you provide values for the ‘\_prefix’ and/or ‘\_suffix’ keys in
options, these values will be prepended and/or appended, respectively,
to the selected value (including ‘\_default’) as long as the selected
value is a string (not a dictionary).

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>column</strong> (<em>str</em>) – The column name whose value
determines the option to pick.</li>
<li><strong>samples</strong> (<em>pandas.DataFrame</em>) – The samples
data frame for the current module.</li>
<li><strong>options</strong> (<em>dict</em>) – The mapping between the
possible values in column and the corresponding options to be returned.
Special key-value pairs can also be included (see above).</li>
<li><strong>match_on</strong> (<em>{"tumour",</em> <em>"normal"}</em>) –
Whether to match on the sample_id column in samples using
wildcard.tumour_id or wildcard.normal_id.</li>
<li><strong>format</strong> (<em>boolean</em>) – Whether to format the
option using the rule variables.</li>
<li><strong>strict</strong> (<em>boolean</em>) – Whether to include the
bare wildcards in formatting. For example, if you have a wildcards
called ‘seq_type’, without strict mode, you can access it with
{seq_type} or {wildcards.seq_type}, whereas in strict mode, only the
latter option is possible. This mode is useful if a wildcard has the
same name as a rule variable, namely wildcards, input, output, threads,
resources.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>A Snakemake-compatible input file or parameter
function.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>function</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``switch_on_wildcard`<span class="sig-paren">(</span>*wildcard*, *options*, *format=True*, *strict=False*<span class="sig-paren">)</span><a href="#oncopipe.switch_on_wildcard" class="headerlink"
title="Permalink to this definition">¶</a>
Pick an option based on the value of a wildcard for a run.

The following special keys are available:

\_default
If you provide a value under the key ‘\_default’ in options, this value
will be used if the column value is not among the other keys in options
(instead of defaulting to “”).

\_prefix, \_suffix
If you provide values for the ‘\_prefix’ and/or ‘\_suffix’ keys in
options, these values will be prepended and/or appended, respectively,
to the selected value (including ‘\_default’) as long as the selected
value is a string (not a dictionary).

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>wildcard</strong> (<em>str</em>) – The wildcard name whose
value determines the option to pick.</li>
<li><strong>options</strong> (<em>dict</em>) – The mapping between the
possible values in column and the corresponding options to be returned.
Special key-value pairs can also be included (see above).</li>
<li><strong>format</strong> (<em>boolean</em>) – Whether to format the
option using the rule variables.</li>
<li><strong>strict</strong> (<em>boolean</em>) – Whether to include the
bare wildcards in formatting. For example, if you have a wildcards
called ‘seq_type’, without strict mode, you can access it with
{seq_type} or {wildcards.seq_type}, whereas in strict mode, only the
latter option is possible. This mode is useful if a wildcard has the
same name as a rule variable, namely wildcards, input, output, threads,
resources.</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>A Snakemake-compatible input file or parameter
function.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>function</p></td>
</tr>
</tbody>
</table>

<!-- -->

`oncopipe.``walk_through_dict`<span class="sig-paren">(</span>*dictionary*, *end_fn*, *max_depth=None*, *\_trace=None*, *\_result=None*, *\*\*kwargs*<span class="sig-paren">)</span><a href="#oncopipe.walk_through_dict" class="headerlink"
title="Permalink to this definition">¶</a>
Runs a function at a given level in a nested dictionary.

If max_depth is unspecified, end_fn() will be run whenever the recursion
encounters an object other than a dictionary.

<table class="docutils field-list" data-frame="void" data-rules="none">
<tbody data-valign="top">
<tr class="odd field-odd field">
<th class="field-name">Parameters:</th>
<td class="field-body"><ul>
<li><strong>dictionary</strong> (<em>foo</em>) – The dictionary to be
recursively walked through.</li>
<li><strong>end_fn</strong> (<em>function</em>) – THe function to be run
once recursion ends, either at max_depth or when a non-dictionary is
encountered.</li>
<li><strong>max_depth</strong> (<em>int,</em> <em>optional</em>) – How
far deep the recursion is allowed to go. By default, the recursion is
allowed to go as deep as possible (i.e., until it encounters something
other than a dictionary).</li>
<li><strong>_trace</strong> (<em>tuple,</em> <em>optional</em>) – List
of dictionary keys used internally to track nested position.</li>
<li><strong>_result</strong> (<em>dict</em>) – Used internally to pass
new dictionaries and avoid changing the input dictionary.</li>
<li><strong>**kwargs</strong> (<em>key-value pairs</em>) – Argument
values that are passed to end_fn().</li>
</ul></td>
</tr>
<tr class="even field-even field">
<th class="field-name">Returns:</th>
<td class="field-body"><p>A processed dictionary. The input dictionary
remains unchanged.</p></td>
</tr>
<tr class="odd field-odd field">
<th class="field-name">Return type:</th>
<td class="field-body"><p>dict</p></td>
</tr>
</tbody>
</table>

</div>

</div>

</div>

</div>
