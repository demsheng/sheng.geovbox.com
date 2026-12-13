---
title: Reinstalling Rocks
weight: 14
pre: "<b></b>"
---



### 1. Reinstalling dependencies

#### 1. Installing the `convert` command

1. Option 1, see  https://blog.csdn.net/gaofuqi/article/details/26698547

	```
	cd /home/li_changsheng/bin/
	wget  http://www.imagemagick.org/download/ImageMagick-6.8.9-1.tar.gz
	tar xvf  ImageMagick-6.8.9-1.tar.gz
	cd ImageMagick-6.8.9-1
	./configure --prefix=/home/li_changsheng/bin/ImageMagick-6.8.9-1-install
	make install
	```
	- Pick a version at http://www.imagemagick.org/download/ and download it (I chose ImageMagick-6.9.10-71.tar.gz)
		```
		wget  http://www.imagemagick.org/download/ImageMagick-6.8.9-1.tar.gz
		```
	- Extract the downloaded file
		```
		tar xvf  ImageMagick-6.8.9-1.tar.gz
		```
	- Enter the extracted directory:
		```
		cd ImageMagick-6.8.9-1
		```
	- Configure; `--prefix` is important!
		```
		./configure --prefix=/home/li_changsheng/bin/ImageMagick-6.8.9-1-install
		```
	If jpeg support is missing, install jpeg first
	- Install jpeg:
	```
	yum install libjpeg* libpng* freetype* gd*
	```
	- Install ImageMagick
	```
 		make install
	```
	If `convert -resize 100x100 src.jpg des.jpg` succeeds, the installation works.

2. Option 2: run `yum install ImageMagick` on every node


### 2. Reinstalling the system
Reference:  http://www.rocksclusters.org/assets/usersguides/roll-documentation/base/6.2/install-frontend.html

1. Download the Rocks 6.2 ISO from the Rocks website and burn it to a disc (with UltraISO or the Windows 7 built-in burner; I forget which one worked)

2. Boot from the disc and install the head node

3. Run `insert-ethers` on the head node
4. Set the compute nodes to network boot; they are installed automatically

### 3. Problems

1. If you cannot log in to the compute nodes:

```
rocks set host sec_attr compute attr=root_pw
rocks sync host sec_attr compute
```

2. If SGE jobs stay in the `qw` state, reconfigure SGE; see [SGE]({{%relref "/rocks/SGE/_index.en.md" %}})


### 4. Renaming nodes
Reference:  https://blog.csdn.net/weixin_40203160/article/details/78404527

#### Renaming a single compute node
1. Change the host name in rocks

	```
	rocks set host name       compute-0-3       node13
	rocks set host interface  name node13  eth0 node13
	```

2. Change the name in `/etc/hosts` on the head node and the compute node

	```
	10.1.255.251    node13.local    node13
	```

3. On node13

	```
	mv /opt/gridengine/default/spool/compute* /opt/gridengine/default/spool/node13
	```

4. On the head node, in the directories
`/opt/gridengine/default/common/local_conf`
`/opt/gridengine/default/spool/qmaster/admin_hosts`
`/opt/gridengine/default/spool/qmaster/exec_hosts`
rename the files and update their contents

	```
	#compute-0-3      node13
	mv /opt/gridengine/default/common/local_conf/compute-0-3.local  /opt/gridengine/default/common/local_conf/node13.local
	sed -i "/conf_name/c\conf_name                    node3.local " /opt/gridengine/default/common/local_conf/node13.local
	mv /opt/gridengine/default/spool/qmaster/admin_hosts/compute-0-3.local  /opt/gridengine/default/spool/qmaster/admin_hosts/node13.local
	sed -i "/hostname/c\hostname  node3.local " /opt/gridengine/default/spool/qmaster/admin_hosts/node13.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-3.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node13.local
	sed -i "/hostname/c\hostname                    node13.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node13.local
	```

5. Restart SGE

	```
	/etc/init.d/sgemaster.sandbox stop
	/etc/init.d/sgemaster.sandbox start

	ssh node13 "/etc/init.d/sgeexecd.sandbox stop"
	ssh node13 "/etc/init.d/sgeexecd.sandbox start"
	```

#### Renaming many compute nodes

