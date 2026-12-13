---
title: LSF
weight: 10
pre: "<b></b>"
---

Based on [Jianshu](https://www.jianshu.com/p/601ca9f33b31)

#### Introduction
LSF (Load Sharing Facility) is a widely used job scheduler with high throughput and flexible configuration. With central monitoring and scheduling, LSF makes full use of CPU, memory and disk resources.

Common commands

- bqueues: list queues
- bhosts: list compute nodes
- lsload: show load
- bsub: submit a job
- bjobs: show job status
- bkill: kill a job
- bpeek: show a job's standard output
- bhist: job history

### Submitting jobs with bsub

#### Ways to use bsub
There are three ways to submit a job with bsub:

1. give all options on the command line;
2. submit interactively in the bsub prompt;
3. write a job script for bsub.

#### Options on the command line

```
$ bsub -n 4 -q example-queue -o example.out ./example "-input data.txt"
```

where

- -n number of processors;
- -q queue to run in;
- -o output file for job information;
- "-input data.txt" is the command-line argument passed to the program example.

This suits simple jobs; more complex control needs a job script.

#### Job scripts

An LSF job script is a shell script in which lines starting with #BSUB give bsub options. Example:

```
# example.lsf

#BSUB -L /bin/bash
#BSUB -J example-mpi4py
#BSUB -q example-queue
#BSUB -n 4
#BSUB -o example.out
#BSUB -e example.err

mpirun python example-mpi4py.py
```

where

- -L shell to run the script with (default /bin/sh);
- -J job name;
- -q queue;
- -n number of processes;
- -o standard output file;
- -e error output file.

Submit the script with:

```
$ bsub < example.lsf
```

#### Interactive submission

Typing bsub and Enter opens the bsub prompt, where you enter job options and programs. Several jobs with the same options can be submitted at once:

```
$ bsub
bsub> -n 4
bsub> -q example-queue
bsub> -o example.out
bsub> PROG1
bsub> PROG2
bsub> PROG3
bsub> Ctrl+D
```

Press Ctrl+D to leave the bsub prompt.

#### Job information

List your running jobs with bjobs:

```
$ bjobs
```

Show the details of a job with -l and its JOBID:

```
$ bjobs -l JOBID
```

#### Killing a job

```
$ bkill JOBID
```
