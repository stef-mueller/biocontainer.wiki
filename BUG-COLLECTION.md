# docker related
## Building docker container
Errors in building docker container from Dockerfile can be caused by naming. The name for container repositories must be all lowercase.

# singularity related
## pulling images from dockerhub
During pull of images singularity will save temporary data in /tmp folder. This may cause a `build error - no space left on device.`. In this case if it is ensured that there is enough space in the directory you are pulling the image, then the singularity temp folder can be set to a user specified path. Below an example:

```
SINGULARITY_LOCALCACHEDIR=<path/to/scratch/space>
SINGULARITY_CACHEDIR=<path/to/scratch/space>
SINGULARITY_TMPDIR=<path/to/scratch/space>


export SINGULARITY_LOCALCACHEDIR
export SINGULARITY_CACHEDIR
export SINGULARITY_TMPDIR
```

On CS Cluster UCL it is recommended to create a folder under `/scratch0/<username>`. This folder must be deleted after the build.