1. Change the host name in rocks
`rocks list host` lists the host names of all nodes. Script `1change.sh`:

	```
	#!/bin/bash
	rocksSetName()
	{
		rocks set host name   compute-0-3       node13
		rocks set host name   compute-0-13      node12
		rocks set host name   compute-0-2       node11
		rocks set host name   compute-0-12      node10
		rocks set host name   compute-0-1       node9
		rocks set host name   compute-0-9       node8
		rocks set host name   compute-0-0       node6
		rocks set host name   compute-0-10      node5
		rocks set host name   compute-0-7       node4
		rocks set host name   compute-0-11      node3
		rocks set host name   compute-0-8       node7
		rocks set host name   compute-0-6       node1
		rocks set host name   compute-0-14      node0
		for i in {3..13}
		do
			rocks set host interface  name node$i  eth0 node$i
		done
		rocks set host interface  name node1  eth0 node1
		rocks set host interface  name node0  eth0 node0
	}

	rocksSetName
	```

2. Change the system host names
`/etc/hosts` records the internal addresses and host names of the head and compute nodes. Edit it with vim, keeping IP addresses and host names matched

	```
	127.0.0.1       localhost.localdomain   localhost

	10.1.255.249    compute-0-15.local      compute-0-15
	10.1.255.250    node0.local     node0
	10.1.255.248    node1.local     node1
	10.1.255.242    node10.local    node10
	10.1.255.252    node11.local    node11
	10.1.255.241    node12.local    node12
	10.1.255.251    node13.local    node13
	10.1.255.243    node3.local     node3
	10.1.255.247    node4.local     node4
	10.1.255.244    node5.local     node5
	10.1.255.254    node6.local     node6
	10.1.255.246    node7.local     node7
	10.1.255.245    node8.local     node8
	10.1.255.253    node9.local     node9
	10.1.1.1        sandbox.local   sandbox
	172.18.127.150  sandbox.ecut.edu.cn
	```

	That is the change on the head node; every compute node needs the same change. Run the script `2change.sh`:

	```
	#!/bin/bash
	nodeHostname()
	{
		# modify the hostname
		for i in {3..13}
		do
		    ssh node$i "hostname node$i.local"
		    ssh node$i sed -i "/HOSTNAME/c\HOSTNAME=node$i.local" /etc/sysconfig/network
		done
		ssh node1 "hostname node1.local"
		ssh node1 sed -i "/HOSTNAME/c\HOSTNAME=node1.local" /etc/sysconfig/network
		ssh node0 "hostname node0.local"
		ssh node0 sed -i "/HOSTNAME/c\HOSTNAME=node0.local" /etc/sysconfig/network

		# modify the files /etc/hosts
		ssh node13  'sed -i "/10.1.255.251/c\10.1.255.251 node13.local node13  " /etc/hosts'
		ssh node12 'sed -i "/10.1.255.241/c\10.1.255.241 node12.local node12  " /etc/hosts'
		ssh node11 'sed -i "/10.1.255.252/c\10.1.255.252 node11.local node11  " /etc/hosts'
		ssh node10 'sed -i "/10.1.255.242/c\10.1.255.242 node10.local node10  " /etc/hosts'
		ssh node9  'sed -i "/10.1.255.253/c\10.1.255.253 node9.local node9  " /etc/hosts'
		ssh node8  'sed -i "/10.1.255.245/c\10.1.255.245 node8.local node8  " /etc/hosts'
		ssh node7  'sed -i "/10.1.255.246/c\10.1.255.246 node7.local node7  " /etc/hosts'
		ssh node6  'sed -i "/10.1.255.254/c\10.1.255.254 node6.local node6  " /etc/hosts'
		ssh node5  'sed -i "/10.1.255.244/c\10.1.255.244 node5.local node5  " /etc/hosts'
		ssh node4  'sed -i "/10.1.255.247/c\10.1.255.247 node4.local node4  " /etc/hosts'
		ssh node3  'sed -i "/10.1.255.243/c\10.1.255.243 node3.local node3  " /etc/hosts'
		ssh node1  'sed -i "/10.1.255.248/c\10.1.255.248 node1.local node1  " /etc/hosts'
		ssh node0  'sed -i "/10.1.255.250/c\10.1.255.250 node0.local node0  " /etc/hosts'

		for i in {3..13}
		do
		    ssh node$i "mv /opt/gridengine/default/spool/compute* /opt/gridengine/default/spool/node$i"
		done
		ssh node1 "mv /opt/gridengine/default/spool/compute* /opt/gridengine/default/spool/node1"
		ssh node0 "mv /opt/gridengine/default/spool/compute* /opt/gridengine/default/spool/node0"
	}

	nodeHostname

	```

