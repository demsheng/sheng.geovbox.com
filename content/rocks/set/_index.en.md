---
title: Syncing configuration
weight: 3
pre: "<b></b>"
---

Sync the cluster configuration
```bash
rocks sync users  # sync accounts; a new user only works after syncing. If it fails, reboot and retry
rocks sync config # sync cluster configuration; required after every configuration change on the head node
```
