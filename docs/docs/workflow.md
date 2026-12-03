# Example workflow

=== "Chao's estimator (recommended)"

    ```bash
    # Run Chao's estimator on a BAM file, with bootstrap confidence intervals
    methurator gt-estimator --genome hg19 my_sample.bam --compute_ci

    # Plot the results
    methurator plot --summary output/methurator_summary.yml
    ```

    ![Saturation curve from gt-estimator](images/example_gt.png)

    [:material-open-in-new: Open the interactive plot](images/example_gt.html){ .md-button target="_blank" }

=== "Downsampling"

    ```bash
    # Downsample the BAM file
    methurator downsample --genome hg19 my_sample.bam

    # Plot the results
    methurator plot --summary output/methurator_summary.yml
    ```

    ![Saturation curve from downsample](images/example.png)

    [:material-open-in-new: Open the interactive plot](images/example.html){ .md-button target="_blank" }

## Reading the plot

The plots are saved in `output/plots/` as interactive HTML files. They show:

- the predicted number of CpGs as a function of sequencing depth
- the **asymptote**: the theoretical maximum number of CpGs (at `t = 1000`), which is also used to compute the saturation values
- the number of reads at each `t`
- confidence intervals, if they were computed
