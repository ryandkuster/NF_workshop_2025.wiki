# Setting up the project directory

## Accessing the server

If you're comfortable using ssh on your own, feel free to. Otherwise, Head over to [Open OnDemand](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/open-ondemand-user-guide-isaac-ng/), login, then click on the `Clusters` drop-down tab, then `ISAAC Shell Access`.

Attendees of this workshop have a dedicated project directory on ISAAC-NG.

```
cd /lustre/isaac24/proj/UTK0411
```

After changing to UTK0411, go ahead and make a project directory with your username.

Then clone the NF_workshop repository.

```
mkdir $USER
cd $USER
git clone https://github.com/ryandkuster/NF_workshop_2025.git
```

We'll need a few small files for the workshop, so change into the `raw_data` directory and download the files using wget.

```
cd /lustre/isaac24/proj/UTK0411/$USER/NF_workshop_2025/raw_data/fastq_seqs
bash get_fastq_seqs.sh
cd /lustre/isaac24/proj/UTK0411/$USER/NF_workshop_2025/raw_data/refs
bash get_refs.sh
```


# Request interactive computing resources using salloc

The srun command, like many slurm commands, requires users to request a project account, partition, qos, nodes, ntasks, and time. Here's an example request for a node with 2 maximum processes running at a given time.

```
srun --account isaac-UTK0411 \
     --partition=short \
     --qos=short \
     --nodes=1 \
     --cpus-per-task=20 \
     --mem=20G \
     --time=0-03:00:00 \
     --pty /bin/bash
```

After running the command, you should your prompt has changed from "login" to a node name.

If you ever want to check which node was allocated, or see your time utilized, run the following from any node:

```
squeue -u $USER
squeue --me # identical to above
```

# Using module to load Nextflow

To see available modules:

```
module avail
```

This displays all currently installed packages, and we can see `nextflow/20.04.1-gcc(default)` and `nextflow/23.10.0` are possibly packages we can load. Let's load the newest version:

```
module load nextflow/23.10.0
```

Then confirm it is available in your environment by running:

```
nextflow -version
```

By default, Singularity is already available on ISAAC-NG. To see the version run:

```
singularity --version
```


# Cancelling requested jobs

Congratulations! You've accessed ISAAC-NG HPSC via `ssh`, requested an interactive session with `salloc` and `ssh`, searched and loaded packages using `module` and should be ready to perform most of the exercises in the labs. Remember, to exit your interactive session, simply type `exit`. Depending on the time requested for a resource, if you are truly finished and have exited the node, it is good practice to stop the resource from being needlessly used by running:

```
scancel <jobid>
```

The job id in this example would be 1140170, and you can always check by running squeue --me.

