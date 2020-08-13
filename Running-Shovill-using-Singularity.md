To download the latest shovill image from Singularity Hub:
```
singularity pull --name shovill-latest.sif shub://annacprice/containerCI-test:shovill-latest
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