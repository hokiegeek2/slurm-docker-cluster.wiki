The slurm-docker-cluster project is focused upon enabling slurm deployments of Chapel applications.

**Various Slurm Commands**

```
# Check the status of the slurm cluster
[root@slurmctld /]# sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST 
normal*      up 5-00:00:00      1  alloc c1 
normal*      up 5-00:00:00      1   idle c2 

# Get list of active jobs
[root@slurmctld /]# squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON) 
                24    normal       sh  arkouda  R   15:06:06      1 c1 
[root@slurmctld /]# 

# Cancel an active job 
[root@slurmctld /]# scancel 24
[root@slurmctld /]# squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON) 
[root@slurmctld /]# 

# Get result of job
scontrol show job

```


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
