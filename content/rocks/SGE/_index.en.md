---
title: SGE
weight: 9
pre: "<b></b>"
---

+ `qstat -u \*` list all jobs

+ `qstat -f`    show job usage on all compute nodes

+ `qsub  -l h=sand-0-0 sge.sh` submit sge.sh to node sand-0-0

+ Jobs stuck in `qw`
	- Case 1: SGE is not running. Log in to the compute node and start the service
		```
		cd $SGE_ROOT/default/common/
		sudo ./sgeexecd start
		```

	- Case 2: no cluster queue has been added to SGE
	SGE deployment: http://www.chenlianfu.com/?p=2441
	Parallel environment setup: http://blog.chinaunix.net/uid-24404943-id-3480812.html

		1. (Not sure whether SGE has to be reinstalled.) Installation: http://gridscheduler.sourceforge.net/CompileGridEngineSource.html

			```
			% tar zvxf SGE6.2u5p2.tar.gz
			% cd SGE6.2u5p2/source
			% ./aimk -no-java -no-jni -no-secure -spool-classic -no-dump -only-depend
			% ./scripts/zerodepend
			% ./aimk -no-java -no-jni -no-secure -spool-classic -no-dump depend
			% ./aimk -no-java -no-jni -no-secure -spool-classic -no-dump

			% export SGE_ROOT=/opt/SGE6
			% mkdir $SGE_ROOT
			% scripts/distinst -all -local -noexit
			% cd $SGE_ROOT
			% ./install_qmaster
			% ./install_execd
			```

		2. Add the cluster queue all.q: `qconf -aq all.q`
		3. Edit the all.q configuration: `qconf -mq all.q`

			```
			qname                 all.q
			# list the compute nodes here
			hostlist              node0.local node3.local node4.local node5.local \
						          node6.local node7.local node8.local node9.local \
						          node10.local node11.local node12.local node13.local \
						          compute-0-15.local
			seq_no                0
			load_thresholds       np_load_avg=1.75
			suspend_thresholds    NONE
			nsuspend              1
			suspend_interval      00:05:00
			priority              0
			min_cpu_interval      00:05:00
			processors            UNDEFINED
			qtype                 BATCH INTERACTIVE
			ckpt_list             NONE
			# parallel environment orte
			pe_list               orte make
			rerun                 FALSE
			# maximum number of threads per compute node
			slots                 8
			tmpdir                /tmp
			shell                 /bin/csh
			prolog                NONE
			epilog                NONE
			shell_start_mode      posix_compliant
			starter_method        NONE
			suspend_method        NONE
			resume_method         NONE
			terminate_method      NONE
			notify                00:00:60
			owner_list            NONE
			user_lists            NONE
			xuser_lists           NONE
			subordinate_list      NONE
			complex_values        NONE
			projects              NONE
			xprojects             NONE
			```

		4. Add a parallel environment: `qconf -ap orte`
		5. Edit the parallel environment: `qconf -mp orte`

			```
			pe_name            orte
			# maximum number of threads of the parallel environment
			slots              100
			user_lists         NONE
			xuser_lists        NONE
			start_proc_args    /bin/true
			stop_proc_args     /bin/true
			allocation_rule    $pe_slots
			control_slaves     FALSE
			job_is_first_task  TRUE
			urgency_slots      min
			accounting_summary FALSE
			```
			6. SGE commands
			```
			qconf -ae hostname     # add an execution host
			qconf -de hostname     # delete an execution host
			qconf -sel             # list execution hosts

			qconf -ah hostname     # add an admin host
			qconf -dh hostname     # delete an admin host
			qconf -sh              # list admin hosts

			qconf -as hostname     # add a submit host
			qconf -ds hostname     # delete a submit host
			qconf -ss              # list submit hosts

			qconf -ahgrp groupname # add a host group
			qconf -mhgrp groupname # modify a host group
			qconf -shgrp groupname # show members of a host group
			qconf -shgrpl          # list host groups

			qconf -aq queuename    # add a cluster queue
			qconf -dq queuename    # delete a cluster queue
			qconf -mq queuename    # modify a cluster queue
			qconf -sq queuename    # show a cluster queue
			qconf -sql             # list cluster queues

			qconf -ap PE_name      # add a parallel environment
			qconf -mp PE_name      # modify a parallel environment
			qconf -dp PE_name      # delete a parallel environment
			qconf -sp PE_name      # show a parallel environment
			qconf -spl             # list parallel environments

			qstat -f               # show execution host status
			qstat -u user          # show a user's jobs
			qhost                  # show execution host resources
			```

			Configure a queue with `qconf -mq queuename`: edit hostlist to choose which execution hosts the queue may use, and slots to set how many threads each host provides. This sets the queue's compute resources.
			After deployment, SGE normally creates a default host group @allhosts containing all execution nodes, and a default queue all.q containing all resources of all nodes (here they were not created). The default queue has the largest resources.

+ Limit the number of CPU cores per user

	`qconf -mrqs`
	```
	{
	   name         peruser_limit
	   description  "per user rule sets"
	   enabled      TRUE
	   limit        users {*} to slots=48
	}
	```
	`48` is the maximum number of CPU cores each user can use

[The following is based on https://blog.csdn.net/sinat_19628145/article/details/88654277](https://blog.csdn.net/sinat_19628145/article/details/88654277)

+ Host status: `qhost -q`
	- `BIP`	normal
	- `E`	error state
	- `a`	alarm (a generic indicator of badness)
	- `u`	unreachable
	- `d`	disabled by the administrator
	Operate on a node of a queue:
	clear the error: `qmod -c all.q@cca-train02`
	disable the node: `qmod -d all.q@cca-train02`
	enable the node: `qmod -e all.q@cca-train02`
	restarting: see below

+ Job status: `qstat -f`

	State | Meaning
	------|-------
	`r` | running |
	`t` | the job has hung the node; kill it immediately, it uses a lot of resources |
	`s` | suspended, usually because a higher-priority job took the resources |
	`dr/dt` | appears when deleting a job after its node died; it disappears only after the node reboots |
	`qw` | waiting; runs as soon as resources are free |
	`Eqw` | error when submitting the job |
	`hqw` | depends on another running job and starts when that one finishes |

	States in the `qstat -f` output

	```
	(a)larm, (u)nreachable, (E)rror state
	(au) whenever: - A node is down - A node is hung/frozen - Network problems
	```

	What to do in an error state?

	- Show the details of a job to find the error
		```
		qstat -j <job-id>
		qalter -w v job-id
		```
	- Bring a queue back from the error state
		```
		qmod -c all.q
		```
	- For `dr/dt`, try the following in order
		```
		qdel -j <job-id>
		qdel -f <job-id>
		sudo qdel -f <job-id>
		```
+ **Restart**

	- `[centos]:`

		```
		cd $SGE_ROOT/default/common/
		sudo ./sgemaster start
		sudo ./sgeexecd start
		```

	- `[linux]:`
		```
		sudo /etc/init.d/gridengine-exec stop
		```
