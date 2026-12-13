---
title: Formatting an 8 TB disk
weight: 15
pre: "<b></b>"
---

### Use parted for disks larger than 2 TB

```bash
parted /dev/sdd
p # print disk info
mklabel gpt # create a GPT label
mkpart # create a partition
sdd1 # partition name
ext4 # file system type
0 # start
-1 # end
p # print disk info
quit
```
```bash
mkfs.ext4 /dev/sdd1
mount /dev/sdc1  sdc1_data_backup/
```
