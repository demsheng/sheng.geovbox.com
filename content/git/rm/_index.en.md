---
date: 2020-07-26
title: Removing a file completely
weight: 6
---

Reference: https://www.jianshu.com/p/51559937fe49

*Note: back up your code before doing this, in case something goes wrong.*

#### 1. Rewrite all commits with filter-branch to remove the file from Git history

1. Remove a file

    ```
    git filter-branch --index-filter 'git rm --cached --ignore-unmatch test/a.mp3'
    ```

2. Remove a directory

    ```
    git filter-branch --index-filter 'git rm -rf --cached --ignore-unmatch test/'
    ```

#### 2. Then run

```
rm -rf .git/refs/original/
git reflog expire --expire=now --all
git fsck --full --unreachable
git repack -A -d
git gc --aggressive --prune=now
git push --force
```
