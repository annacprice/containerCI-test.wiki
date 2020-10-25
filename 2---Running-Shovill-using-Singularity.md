Use the `scripts/singularity_download.sh` script to download and build all the singularity images associated with this repo. Alternatively, to just download the latest version of the shovill image:
```
singularity pull --name shovill-latest.sif docker://annacprice/shovill:latest
```

Singularity automatically binds your current working directory to the container. So if your current working directory contains the .sif image and the reads you want to assemble:
```
shovill-latest.sif        R1_001.fq.gz        R2_001.fq.gz
```

Then all you have to do to run the shovill container is:
```
singularity exec shovill-latest.sif shovill --cpus 4 --R1 R1_001.fq.gz --R2 R2_001.fq.gz --outdir shovill
```
and the output from shovill will be saved in `$(pwd)/shovill`

You can also use 'nohup &' to run the container in the background
```
nohup singularity exec shovill-latest.sif shovill --cpus 4 --R1 R1_001.fq.gz --R2 R2_001.fq.gz --outdir shovill &
```