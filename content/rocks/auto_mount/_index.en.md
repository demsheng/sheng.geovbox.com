---
title: Automount
weight: 2
pre: "<b></b>"
---

### Automount
Edit `/etc/fstab` on the head node
```bash
#2017/11/28 lichangsheng add sdb1 and sdc1
# home
/dev/sdb1 /state/sdb1_8T ext3 defaults 0 0
# backup dir
/dev/sdc1 /mnt/sdc1_data_backup ext3 defaults 0 0
```
