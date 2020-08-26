Use the `scripts/singularity_download.sh` script to download and build all the singularity images associated with this repo. Alternatively, to just download the latest version of the kraken2 image:
```
singularity pull --name kraken2-latest.sif docker://annacprice/kraken2:latest
```

Singularity automatically binds your current working directory to the container. So if your current working directory contains the .sif image, then all you have to do to run the kraken2 container is:
```
singularity exec kraken2-latest.sif kraken2 --db path/to/database/minikraken2_v1_8GB --paired path/to/reads/R1_001.fastq.gz path/to/reads/R2_001.fastq.gz --report kraken_report.txt
```
specifying the path to the kraken2 database and the reads you want to classify.

The output report from kraken2 `kraken_report.txt` is saved as in the current working directory.