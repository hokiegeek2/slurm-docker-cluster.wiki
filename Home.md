The slurm-docker-cluster project is focused upon enabling slurm deployments of Chapel applications.

**Chapel Installation**

1. Startup the cluster and shell into the slurmbctld container:

```
docker-compose up -d
docker exec -it slurmctld bash
```

2. [Download](https://chapel-lang.org/download.html) the Chapel tarball and follow these excellent instructions on the [Arkouda](https://github.com/Bears-R-Us/arkouda#prereq-linux) github site to install all Chapel dependencies.

3. Following the [Multilocale Chapel](https://chapel-lang.org/docs/usingchapel/multilocale.html?highlight=gasnet) build instructions, set the following environment variables to build Chapel to launch Chapel programs GASNet launcher using SLURM over MPI:

```
export CHPL_COMM=gasnet
export CHPL_COMM_SUBSTRATE=mpi
```

4. Set the CHPL_LAUNCHER to slurm-gasnetrun_mpi:

```
export CHPL_LAUNCHER=slurm-gasnetrun_mpi
```
