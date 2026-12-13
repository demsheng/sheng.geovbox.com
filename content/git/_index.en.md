---
title: git
weight: 4
pre: "<b></b>"
---

Li Changsheng's notes on learning Git.

* [Setting up a Git server]({{%relref "init/_index.en.md" %}})
* [Logging in and switching between multiple git accounts]({{%relref "multuser/_index.en.md" %}})
* [Updating a fork from the upstream main branch]({{%relref "fork/_index.en.md" %}})
* [Changing the default port]({{%relref "port/_index.en.md" %}})
* [Removing a file completely]({{%relref "rm/_index.en.md" %}})
* [Tagging]({{%relref "tags/_index.en.md" %}})
* Set the user
	```
	git config --global user.name "geovbox"
	git config --global user.email "geovbox@163.com"
	```
* Rename a folder/file
	```
	git mv -f content/rocks/advance/ content/rocks/share`
	```
* Change the remote repository URL: `gedit .git/config`
	```
	[core]
			repositoryformatversion = 0
			filemode = true
			bare = false
			logallrefupdates = true
	[remote "origin"]
			fetch = +refs/heads/*:refs/remotes/origin/*
			# which remote to use
			url = ssh://li_changsheng@ip:1234/home/vpost.git
	#       url = https://github.com/demsheng/vpost.git
	[branch "master"]
			remote = origin
			merge = refs/heads/master
	```
* Discard local changes and overwrite with the remote
	```
	git fetch --all
	git reset --hard origin/master
	```
* Reset to a specific commit

	```
	git reset --hard 139dcfaa558e3276b30b6b2e5cbbb9c00bbdca96
	# the hash is a commit id; copy it from `git log`
	```
* Push to multiple remotes with a single `git push`
	A git remote can have several URLs, so the remote `origin` can point to more than one repository:
	- Suppose you want to add three remote URLs:
		```
		\<url1\> https://git.oschina.net/shede333/swioslibary.git
		\<url2\> https://git.oschina.net/shede333/swscrollbar.git
		\<url3\> https://github.com/shede333/CoreAnimationTestSW.git
		```
	- Add the first URL: git remote add origin <url1>
	- Add the second: git remote set-url --add origin <url2>
	- Add the third: git remote set-url --add origin <url3>
	- ...and so on
	- Now `git push origin master` (or just `git push`) pushes to all three repositories at once.
	- How it works

		`git remote set-url --add origin` adds a line to the project's config file:
		```
		[remote "origin"]
			url = https://git.nju.edu.cn/demsheng/QtVTKHelloWorld.git
			fetch = +refs/heads/*:refs/remotes/origin/*
			url = https://github.com/demsheng/QtVTKHelloWorld.git
		[branch "main"]
			remote = origin
			merge = refs/heads/main
		```
	- Note
	`git push origin master` pushes to every URL of origin, but `git pull` only pulls from one of them (the fetch URL, see above). The fetch URL defaults to the first URL added to origin; to change it, reorder the url lines in the config file: the first one is used for fetching.

	- https://www.cnblogs.com/hsd1727728211/p/5331651.html
