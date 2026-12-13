---
date: 2019-08-26
title: Changing the default port
weight: 4
---

For security or other reasons the server's SSH port may be changed, and existing git projects then fail on pull or push. Suppose the remote is git@www.xxx.com:marks/web.git and the server's SSH port is changed to 1234. There are three fixes:

1. Change the URL to start with ssh://

    ```
       git remote set-url origin ssh://git@www.xxx.com:1234/marks/web.git
    ```

2. Edit the local SSH config

    ```
        # map an alias in ~/.ssh/config
        Host xxx
            HostName www.xxx.com
            Port 1234
    ```

3. Specify the port when cloning

    ```
        git clone ssh://git@www.xxx.com:1234/marks/web.git
    ```

Source: https://www.jianshu.com/p/b3dcd55ddc9d (by marksdev)
