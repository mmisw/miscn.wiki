This page reports progress on the migration of the ORR code from google to github.

Good reference: https://www.atlassian.com/git/tutorials/migrating-overview

Note: The idea per project is to do a complete migration, that is, to then continue working on the new git repository exclusively once the migration is complete. 

# Status

| google project | github repo  |  migrated |  build |
| ---------------| -------------| ----------| -------|
| [org.mmisw.ont](https://code.google.com/p/mmisw/source/browse/#svn%2Ftrunk%2Forg.mmisw.ont) | https://github.com/mmisw/ont | √  | | 
| [org.mmisw.orrclient](https://code.google.com/p/mmisw/source/browse/#svn%2Ftrunk%2Forg.mmisw.orrclient) | https://github.com/mmisw/orrclient | √  | | 
| [org.mmisw.orrportal](https://code.google.com/p/mmisw/source/browse/#svn%2Ftrunk%2Forg.mmisw.orrportal) | https://github.com/mmisw/orrportal | √  | | 
| [org.mmisw.ont2dot](https://code.google.com/p/mmisw/source/browse/#svn%2Ftrunk%2Forg.mmisw.ont2dot) | https://github.com/mmisw/ont2dot | √  | | 
| [org.mmisw.watchdog](https://code.google.com/p/mmisw/source/browse/#svn%2Ftrunk%2Forg.mmisw.watchdog) |  | No\* |  | | 
| [misc](https://code.google.com/p/mmisw/source/browse/#svn%2Ftrunk%2Fmisc) |  | No\*\*   | | 

(\*) New code already at github, including [cf2rdf](https://github.com/mmisw/cf2rdf), [udunits2rdf](https://github.com/mmisw/udunits2rdf).

(\*\*) Unused.


# Code migration

Process described below with the `org.mmisw.ont` project, but similar for the others.

## Preliminaries

Created an `authors.txt` file from the SVN log report and then added the name and email of each author as appropriate for git. 

On my local machine, under any of the SVN projects, for example under `org.mmisw.ont`, I can get the list of committing SVN authors as follows:
```
$ svn log --quiet | awk '/^r/ {print $3}' | sort -u
carueda
```
Then the `authors.txt` simply looks like:
```
carueda = Carlos Rueda <**@***>
```

## git svn clone

```
$ mkdir GitSpace
$ cd GitSpace
$ git svn clone https://mmisw.googlecode.com/svn/trunk/org.mmisw.ont --authors-file=authors.txt --no-metadata
Initialized empty Git repository in /Users/carueda/mmiworkspace/GitSpace/org.mmisw.ont/.git/
	A	.classpath
	A	.project
	A	ChangeLog.txt
...
r1461 = d532bff16b46609d37a87ae4cd337ff0d0346723 (refs/remotes/git-svn)
Checked out HEAD:
  https://mmisw.googlecode.com/svn/trunk/org.mmisw.ont r1461
creating empty directory: bin
creating empty directory: build

$ cd org.mmisw.ont
$ git log -3
commit d532bff16b46609d37a87ae4cd337ff0d0346723
Author: Carlos Rueda <carueda@gmail.com>
Date:   Thu Nov 27 19:36:56 2014 +0000

    2.1.3: fix #333 "URL for simple list by authority doesn't work for CUAHSI"

commit 43392f859fad6e37a27e7d8c78d0d39cc8aec1f0
Author: Carlos Rueda <carueda@gmail.com>
Date:   Thu Nov 27 19:22:42 2014 +0000

    fix #333 "URL for simple list by authority doesn't work for CUAHSI"

commit 61600b9c9e7ec763f33edf72c54c9d4036290a1b
Author: Carlos Rueda <carueda@gmail.com>
Date:   Fri Nov 7 19:03:42 2014 +0000

    minor update to ChangeLog
```

## Github repo

Logged in as user `mmisw`, created repository https://github.com/mmisw/ont and then pushed the local repo to it:
```
$ git remote add origin https://github.com/mmisw/ont.git
$ git push -u origin --all
```