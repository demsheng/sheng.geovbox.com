---
date: 2019-02-12
title: Updating a fork from the upstream main branch
weight: 3
---

Forking a project on GitHub creates an independent copy under your account. You can clone it, change it and push, and only your copy changes; the original project is unaffected. After some time the original code may have changed a lot, and to keep working on the latest code you need to merge the upstream changes into your fork.

1. Clone the project

    ```
       git clone https://github.com/demsheng/trunk
       cd trunk
    ```

2. Add the upstream project as a remote and fetch it

    ```
        git remote add yade https://github.com/yade/trunk
        git fetch yade
    ```

    `yade` is an alias.
    List the remotes: `git remote -v`

3. Merge

    ```
        git checkout master
        git merge yade/master
        # if there are conflicts, discard the local branch:
        git reset --hard yade/master
    ```

4. Your local project is now the same as upstream; push it to your GitHub repository

    ```
    git commit -am 'update to upstream master'
    git push origin
    git push -u origin master -f   # force push
    ```

5. Sync tags

    ```
    git push origin --tags
    ```

6. Change the remote URL

    ```
    git remote set-url origin git@demsheng.github.com:demsheng/trunk.git
    ```
