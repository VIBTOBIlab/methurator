# Quick start

The commands below use the small test files shipped in the
[repository](https://github.com/VIBTOBIlab/methurator/tree/main/tests/data).
Replace them with your own BAM and reference genome.

!!! info "Reference genome"
    Every command needs the reference genome the reads were aligned to: either a
    FASTA file (`--fasta`) or a supported genome name (`--genome hg38`), which is
    downloaded automatically.

## 1. Estimate saturation

=== "Chao's estimator (recommended)"

    The `gt-estimator` command extrapolates CpG discovery to depths beyond the
    one you sequenced.

    ```bash
    methurator gt-estimator --fasta tests/data/genome.fa tests/data/Ecoli.csorted.bam
    ```

    It writes `methurator_summary.yml`, which contains the run metadata, the model
    parameters and, for each sample and minimum coverage:

    - the extrapolation factor `t`, from 0 to `--t-max` (default: 10.0)
    - whether each point is interpolated (`t ≤ 1`) or extrapolated (`t > 1`)
    - the predicted total number of CpGs at each `t`
    - the theoretical asymptote (maximum CpGs, computed at `t = 1000`)
    - the number of reads at full sequencing depth (`t = 1`)
    - confidence intervals, if `--compute_ci` is set

=== "Downsampling"

    The `downsample` command subsamples the BAM to the given fractions and counts
    the CpGs at each coverage threshold.

    ```bash
    methurator downsample --fasta tests/data/genome.fa tests/data/Ecoli.csorted.bam
    ```

    It writes:

    - `methurator_cpgs_summary.yml`: unique CpGs detected in each downsampled BAM
    - `methurator_reads_summary.yml`: number of reads in each downsampled BAM
    - `methurator_summary.yml`: all of the above plus the run metadata, in one file

See [Output files](output.md) for the full structure of the summary file.

## 2. Plot the saturation curve

```bash
methurator plot --summary output/methurator_summary.yml
```

This writes interactive HTML plots to `output/plots/`, with the asymptote and
the number of reads at each `t`. See the [example workflow](workflow.md) for
what they look like.
