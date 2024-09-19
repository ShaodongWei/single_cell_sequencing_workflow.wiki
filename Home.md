# Snakemake Single-Cell Sequencing Workflow
## Overview
This pipeline is designed to preprocess single-cell sequencing data by handling file renaming, demultiplexing, pruning based on read thresholds, calculating demultiplexed read percentages, quality control, mapping reads to a reference, and analyzing depth coverage.

# Getting Started
## Prerequisites
### Before using the pipeline, ensure you have the following installed:

Snakemake: [Installation guide](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) 

conda: installation guide (https://conda.io/projects/conda/en/latest/user-guide/install/index.html) 

# How to Use the Pipeline
## 1. Clone the Repository
First, clone the repository containing the Snakemake pipeline to your local machine:

```bash
git clone https://github.com/username/single_cell_sequencing_workflow.git
cd single_cell_sequencing_workflow
```
## 2. Set up the configuration file 

functions: "/path/to/functions.sh"
fastq1: "/path/to/data/KP_R1.fastq" #specify input files 
fastq2: "/path/to/data/KP_R2.fastq" 
output_directory: "/path/to/snakemake/output4" 
barcode1: "/path/to/snakemake/barcode/barcode3.fa"
barcode2: "/path/to/snakemake/barcode/barcode2.fa"
barcode3: "/path/to/snakemake/barcode/barcode1.fa"
primer: "/path/to/snakemake/primer/primer.fa"
reference: "/path/to/snakemake/reference_plas/KP_fa" # the sample name has to be "_" separated. 

# threads to use, better to be same as the specified in snakemake 
threads: 4

# prune samples based on reads 
min_reads: 10
max_reads: 

# cutadapt 
cutadapt_error_rate: 0.125
cutadapt_overlap_minlength: 8

# trimmomatic average quality with the sliding windows
trimmomatic_quality : 15




## 3. Run the snakemake

### run the entire pipeline 
snakemake --cores <threads> --use-conda  # conda will install dependencies into isolated environment for each step 

### run a specific step 
snakemake list # to show steps

snakemake <step> --cores <threads> --use-conda #




