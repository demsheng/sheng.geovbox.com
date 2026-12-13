---
date: 2021-01-01
title: Tagging
weight: 7
---

- `git tag` list tags
- `git tag -a v1.4 -m "my version 1.4"` create a tag
- `git show v1.4` show the tag and its commit
- `git push origin v1.5` push a tag to the remote
- `git tag -d v1.5` delete a local tag
- `git push origin --delete v1.5` delete a remote tag

#### Listing tags

- Optionally with -l / --list

    ```
       $ git tag
       v1.0
       v2.0
    ```

- Only the 1.8.5 series
    ```
        $ git tag -l "v1.8.5*"
        v1.8.5
        v1.8.5-rc0
        v1.8.5-rc1
        v1.8.5.1
    ```

#### Creating tags

- Annotated tags

    ```
        $ git tag -a v1.4 -m "my version 1.4"
    ```
    `-m` gives the message stored in the tag. Without it, Git opens an editor for you to type one.

    `git show v1.4` shows the tagger, date and message, followed by the commit.

- Lightweight tags

    ```
        $ git tag v1.4-lw
    ```

    `git show` on a lightweight tag only shows the commit, without extra tag information.

#### Sharing tags

By default `git push` does not transfer tags to the remote. Push each tag explicitly, just like a branch: `git push origin <tagname>`.

```
$ git push origin v1.5
```

To push all tags that are not yet on the remote, use `--tags`:

```
$ git push origin --tags
```

Anyone who clones or pulls from the repository then gets your tags.

#### Deleting tags

Delete a local tag with `git tag -d <tagname>`:

```
$ git tag -d v1.4-lw
Deleted tag 'v1.4-lw' (was e7d5add)
```

This does not remove the tag from any remote. Either push an empty value to the remote tag name:

```
$ git push origin :refs/tags/v1.4-lw
```

or, more intuitively:

```
$ git push origin --delete <tagname>
```

Source: https://git-scm.com/book/en/v2/Git-Basics-Tagging
