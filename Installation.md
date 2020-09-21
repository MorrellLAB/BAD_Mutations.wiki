# Installing BAD_Mutations
To install BAD_Mutations, simply clone the GitHub respository:

```bash
git clone https://github.com/MorrellLAB/BAD_Mutations.git
```

## `dev` Functionality
To access experimental functionality in the `dev` branch of BAD_Mutations, "checkout" the `dev` branch of the repository:

```bash
cd BAD_Mutations/
git checkout dev
```

## Installing Dependencies
BAD_Mutations requires the following packages:

-   Python 3.x
-   [PASTA](https://github.com/smirarab/pasta)
-   [HyPhy 2.3](http://hyphy.org/resources/)
-   [BLAST+](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
-   [MAFFT](https://mafft.cbrc.jp/alignment/software/)
-   [FastTree](http://www.microbesonline.org/fasttree/)
-   [BioPython](https://biopython.org/)
-   [Clustal-omega](http://www.clustal.org/omega/)

The YAML file provided in `Supporting/bad_mutations.yml` defines a [Conda](https://docs.conda.io/en/latest/) environment for BAD_Mutations. To install the Conda environment, run the following commands. **Note** if you are running on [MSI](https://www.msi.umn.edu/) systems, then you must run `module load python3` before using `conda`:

```bash
conda env create -f /path/to/BAD_Mutations/Supporting/bad_mutations.yml
conda activate bad_mutations
```

The `PASTA` aligner requires that you set a path to the `MAFFT` alignment program. This requires some manual editing of the Conda environment startup scripts:

```bash
mkdir -p \
    ${CONDA_PREFIX}/etc/conda/activate.d \
    ${CONDA_PREFIX}/etc/conda/deactivate.d

touch \
    ${CONDA_PREFIX}/etc/conda/activate.d/env_vars.sh \
    ${CONDA_PREFIX}/etc/conda/deactivate.d/env_vars.sh
```

Edit `${CONDA_PREFIX}/etc/conda/activate.d/env_vars.sh` to look like the following:

```bash
#!/bin/sh
export PASTA_TOOLS_DEVDIR="${CONDA_PREFIX}/bin"
```

Edit `${CONDA_PREFIX}/etc/conda/deactivate.d/env_vars.sh` to look like the following:

```bash
#!/bin/sh
unset PASTA_TOOLS_DEVDIR
```

Deactivate and re-activate the Conda environment to set the environment variable. You should now be able to run BAD_Mutations with all its dependencies. This uses the commands below:

```bash
conda deactivate
conda activate bad_mutations
```


If you cannot use Conda, then these packages are available in most package managers for Linux. They are also available via [Homebrew](https://brew.sh/) for MacOS.
