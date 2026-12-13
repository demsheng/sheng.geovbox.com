---
title: ssh
weight: 8
pre: "<b></b>"
---

## Passwordless ssh login

1. Generate a key pair on machine A
```
ssh-keygen -t rsa
```
Press Enter three times.
This creates `.ssh` in `/home/lichangsheng` with `id_rsa` and `id_rsa.pub`.
2. Copy A's id_rsa.pub to machine B for `~/.ssh/authorized_keys`; I use scp. (If B has no .ssh folder or authorized_keys file, create them first.)
```
scp /home/lichangsheng/.ssh/id_rsa.pub  li_changsheng@ip:/home/li_changsheng/.ssh/id_rsa_g3.pub
```
3. On B, append the copied `id_rsa.pub` to `~/.ssh/authorized_keys`.
```
cat ~/.ssh/id_rsa_g3.pub >> ~/.ssh/authorized_keys
```

## Changing the ssh port

1. Edit the config file: `vim /etc/ssh/sshd_config`
2. Find `#Port 22` (the default port 22) and change it to:
```
Port 22
Port 50000
```
Save and exit.
3. Run `/etc/init.d/sshd restart`; SSH now listens on both 22 and 50000.

## Connecting through a proxy

From [ssh over proxies](https://www.52os.net/articles/ssh-over-proxies.html)

If the office network only reaches the internet through an HTTP proxy, use the following to reach outside hosts.

Edit the ssh client config `/etc/ssh/ssh_config` and add:
```
Host yinhw # alias, optional
Hostname 52os.net  # domain or IP, e.g. 114.*.*.*
User zhangsan
Port 8080
#IdentityFile path to key
#### proxy.beijing.net 8080 is the HTTP proxy
ProxyCommand corkscrew proxy.beijing.net 8080  %h %p
```
Then connect with:
```
ssh yinhw
```

## Reverse ssh tunnel

From https://blog.csdn.net/u011539200/article/details/88392446

1. Scenario

    Machine A is on the company intranet. Machine B is on the internet with a fixed public IP. Machine C is at home.
    Goal: from C at home, log in to B, then through a port on B reach A and work with the files on A.

2. Steps

    First create an account on B for the tunnel

    ```
    adduser userssh
    ```
    userssh is used only for the ssh tunnel.

    Edit `/etc/ssh/sshd_config` and enable GatewayPorts:
    ```
    GatewayPorts yes
    ```
    then
    ```
    service sshd restart
    ```

    to restart the service.

3. On A (intranet), run:
    ```
    ssh -o TCPKeepAlive=yes -o ServerAliveInterval=30 -Nf -R 6000:127.0.0.1:22 userssh@43.110.20.200
    ```
    This maps port 22 of A to port 6000 of B, where 43.110.20.200 is B's public IP.

4. On B (public), run
    ```
    ssh -p 6000 bri@localhost
    ```
    to log in to A.

5. From C, log in to B first, then from B to A.

6. Keeping the connection alive: there must be a reconnect mechanism that always works, at least after a power cut and reboot. For example, a service started at boot that every minute uses fabric to log in to the public host and from there to the intranet host. If that succeeds the tunnel works; if not, close the old tunnel and open a new one.

    http://www.cnblogs.com/shengulong/p/7553920.html

    https://blog.csdn.net/wangfei8348/article/details/60886006/

    SSH keep-alive (fixing "Broken pipe")
    If no command is typed for a long time, the server drops the SSH connection; this is especially annoying when SSH is used as a proxy.

    On the server side, the server can send "heartbeat" signals to keep the connection alive by editing the sshd config.

    Open `/etc/ssh/sshd_config` on the server and add at the end
    ```
        ClientAliveInterval 60
        ClientAliveCountMax 1
    ```
    The SSH server now sends a signal to the client every 60 seconds and waits for a reply (the server sends the heartbeat, not the client, unlike the KeepAlives of some FTP clients). Missing replies are counted, and the connection is dropped only after the count exceeds ClientAliveCountMax.

7. NIC power saving

    Caused by the network card going to sleep; disable it:

    edit `/etc/grub.conf` and append `pcie_aspm=off` to the kernel line.

8. Reconnect at boot

    Add it to a startup script.

9. Host sleep

10. Reconnect after network loss

## Tunnels in Xshell

A can reach B, and B can reach C.
For A to reach C, create a tunnel B -> C.

1. In Xshell on A, create a session to B (IP, port, a user on B).
    Tunnel settings:
    source host 127.0.0.3, listening port 12345
    destination host: C's IP, port 22
2. In Xshell on A, create a session to 127.0.0.3, port 12345, with a user on C.
    Logging in to 127.0.0.3 from A then goes through the tunnel to C automatically.
