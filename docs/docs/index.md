# 🧬 methurator

**methurator** is a Python package to estimate **CpG sequencing saturation**
for DNA methylation sequencing data: how many more CpGs you would detect if you
sequenced deeper, and how close a sample already is to the maximum.

It supports two complementary approaches:

1. **Chao's estimator** (`gt-estimator`, recommended): extrapolates CpG discovery beyond the observed depth from a single BAM.
2. **Empirical downsampling** (`downsample`): subsamples the BAM and fits a saturation curve.

## Key features

- Extrapolate CpG discovery beyond the observed sequencing depth
- Compute the theoretical asymptote (maximum number of detectable CpGs)
- Optional bootstrap confidence intervals
- Interactive HTML plots
- Available on PyPI, Bioconda and as a BioContainer

## Supported data

methurator only needs an aligned, coordinate-sorted BAM file. It **counts the
reads covering each CpG**; it does not use the methylation calls. That count is
the same whichever conversion chemistry was used, so methurator works on:

| Protocol                                     | Notes                                                                  |
| -------------------------------------------- | ---------------------------------------------------------------------- |
| WGBS / bisulfite sequencing                  | e.g. Bismark or bwa-meth alignments                                    |
| Enzymatic conversion (EM-seq)                | same as WGBS                                                           |
| RRBS                                         | add `--rrbs` so duplicate reads are kept                               |
| **TAPS**                                     | methylated C is converted instead of unmethylated C; coverage is the same |
| **Illumina 5-Base**                          | e.g. bwa-mem / bwa-mem3 alignments                                     |

## Where to next?

<div class="grid cards" markdown>

- :material-download: **[Installation](installation.md)**: pip, Bioconda or Docker
- :material-rocket-launch: **[Quick start](quickstart.md)**: run your first saturation analysis
- :material-file-tree: **[Output files](output.md)**: what is in the summary YAML
- :material-function-variant: **[Methodology](methodology.md)**: how saturation is estimated

</div>