3. Update the SGE configuration files
`/opt/gridengine/default/common/local_conf` holds one file per compute node:

	```
	-rw-r--r-- 1 sge sge 289 Nov  5 22:31 compute-0-15.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:23 node0.local
	-rw-r--r-- 1 sge sge 284 Oct 22 23:19 node10.local
	-rw-r--r-- 1 sge sge 284 Oct 22 23:18 node11.local
	-rw-r--r-- 1 sge sge 284 Oct 22 23:16 node12.local
	-rw-r--r-- 1 sge sge 283 Oct 22 22:42 node13.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:22 node1.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:22 node3.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:21 node4.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:21 node5.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:26 node6.local
	-rw-r--r-- 1 sge sge 282 Nov  6 12:30 node7.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:20 node8.local
	-rw-r--r-- 1 sge sge 283 Oct 22 23:19 node9.local
	-rw-r--r-- 1 sge sge 225 Oct 20 22:48 sandbox.local
	```

	Similar files are in two other directories,
`/opt/gridengine/default/spool/qmaster/admin_hosts` , `/opt/gridengine/default/spool/qmaster/exec_hosts`
and are changed the same way; sed handles them in bulk. Script `3sge_set.sh`:

	```
	#!/bin/bash

	#sge
	#compute-0-3      node13
	mv /opt/gridengine/default/common/local_conf/compute-0-3.local  /opt/gridengine/default/common/local_conf/node13.local
	sed -i "/conf_name/c\conf_name                    node3.local " /opt/gridengine/default/common/local_conf/node13.local
	mv /opt/gridengine/default/spool/qmaster/admin_hosts/compute-0-3.local  /opt/gridengine/default/spool/qmaster/admin_hosts/node13.local
	sed -i "/hostname/c\hostname  node3.local " /opt/gridengine/default/spool/qmaster/admin_hosts/node13.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-3.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node13.local
	sed -i "/hostname/c\hostname                    node13.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node13.local

	# compute-0-13      node12
	mv /opt/gridengine/default/common/local_conf/compute-0-13.local  /opt/gridengine/default/common/local_conf/node12.local
	sed -i "/conf_name/c\conf_name                    node12.local " /opt/gridengine/default/common/local_conf/node12.local
	mv /opt/gridengine/default/spool/qmaster/admin_hosts/compute-0-13.local  /opt/gridengine/default/spool/qmaster/admin_hosts/node12.local
	sed -i "/hostname/c\hostname  node12.local " /opt/gridengine/default/spool/qmaster/admin_hosts/node12.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-13.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node12.local
	sed -i "/hostname/c\hostname  node12.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node12.local

	# compute-0-2       node11
	mv /opt/gridengine/default/common/local_conf/compute-0-2.local   /opt/gridengine/default/common/local_conf/node11.local
	sed -i "/conf_name/c\conf_name                    node11.local " /opt/gridengine/default/common/local_conf/node11.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-2.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node11.local
	sed -i "/hostname/c\hostname                      node11.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node11.local

	# compute-0-12      node10
	mv /opt/gridengine/default/common/local_conf/compute-0-12.local  /opt/gridengine/default/common/local_conf/node10.local
	sed -i "/conf_name/c\conf_name                    node10.local " /opt/gridengine/default/common/local_conf/node10.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-12.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node10.local
	sed -i "/hostname/c\hostname                      node10.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node10.local


	#rocks set host name   compute-0-1       node9
	mv /opt/gridengine/default/common/local_conf/compute-0-1.local  /opt/gridengine/default/common/local_conf/node9.local
	sed -i "/conf_name/c\conf_name                    node9.local " /opt/gridengine/default/common/local_conf/node9.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-1.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node9.local
	sed -i "/hostname/c\hostname                      node9.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node9.local


	#rocks set host name   compute-0-9       node8
	mv /opt/gridengine/default/common/local_conf/compute-0-9.local  /opt/gridengine/default/common/local_conf/node8.local
	sed -i "/conf_name/c\conf_name                    node8.local " /opt/gridengine/default/common/local_conf/node8.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-9.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node8.local
	sed -i "/hostname/c\hostname                      node8.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node8.local

	#rocks set host name   compute-0-0       node6
	mv /opt/gridengine/default/common/local_conf/compute-0-0.local  /opt/gridengine/default/common/local_conf/node6.local
	sed -i "/conf_name/c\conf_name                    node6.local " /opt/gridengine/default/common/local_conf/node6.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-0.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node6.local
	sed -i "/hostname/c\hostname                      node6.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node6.local

	#rocks set host name   compute-0-10      node5
	mv /opt/gridengine/default/common/local_conf/compute-0-10.local /opt/gridengine/default/common/local_conf/node5.local
	sed -i "/conf_name/c\conf_name                    node5.local " /opt/gridengine/default/common/local_conf/node5.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-10.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node5.local
	sed -i "/hostname/c\hostname                      node5.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node5.local


	#rocks set host name   compute-0-7       node4
	mv /opt/gridengine/default/common/local_conf/compute-0-7.local  /opt/gridengine/default/common/local_conf/node4.local
	sed -i "/conf_name/c\conf_name                    node4.local " /opt/gridengine/default/common/local_conf/node4.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-7.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node4.local
	sed -i "/hostname/c\hostname                  node4.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node4.local


	#rocks set host name   compute-0-11      node3
	mv /opt/gridengine/default/common/local_conf/compute-0-11.local  /opt/gridengine/default/common/local_conf/node3.local
	sed -i "/conf_name/c\conf_name                    node3.local " /opt/gridengine/default/common/local_conf/node3.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-11.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node3.local
	sed -i "/hostname/c\hostname                      node3.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node3.local


	#rocks set host name   compute-0-8       node7
	mv /opt/gridengine/default/common/local_conf/compute-0-8.local  /opt/gridengine/default/common/local_conf/node7.local
	sed -i "/conf_name/c\conf_name                    node7.local " /opt/gridengine/default/common/local_conf/node7.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-8.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node7.local
	sed -i "/hostname/c\hostname                      node7.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node7.local

	#rocks set host name   compute-0-6       node1
	mv /opt/gridengine/default/common/local_conf/compute-0-6.local  /opt/gridengine/default/common/local_conf/node1.local
	sed -i "/conf_name/c\conf_name                    node1.local " /opt/gridengine/default/common/local_conf/node1.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-6.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node1.local
	sed -i "/hostname/c\hostname                      node1.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node1.local

	#rocks set host name   compute-0-14      node0
	mv /opt/gridengine/default/common/local_conf/compute-0-14.local  /opt/gridengine/default/common/local_conf/node0.local
	sed -i "/conf_name/c\conf_name                    node0.local " /opt/gridengine/default/common/local_conf/node0.local
	mv /opt/gridengine/default/spool/qmaster/exec_hosts/compute-0-14.local   /opt/gridengine/default/spool/qmaster/exec_hosts/node0.local
	sed -i "/hostname/c\hostname                      node0.local " /opt/gridengine/default/spool/qmaster/exec_hosts/node0.local

	```

4. Restart the daemons
Then restart the sge_qmaster daemon on the head node and sge_execd on all compute nodes. Script `4change.sh`:

	```
	#!/bin/bash

	restartSge_execd()
	{
		/etc/init.d/sgemaster.sandbox stop
		/etc/init.d/sgemaster.sandbox start
		for i in {3..13}
		do
		    ssh node$i "/etc/init.d/sgeexecd.sandbox stop"
		    ssh node$i "/etc/init.d/sgeexecd.sandbox start"
		done
		ssh node1 "/etc/init.d/sgeexecd.sandbox stop"
		ssh node1 "/etc/init.d/sgeexecd.sandbox start"
		ssh node0 "/etc/init.d/sgeexecd.sandbox stop"
		ssh node0 "/etc/init.d/sgeexecd.sandbox start"
	}

	restartSge_execd
	```

5. Check the job system and the rocks tools
Run `qhost` to see the result

6. Run rocks commands such as `rocks sync config`, or the same command on all compute nodes: `rocks run host ls`. Normal output means the rocks tools work too.





