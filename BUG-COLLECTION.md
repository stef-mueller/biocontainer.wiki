# docker related
## Building docker container
name for container repository needs to be all lowercase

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