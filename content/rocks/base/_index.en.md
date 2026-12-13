---
title: Basics
weight: 1
pre: "<b></b>"
---

- `df -hl` show free disk space
- `chown  user file-or-dir` change the owner of a file
- `chgrp  group file-or-dir` change the group of a file
- `df -h` show the size of each mounted partition
- `du -sh [dir]` size of a directory
- `du -sm [dir]` total size of a directory in MB
- `du -h [dir]` size of all files under a directory (including subdirectories)
- `gedit ~/.config/user-dirs.dirs` change the desktop folder paths in Ubuntu
- Force-change a password
	1. Become root: su
	2. Change the password without checks: echo '<new password>' | passwd --stdin <user>, e.g.
		```
			echo 123456 | passwd --stdin zhangsan
		```

- Add a user
```bash
adduser -g vbox zhangsan # add a user
passwd zhangsan  # set the password
rocks sync users # sync accounts; a new user only works after syncing. If it fails, reboot and retry
```

- Delete a user
```
userdel -r zhangsan # delete the user, including the home directory
rocks sync users
```
- Rename a user
```
usermod  -l  new_name  -d  /home/new_name  -m  old_name
rocks sync users
```

- Permissions
`ll` shows:
```
-rwxrw-r--1 root root 1213 Feb 2 09:39 abc
```

	`chmod` changes the permissions of a file or directory
	- `chmod 755 abc` gives abc the permissions rwxr-xr-x
	- `chmod u=rwx,g=rx,o=rx abc` same as above. **u = user, g = group, o = others**
	- `chmod u-x,g+w abc` remove execute for the user and add write for the group
	- `chmod a+r abc` add read for everyone

	- The 10 characters define what each kind of user can do
		- The first character: file (-), directory (d), link (l)
		- The rest are 3 groups of rwx: read (r), write (w), execute (x)
		- First group rwx: the owner can read, write and execute
		- Second group rw-: users in the owner's group can read and write but not execute
		- Third group r--: other users can only read
	- In numbers: r=4, w=2, x=1, so rwx=4+2+1=7
		- 1 is the number of links
		- root is the owner
		- root is the owner's group
		- 1213 is the file size (bytes)
		- Feb 2 09:39 is the last modification time
		- abc is the file name
