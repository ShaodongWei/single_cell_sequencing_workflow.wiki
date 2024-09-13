# Snakemake Single-Cell Sequencing Workflow
## Overview
This pipeline is designed to preprocess single-cell sequencing data by handling file renaming, demultiplexing, pruning based on read thresholds, calculating demultiplexed read percentages, quality control, mapping reads to a reference, and analyzing depth coverage.

# Getting Started
## Prerequisites
### Before using the pipeline, ensure you have the following installed:

Snakemake: [Installation guide](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) 

Singularity: Required to run the containerized tools using Docker images. [Installation guide](https://docs.sylabs.io/guides/3.0/user-guide/installation.html). 

# How to Use the Pipeline
## 1. Clone the Repository
First, clone the repository containing the Snakemake pipeline to your local machine:

```bash
git clone https://github.com/username/single_cell_sequencing_workflow.git
cd single_cell_sequencing_workflow
```

I recommend you to prepare all input files at the same working directory as where the snakefile, functions.sh and config.yaml are located. Otherwise, you have to use the extra parameter ```--singularity-args "--bind /path/to/directry1_or_fie1,/path/to/file2_or_directory2" ``` to bind files or directories to the singularity environment, in order to run the pipeline. 



