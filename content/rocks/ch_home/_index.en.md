---
title: Changing home directories
weight: 5
pre: "<b></b>"
---

#### How it works
The home directory in `/etc/passwd` is never changed: it stays `/home/zhangsan`.
In `rocks`, `/export` points to a disk (e.g. `/state/partition1`) that holds `home`. `autofs` automounts the home directory to `/home/zhangsan`.
#### Steps

1. Set the `/home` mount point in `/etc/auto.master`.
    On the head node, `vi /etc/auto.master`
    ```
    /home  /etc/auto.home  --timeout=1200
    ```

2. In `/etc/auto.home`, set `/state/sdb1_8T/home/zhangsan` on the head node `sandbox.local` as the home directory of `zhangsan`.
    On the head node, `vi /etc/auto.home`
    ```
    # mount name             head node directory (shared by head and compute nodes)
    #zhangsan   -nfsvers=3      sandbox.local:/export/home/zhangsan       # before
    zhangsan    -nfsvers=3      sandbox.local:/state/sdb1_8T/home/zhangsan # after
    ```

3. Sync the configuration to the compute nodes

    ```bash
    rocks sync users  # sync accounts; a new user only works after syncing. If it fails, reboot and retry
    rocks sync config # sync cluster configuration; required after every configuration change
    rocks run host command="shutdown -h now" # reboot
    ```
