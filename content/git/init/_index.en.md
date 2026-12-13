---
date: 2019-02-12
title: Setting up a Git server
weight: 1
---

1. On the server

    ```
       git init --bare ~/git/sample.git
    ```

2. Clone the repository locally

    ```
        git clone zhangsan@ip:~/git/sample.git
    ```
