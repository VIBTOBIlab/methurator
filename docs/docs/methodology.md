# Methodology

methurator first extracts per-CpG read coverage from the BAM file with
[MethylDackel](https://github.com/dpryan79/MethylDackel). Only the **coverage**
is used, never the methylation level, so the estimate does not depend on the
conversion chemistry (bisulfite, enzymatic, TAPS or Illumina 5-Base). See
[Supported data](index.md#supported-data).

## 1. Chao's estimator (recommended)

`methurator gt-estimator` uses the approach of
[Chao Deng et al. (2018)](https://arxiv.org/abs/1607.02804), as implemented in
[preseqR](https://github.com/smithlabcode/preseqR). It builds on the
nonparametric empirical Bayes foundation of **Good and Toulmin (1956)** to model
sequencing saturation and extrapolate it to higher depths. The preseqR model
was reimplemented here and adapted to CpG saturation:

1. **Extract CpGs** from the BAM file with MethylDackel.
2. **Fit the Chao Deng et al. model** to the observed CpG counts.
3. **Predict future CpG discovery** with rational function approximations.
4. **Compute confidence intervals** with bootstrap resampling (if `--compute_ci` is set).

The **extrapolation factor** `t` is the ratio of a hypothetical total number of
reads to the observed number of reads:

- `t ≤ 1` is **interpolation** (within the observed depth); `t > 1` is **extrapolation**.
- At `t = 1` the prediction matches the observed CpGs; the number of reads at full depth is reported in the summary file.
- As `t` grows, the predictions approach the **asymptote**, the theoretical maximum number of CpGs (computed at `t = 1000`), which is used to compute saturation.

## 2. Downsampling

`methurator downsample` subsamples each BAM file to a set of fractions
(default: `0.1,0.2,0.4,0.6,0.8`). At each fraction it counts the **number of
reads** and the **number of unique CpGs covered by at least the minimum coverage**
(default: 3 reads).

It then fits an arctangent curve with `scipy.optimize.curve_fit`:

$$
y = \beta_0 \cdot \arctan(\beta_1 \cdot x)
$$

The arctangent grows asymptotically, like sequencing saturation. As
$x \to \infty$, it tends to the theoretical maximum number of CpGs:

$$
\text{asymptote} = \beta_0 \cdot \frac{\pi}{2}
$$

The **sequencing saturation** is then:

$$
\text{Saturation} = \frac{\text{Number of unique CpGs (≥ minimum coverage)}}{\text{Asymptote}}
$$

This estimates the maximum number of CpGs that infinite sequencing depth could
detect, and how close the sample already is to it.
