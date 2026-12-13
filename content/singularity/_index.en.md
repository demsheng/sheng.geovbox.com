---
title: singularity
weight: 9
pre: "<b></b>"
---

To use yade on CentOS and other clusters, use singularity to download an Ubuntu container, install yade in it, and pack it into a sif image that runs directly on the CentOS cluster:

```
singularity exec ubuntu2004.simg yade --version
```

### Patching the official yade image

```
singularity build yade2020.sif docker:registry.gitlab.com/yade-dev/docker-prod:ubuntu20.04

# running yade gives the error below; fix it as follows
#ImportError: libQt5Core.so.5: cannot open shared object file: No such file or directory
singularity build --sandbox yade2020/ yade2020.simg
su
singularity shell --writable ubuntu2004/
# optionally switch to a local mirror for faster downloads (see below)
apt-get install libqt5core5a
strip --remove-section=.note.ABI-tag /lib/x86_64-linux-gnu/libQt5Core.so.5
yade --version
exit

singularity build yade2020.simg yade2020/
singularity exec ubuntu2004.simg yade --version
```

### Building ubuntu2004.simg with yade from an Ubuntu 20.04 image

- Host system: `centos 7.0`
- sif images are read-only
- a sandbox is writable: software can be added or removed

```
#1. install singularity on centos
yum install singularity

#2. download the ubuntu20.04 image and build it as a sandbox
singularity build --sandbox ubuntu2004/ docker://homebrew/ubuntu20.04

## or
##2. download the ubuntu20.04 image as a sif, then convert the sif to a sandbox
#singularity build ubuntu2004.sif docker://homebrew/ubuntu20.04
#singularity build --sandbox ubuntu2004/ ubuntu20yade2018.simg

# install yade in the sandbox
# add/remove software as root; you are root inside and outside the sandbox
su
#########################################################################
# enter the sandbox interactively
singularity shell --writable ubuntu2004/
# switch to a local mirror (Tsinghua) for faster downloads
cp /etc/apt/sources.list /etc/apt/sources.list.backup
apt update
apt install vim
vim /etc/apt/sources.list
# write the following into sources.list
###
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal universe
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates universe
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security universe
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security multiverse
###
# install yade
apt install yade
# running yade gives the error below; fix it as follows
#ImportError: libQt5Core.so.5: cannot open shared object file: No such file or directory
apt-get install libqt5core5a
strip --remove-section=.note.ABI-tag /lib/x86_64-linux-gnu/libQt5Core.so.5
# test inside the sandbox
yade --version
# leave the sandbox
exit
#########################################################################

#4. convert the sandbox to simg (sif); the extension does not matter
singularity build ubuntu2004.simg ubuntu2004/
# if tmp cannot be found, run this on centos
mkdir /home/lichangsheng/tmp
# switch back to a normal user
su lichangsheng

#5. test outside the sandbox: 1) on this machine, 2) copy ubuntu2004.simg to the centos cluster and run
singularity exec ubuntu2004.simg yade --version
```

### Using `ubuntu20yade2018.simg` with `slurm` on Beijing Super Cloud Computing Center
- Run directly: `srun -n 1 -c 12 singularity exec /path/to/ubuntu20yade2018.simg  yade -j12 /path/to/GeoStructLab/shear/gen.py ./mat.txt`
- Submit with `Slurm`: `sbatch job.sh`, where `job.sh` is for example:
```
#!/bin/bash
#SBATCH --job-name=test
#SBATCH --partition=v6_384
#SBATCH -n 1
#SBATCH -c 8
#SBATCH -t 14400
#SBATCH --output=%j.out
#SBATCH --error=%j.err

source /public1/soft/modules/module.sh
module load singularity/3.5.3-wzm
export GSL=/path/to/GeoStructLab

#singularity exec /path/to/ubuntu20yade2018.simg yade --version
#time singularity exec /path/to/ubuntu20yade2018.simg yade -n -x -j8 /path/to/scripty.py

time srun -n 1 -c 8 singularity exec /path/to/yade2020.simg yade -n -x -j8 /path/to/script.py ./matCohFricCai2016.txt
```
**Important:**

- In `script.py`, set `O.run(wait=True)` so yade does not enter interactive mode and waits until the computation finishes.
- `-n` do not start the GUI
- `-x` exit yade after `script.py` finishes

