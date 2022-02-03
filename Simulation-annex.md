# SXS Simulation annex

Low-level access to the SXS catalog (e.g. for adding new simulations) is done through the SimAnnex and CCEAnnex git-annex repositories.
If you need permission to SimAnnex, contact any of the gitolite-admins (Mark, Larry, Harald, etc.).

## git-annex

SimAnnex and CCEAnnex use [git-annex](http://git-annex.branchable.com), which allows you to deal with large files in git without having to keep full copies of the large files in every clone of the repo and in every branch.  In git-annex, small files are treated as in plain git, as is metadata for large files.  Special 'git annex' commands are used to retrieve, modify, and push large files.

#### Warning! Do not use git-annex version 7 if it is less than 7.20191024 !
Version 7.x of git-annex broke our workflow (it changed the behavior of `git add`). `git add` was later reverted to its original behavior in git-annex 7.20191024.  So please type `git annex version` and if the version is 7.x and younger than 7.20191024, do not use it; instead upgrade to at least 7.20191024 or downgrade to version 6.x or 5.x

To install git-annex, usually `apt`, `yum`, or the equivalent will work (but **check the version**).
You can get an up-to-date version on linux machines using
```
wget https://downloads.kitenet.net/git-annex/linux/current/git-annex-standalone-amd64.tar.gz
tar xf git-annex-standalone-amd64.tar.gz
```

## Setting up SimAnnex

```
git clone git@sxs-archive.tapir.caltech.edu:SimAnnex
cd SimAnnex/
make init     # Does `git annex init` and all other initialization things.
```

To easily access data by SXSId do: 
```
make links
```

This will create two directories, PrivateLinks and PublicLinks, with symbolic links to different SXSIds.

## Setting up CCEAnnex

The procedure is identical to that of setting up SimAnnex except replace `SimAnnex` with `CCEAnnex` everywhere