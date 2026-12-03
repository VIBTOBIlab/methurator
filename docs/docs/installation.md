# Installation

=== "Bioconda (recommended)"

    ```bash
    conda create -n methurator_env -c conda-forge -c bioconda methurator
    conda activate methurator_env
    ```

    This also installs the dependencies (SAMtools and MethylDackel).

=== "pip"

    ```bash
    pip install methurator
    ```

    !!! warning "External dependencies"
        pip only installs the Python package. You also need
        [SAMtools](https://www.htslib.org/) and
        [MethylDackel](https://github.com/dpryan79/MethylDackel) on your `PATH`.

=== "Docker / BioContainer"

    ```bash
    docker pull quay.io/biocontainers/methurator:2.2.0--pyhdfd78af_0
    docker run quay.io/biocontainers/methurator:2.2.0--pyhdfd78af_0 methurator -h
    ```

    All available tags are listed on
    [quay.io](https://quay.io/repository/biocontainers/methurator?tab=tags).

## Check the installation

```bash
methurator --version
methurator -h
```
