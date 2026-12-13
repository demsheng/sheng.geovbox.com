---
title: PBS
weight: 11
pre: "<b></b>"
---

Reference: https://www.jianshu.com/p/2f6c799ca147

#### List, submit, delete

+ `qstat` list jobs
+ `qstat -n` details, including the nodes used
+ `qsub  pbs.sh` submit

	Content of `pbs.sh`:

	```
	#PBS -N sheng ## a job name for easy identification
	#PBS -l nodes=1:ppn=12 ## 1 node, 12 cores per node
	vboxdaily push.py
	vbox2jpg --dir=./data
	convert -delay 100 ./data/*[0-9].jpg -loop 0 ./data/process.gif
	```
+ `qdel 31` delete job 31

    ```
    [zhangsan@mu01 ~]$ qsub pbs.sh
    28.mu01

    [zhangsan@mu01 ~]$ qstat

    Job id                    Name             User            Time Use S Queue
    ------------------------- ---------------- --------------- -------- - -----
    31.mu01                    zhangsan         lichangsheng    00:00:13 R batch

    [zhangsan@mu01 ~]$ qdel 28

    [zhangsan@mu01 ~]$ qstat
    Job id                    Name             User            Time Use S Queue
    ------------------------- ---------------- --------------- -------- - -----
    31.mu01                    sheng            lichangsheng    00:22:43 C batch
    ```

    | Job id | Name    | User   | Time Use   | S        | Queue |
    | ------ | ------- | ------ | ---------- | -------- | ----- |
    | job ID | job name | submitter | run time | job state | queue |

Common job states S:

- Q queued
- R running
- C completed
- E exiting
- H held

PBS (Portable Batch System) was originally developed at NASA Ames Research Center as a package for heterogeneous computing networks, providing flexible batch processing, especially for high-performance computing such as clusters, supercomputers and massively parallel systems. Main features: open source and free; supports batch and interactive jobs, serial and various parallel jobs.

#### Job control
- qsub: submit a job
- qdel: cancel a job
- qsig: send a signal to a job
- qhold: hold a job
- qrls: release a held job
- qrerun: rerun a job
- qmove: move a job to another queue
- qalter: change job resource attributes

#### Job monitoring
- qstat: show job status
- showq: list all jobs

#### Node status
- pbsnodes: list the status and attributes of all nodes

#### PBS job attributes

Job attributes can be set in two ways:

- as command-line options to qsub;
- with #PBS lines in the PBS script.

Common job attributes:

| Attribute | Value | Description |
| :----- | :----- | :----- |
| -l | comma-separated resource list | resources needed by the job |
| -N | job name | job name |
| -o | file path | standard output file |
| -e | file path | standard error file |
| -p | integer from -1024 to +1023 | job priority; larger is higher |
| -q | queue name | queue |

Common job resources:

| Resource | Value | Description |
| :----- | :----- | :----- |
| nodes | node specification | compute nodes needed |
| walltime | hh:mm:ss | maximum wall-clock time |
| cput | hh:mm:ss | maximum CPU time |
| mem | positive integer, optionally followed by b, kb, mb, gb | maximum memory |
| ncpus | positive integer | number of CPUs |

Node specifications:

1. number of nodes: `nodes=<num nodes>`
2. number of nodes and processors per node: `nodes=<num nodes>:ppn=<num procs per node>`
3. specific nodes: `nodes=<list of node names separated by '+'>`

#### PBS environment variables

| Variable    | Description                                               |
| --------------- | ---------------------------------------------------- |
| PBS_ENVIRONMENT | PBS_BATCH for batch jobs, PBS_INTERACTIVE for interactive jobs |
| PBS_JOBID       | job ID assigned by PBS                |
| PBS_JOBNAME     | job name given by the user                          |
| PBS_NODEFILE    | file listing the compute nodes of the job           |
| PBS_QUEUE       | queue the job runs in                       |
| PBS_O_HOME      | HOME where qsub was run           |
| PBS_O_PATH      | PATH where qsub was run           |
| PBS_O_SHELL     | SHELL where qsub was run          |
| PBS_O_HOST      | host where qsub was run                       |
| PBS_O_QUEUE     | original queue of the submitted job                 |
| PBS_O_WORKDIR   | absolute path where qsub was run              |

#### Submitting batch jobs
`qsub [options] <control script>`

Submitted jobs usually wait in the queue; PBS schedules them by priority and available resources.

A PBS script is a Linux shell script in which special comments (#PBS) set job attributes. Example:

```
#!/bin/bash

# file: example.pbs

### set job name
#PBS -N example-job
### set output files
#PBS -o example.stdout
#PBS -e example.stderr
### set queue name
#PBS -q example-queue
### set number of nodes
#PBS -l nodes=2:ppn=4

# enter job's working directory
cd $PBS_O_WORKDIR

# get the number of processors
NP=`cat $PBS_NODEFILE | wc -l`

# run an example mpi4py job
mpirun -np $NP -machinefile $PBS_NODEFILE python example_mpi4py.py
```

Submit it with `qsub example.pbs`.

#### Cancelling or stopping jobs
You need the job ID, which qstat shows.

#### Cancel a queued job
`qdel <job ID>`

#### Stop a running job
Send it the KILL signal: `qsig -s KILL <job ID>`

#### Interactive jobs
`qsub -I [options]`

For example, an interactive job on 2 nodes in example-queue: `qsub -I -l nodes=2 -q example-queue`

Once PBS allocates the resources you are placed on the first allocated node and can run interactive work in its terminal. Leave with `exit` or `Ctrl+D`.