### Using `ubuntu20yade2018.simg` with `LSF` at the Nanjing University HPC center
- Run directly: `singularity exec /path/to/ubuntu20yade2018.simg  yade -j12 /path/to/scripy.py`
- Submit with `LSF`: `bsub < lsf.sh`, where `lsf.sh` is for example:
```
#!/bin/bash
#
#BSUB -J cs
#BSUB -q mpi
#BSUB -n 24
#BSUB -R "span[ptile=24]"

# for singularity
export PATH=/opt/singularity-3.7.0/bin:$PATH
export LD_LIBRARY_PATH=/opt/singularity-3.7.0/lib/singularity:$LD_LIBRARY_PATH
export MANPATH=$MANPATH:/opt/singularity/3.7.0/share/man

#singularity exec /path/to/ubuntu20yade2018.simg yade --version

time singularity exec /path/to/ubuntu20yade2018.simg yade -n -x -j24 /path/to/script.py
```

**Important:**

- In `script.py`, set `O.run(wait=True)` so yade does not enter interactive mode and waits until the computation finishes.
- `-n` do not start the GUI
- `-x` exit yade after `script.py` finishes

### Advanced: running containers with Singularity
- https://cloud.tencent.com/developer/article/1478616

#### Pulling existing images
As with Docker, Singularity needs an image first; it can pull existing images from Singularity Hub or Docker Hub.

```
Singularity Hub
singularity -d build lolcow.simg shub://GodloveD/lolcow

Docker Hub
singularity -d build lolcow.simg docker://godlovedc/lolcow
singularity -d build centos.simg docker://centos
singularity -d build ubuntu.simg docker://ubuntu
```

#### Interactive shell
```
$ singularity shell ubuntu.simg
Singularity: Invoking an interactive shell within container...

Singularity ubuntu.simg:~> pwd
/home/admin
Singularity ubuntu.simg:~> id
uid=1000(admin) gid=1000(admin) groups=1000(admin),10(wheel)
```

#### Run one command and exit
```
$ singularity exec ubuntu.simg bash -c  "pwd && id"
/home/admin
uid=1000(admin) gid=1000(admin) groups=1000(admin),10(wheel)
```

### Running a container
```
$ singularity run ubuntu.simg
admin@bdmaster:~$ pwd
/home/admin
admin@bdmaster:~$ id
uid=1000(admin) gid=1000(admin) groups=1000(admin),10(wheel)
```

#### Background instances

```
start instances
$ singularity instance.start ubuntu.simg test1
$ singularity instance.start ubuntu.simg test2
```

#### Listing instances
```
$ singularity instance.list
DAEMON NAME      PID      CONTAINER IMAGE
test1            14172    /home/admin/ubuntu.simg
test2            14239    /home/admin/ubuntu.simg
```

#### Working with instances
Use shell, exec or run to run commands in the container

- Enter the container with shell
```
$ singularity shell instance://test1
Singularity ubuntu.simg:~> ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
admin      1     0  0 03:14 ?        00:00:00 singularity-instance: admin [test1]
admin      3     0  3 03:14 pts/0    00:00:00 /bin/bash --norc
admin      4     3  0 03:14 pts/0    00:00:00 ps -ef
```
- Run a command with exec
```
$ singularity exec instance://test1 ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
admin      1     0  0 03:14 ?        00:00:00 singularity-instance: admin [test1]
admin      6     0  0 03:15 pts/0    00:00:00 ps -ef
```

- Stop instances
```
$ singularity instance.stop test1
$ singularity instance.stop test2
```

- Bind directories
The "-B" option of shell, run, instance.start and other commands mounts volumes like Docker's "-v", e.g.:
```
$ singularity shell -B /apps:/apps ubuntu.simg
```

### References (mostly in Chinese)
- Running containers with Singularity https://cloud.tencent.com/developer/article/1478616
- Building images from a sandbox https://cloud.tencent.com/developer/article/1478617
- Building Singularity container images https://zhuanlan.zhihu.com/p/138806519
- Singularity quick start https://blog.csdn.net/CODE_RabbitV/article/details/120440819
- Basic singularity usage https://blog.csdn.net/HackerTom/article/details/116355126
- Converting Docker images to Singularity https://blog.csdn.net/weixin_39505820/article/details/122582164
- Containers (SJTU HPC docs) https://docs.hpc.sjtu.edu.cn/container/index.html
- Container engine: Singularity guide https://zhuanlan.zhihu.com/p/448811231
- Singularity tutorial and Docker-to-Singularity pitfalls https://blog.csdn.net/Tanqy1997/article/details/125304273
- Images https://hub.docker.com/
- Singularity user guide https://docs.sylabs.io/guides/3.1/user-guide/index.html
