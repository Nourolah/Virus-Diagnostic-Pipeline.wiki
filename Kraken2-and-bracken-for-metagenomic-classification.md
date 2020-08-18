## **Pipeline for Taxonomy Classification**

This is a job script written for slurm environment.

**The code below yields some files per each sample, but use `bracken.final.report` as the final results that could be inspected for virus presence and its read counts.**

Here is the summary of steps:
1. Metagenomic classification of raw reads using `Kraken2`.
2. Re-estimation of obtained read counts using `bracken`.

```
### Using the bracken website for more documentation = https://ccb.jhu.edu/software/bracken/index.shtml?t=manual

#!/bin/bash
#SBATCH --job-name=bracken
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=15
#SBATCH --mem-per-cpu=10G
#SBATCH --time=9-23:59
#SBATCH --mail-type=ALL
#SBATCH --mail-user=nosoltani@ucdavis.edu
#SBATCH --output=%x.%j.out

module load python
module load kraken2

kraken2 --db /software/kraken2/2.0.8-beta/lssc0-linux/db \
--threads 30 --report /nosoltan/kraken2/kraken.report \
--output /nosoltan/kraken2/kraken.tab \
--memory-mapping \   # avoid loading database into RAM
--use-names \
/nosoltan/kraken2/FT293_S7_R1_001.subset.fastq


module load bracken

bracken -d /software/kraken2/2.0.8-beta/lssc0-linux/db \
-i /nosoltan/kraken2/kraken.report \
-o /nosoltan/kraken2/bracken.final.report
```
