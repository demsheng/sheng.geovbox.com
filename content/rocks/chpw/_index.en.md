---
title: Password expiry for users
weight: 11
pre: "<b></b>"
---

- `chage -l zhangsan`  show the user's password settings
- `chage -d 0 zhangsan`  force the user to change the password at next login
- `chage -M 90 zhangsan` password valid for 90 days
- `chage -E '2014-09-30' zhangsan`  # the account expires on 2014-09-30

#### Options
- `-m` minimum days between password changes. 0 means the password can be changed at any time.
- `-M` maximum days a password stays valid.
- `-W` days of warning before the password expires.
- `-E` date when the account expires. After this date the account cannot be used.
- `-d` date of the last password change.
- `-i` inactive days: if the password has been expired for this many days, the account is disabled.
- `-l` list the current settings; lets unprivileged users see when their password or account expires.
