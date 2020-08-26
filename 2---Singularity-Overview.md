Singularity is a container engine which can be used to deploy software packages in a lightweight, standalone, and reproducible environment. Using containers, software is packaged with its dependencies and is isolated from the host machine. This ensures software runs uniformly regardless of infrastructure.

Singularity automatically binds the current working directory to the container for ease of running.

## Useful Definitions
### Singularity recipe

A Singularity recipe is text file which provides instructions to Singularity on how to build the Singularity image.

### Images

Images act as a snapshot of a container that Singularity can build upon. They usually have the file extension .sif

### Containers

At runtime images become containers.