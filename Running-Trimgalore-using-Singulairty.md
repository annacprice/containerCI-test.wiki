To download the latest trimgalore image from Singularity Hub:
```
singularity pull --name trimgalore-latest.sif shub://annacprice/containerCI-test:trimgalore-latest
```

Singularity automatically bounds your current working directory to the container. So if your current working directory contains the .sif image and the reads you want to trim:
```
trimgalore-latest.sif        R1_001.fastq.gz        R2_001.fastq.gz
```

Then all you have to do to run the trimgalore container is:
```
singularity exec trimgalore-latest.sif trim_galore --fastqc --paired R1_001.fastq.gz R2_001.fastq.gz
```
\
If you want to run the trimgalore container for several pairs of reads, then you can write a bash script like the following:
```
#!/bin/bash

for file1 in *R1*fastq.gz
do
file2=${file1/R1/R2}
trim_galore --fastqc --paired $file1 $file2
done
```
and then run the bash script with the trimgalore container:
```
singularity exec trimgalore-latest.sif /bin/bash bash_script.sh
```