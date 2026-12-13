---
title: boost
weight: 5
pre: "<b></b>"
---

Li Changsheng's notes on learning boost.

## [boost's link and runtime-link, combined with shared and static](https://blog.csdn.net/zhuhongshu/article/details/41412151)

Source: http://blog.csdn.net/yasi_xi/article/details/8660549

link: build a shared or static library. Use `shared` to build a shared (dynamic) library and `static` to build a static library.

runtime-link: link the C/C++ runtime library dynamically or statically. It also takes `shared` or `static`, so runtime-link and link together give 4 combinations. Although it is not directly related to link, by convention a project either links everything dynamically or everything statically, so in practice only 2 combinations need to be built: link=shared runtime-link=shared and link=static runtime-link=static.

Someone summarized the naming of boost libraries on Windows:

link=static runtime-link=static gives libboostxxxxx.lib
link=shared runtime-link=shared gives boostxxxx.lib and boostxxxx.dll
From this we can conclude:
1. Names starting with "lib" are "link-static" builds; names starting directly with "boost" are "link-shared" builds.
2. A "d" means debug; without it, release.
3. An "s" means "runtime-link-static"; without it, "runtime-link-shared".
4. "mt" means "threading-multi"; without it, "threading-single".

A former Microsoft compiler developer explained it like this:

Suppose library A depends on library B, and our program client depends on A:

1363048971_5435
Then link refers to client -> A, and runtime-link refers to A -> B.

Configuration                    |  Linking                                        |  Files needed at run time
---------------------------------|----------------------------------------------------------------------------|---------
link=static  runtime-link=static |  client statically includes A via A.a (A.lib); A statically includes B via B.a (B.lib); no .so/.dll involved | client
link=static  runtime-link=shared |  client statically includes A via A.a (A.lib); at run time, client dynamically calls B.so (B.dll)      | client B.so (B.dll)
link=shared  runtime-link=shared |  client includes A.a (A.lib) and A includes B.a (B.lib), but both only hold stubs of the real implementation; at run time the stubs load the implementations from A.so (A.dll) and B.so (B.dll) |  client A.so (A.dll) B.so (B.dll)
link=shared  runtime-link=static |  client includes A.a (A.lib), which only holds stubs; A statically includes B via B.a (B.lib); at run time, client dynamically calls A.so (A.dll) |   client A.so (A.dll)
