---
date: 2019-02-12
title: Logging in and switching between multiple git accounts
weight: 2
---

Ref [https://blog.csdn.net/qq_36602939/article/details/79794686](https://blog.csdn.net/qq_36602939/article/details/79794686)

1. Create an SSH key for user1

    Generate the key

    ```
    ssh-keygen -t rsa -C "geovbox@163.com"
    ```

    Two files are created: `id_rsa` and `id_rsa.pub`.
    Copy `id_rsa.pub` to the git account.

2. Create an SSH key for user2

    ```
    # create an SSH key:
    $ cd ~/.ssh
    ssh-keygen -t rsa -C "sheng0619@163.com"  # new SSH key for work
    # name it id_rsa_demsheng
    Enter file in which to save the key (~/.ssh/id_rsa): id_rsa_demsheng
    ```

    Add the new key to the SSH agent.
    Only id_rsa is read by default, so add the new private key to the SSH agent:
    ```
    ssh-add ~/.ssh/id_rsa_demsheng
    ```

    If you get "Could not open a connection to your authentication agent", try:

    ```
    ssh-agent bash
    ssh-add ~/.ssh/id_rsa_work
    ```

3. Edit the config file

    Find the config file in ~/.ssh, or create it:

    ```
    touch config        # create config
    ```
    My config:
    ```
    # maps private keys to servers
    # Default github user(first@mail.com)
    Host github.com
    HostName github.com
    User git
    IdentityFile /home/lichangsheng/.ssh/id_rsa

    # second user(second@mail.com)
    # a github alias; the new account clones and pulls through this alias
    Host demsheng.github.com
    HostName github.com
    User git
    IdentityFile /home/lichangsheng/.ssh/id_rsa_demsheng
    ```

    The config is read top to bottom, and the private key is looked up under each Host. Replace git@github.com in the GitHub SSH URL with the new Host alias, e.g. demsheng.github.com: the original URL git@github.com:demsheng/sheng.git becomes demsheng.github.com:demsheng/sheng.git.

4. Open the new ~/.ssh/id_rsa_demsheng.pub and add its content to GitHub.

5. Check the current user: `ssh -T git@github.com` `ssh -T git@demsheng.github.com`

6. List the loaded keys: `ssh-add -l`
