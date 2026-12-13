---
title: Sharing the head node's disk
weight: 6
pre: "<b></b>"
---

1. On the head node, automount the disk `/dev/sdb1`
Edit `/etc/fstab` on the head node
```bash
#2017/11/28 lichangsheng add sdb1 and sdc1
# home
/dev/sdb1 /state/sdb1_8T ext3 defaults 0 0
```

2. On the head node, export `/state/sdb1_8T` to the compute nodes over NFS
Edit `/etc/exports` on the head node
```bash
# all nodes share home
/state/sdb1_8T 10.10.1.1(rw,async,no_root_squash) 10.10.1.0/255.255.255.0(rw,async)
```

3. On the head node, change the home mount point
`vi /etc/passwd` # the home directory here is never changed: `/home/zhangsan`
`vi /etc/auto.home` # change the home mount point here
```
#zhangsan   -nfsvers=3      sandbox.local:/export/home/zhangsan       # before
zhangsan    -nfsvers=3      sandbox.local:/state/sdb1_8T/home/zhangsan # after
```

4. Sync the cluster configuration and reboot
```bash
rocks sync users  # sync accounts; a new user only works after syncing. If it fails, reboot and retry
rocks sync config # sync cluster configuration; required after every configuration change
rocks run host command="shutdown -h now" # reboot
```
