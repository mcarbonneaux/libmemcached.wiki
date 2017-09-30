# clone of bzr libmemcached

they used the git remote bzr driver: https://github.com/felipec/git-remote-bzr.

on ubuntu this tool is integrated:
```
# apt install git-bzr
```

to import libmemcached
```
# mkdir libmemcached.git
# cd  libmemcached.git
# git init
# git remote add origin bzr::lp:libmemcached
# git config remote-bzr.branches '1.0, 1.2'
# git fetch
You have not informed bzr of your Launchpad ID, and you must do this to
write to Launchpad or access private data.  See "bzr help launchpad-login".
You have not informed bzr of your Launchpad ID, and you must do this to
write to Launchpad or access private data.  See "bzr help launchpad-login".
You have not informed bzr of your Launchpad ID, and you must do this to
write to Launchpad or access private data.  See "bzr help launchpad-login".
progress revision 100 '1.0' (100/1194)
progress revision 200 '1.0' (200/1194)
progress revision 300 '1.0' (300/1194)
progress revision 400 '1.0' (400/1194)
progress revision 500 '1.0' (500/1194)
progress revision 600 '1.0' (600/1194)
progress revision 700 '1.0' (700/1194)
progress revision 800 '1.0' (800/1194)
progress revision 900 '1.0' (900/1194)
progress revision 1000 '1.0' (1000/1194)
progress revision 1100 '1.0' (1100/1194)
You have not informed bzr of your Launchpad ID, and you must do this to
write to Launchpad or access private data.  See "bzr help launchpad-login".
progress revision 1100 '1.2' (1100/1113)
From bzr::lp:libmemcached
 * [new branch]      1.0        -> origin/1.0
 * [new branch]      1.2        -> origin/1.2
 * [new tag]         0.10       -> 0.10
 * [new tag]         0.13       -> 0.13
 * [new tag]         0.14       -> 0.14
 * [new tag]         0.15       -> 0.15
 * [new tag]         0.2        -> 0.2
 * [new tag]         0.21       -> 0.21
 * [new tag]         0.22       -> 0.22
 * [new tag]         0.25       -> 0.25
 * [new tag]         0.26       -> 0.26
 * [new tag]         0.27       -> 0.27
 * [new tag]         0.28       -> 0.28
 * [new tag]         0.29       -> 0.29
 * [new tag]         0.29-2     -> 0.29-2
 * [new tag]         0.3        -> 0.3
 * [new tag]         0.30       -> 0.30
 * [new tag]         0.31       -> 0.31
 * [new tag]         0.32       -> 0.32
 * [new tag]         0.34       -> 0.34
 * [new tag]         0.35       -> 0.35
 * [new tag]         0.37       -> 0.37
 * [new tag]         0.4        -> 0.4
 * [new tag]         0.40       -> 0.40
 * [new tag]         0.41       -> 0.41
 * [new tag]         0.44       -> 0.44
 * [new tag]         0.5        -> 0.5
 * [new tag]         0.51       -> 0.51
 * [new tag]         0.52       -> 0.52
 * [new tag]         0.53       -> 0.53
 * [new tag]         0.8        -> 0.8
 * [new tag]         0_7        -> 0_7
 * [new tag]         1.0.11     -> 1.0.11
 * [new tag]         1.0.12     -> 1.0.12
 * [new tag]         1.0.15     -> 1.0.15
 * [new tag]         1.0.16     -> 1.0.16
 * [new tag]         1.0.18     -> 1.0.18
 * [new tag]         1.0.2      -> 1.0.2
 * [new tag]         _11        -> _11
 * [new tag]         _20        -> _20
 * [new tag]         _23        -> _23
# git branch -a
  remotes/origin/1.0
  remotes/origin/1.2
```
at this  point you have git bar repository with the two branch 1.0 and 1.2 of libmemcached.

to rename 1.2 branch master branch:
```
# git checkout 1.2
# git branch -m master 
# git branch -a
* master
  remotes/origin/1.0
  remotes/origin/1.2
```

to get 1.0 branch:
```
# git checkout 1.0
# git branch -a
* 1.0
  master
  remotes/origin/1.0
  remotes/origin/1.2
```

to push the two branch to github:
```
# git remote add github https://github.com/mcarbonneaux/libmemcached.git
# git push -u github 1.0 master
# git branch -a
  1.0
* master
  remotes/github/1.0
  remotes/github/master
  remotes/origin/1.0
  remotes/origin/1.2
```

et voily !