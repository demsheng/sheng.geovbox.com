---
title: Logging in with bash
weight: 13
pre: "<b></b>"
---

- Problem: the user's home directory disappears and login lands in a bare `bash`.
- Cause: `/var` is full, so `autofs` cannot run and `/share` and `/home` are not automounted.
- Fix: `mv /var/log/messages-20190825 /mnt/sdc1_data_backup/var_log`
