This page reports progress on the migration of the ORR code from google to github.

Good reference: https://www.atlassian.com/git/tutorials/migrating-overview

Note: The idea per project is to do a complete migration, that is, to then continue working on the new git repository exclusively once the migration is complete. 

# Preliminaries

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

# `org.mmisw.ont` migration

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
$ ls -lrt
total 328
drwxr-xr-x  20 carueda  staff   680B Dec  6 11:28 .
drwxr-xr-x   4 carueda  staff   136B Dec  6 11:24 ..
-rw-r--r--   1 carueda  staff   3.2K Dec  6 11:28 .classpath
drwxr-xr-x  12 carueda  staff   408B Dec  6 11:41 .git
-rw-r--r--   1 carueda  staff   372B Dec  6 11:28 .project
drwxr-xr-x   3 carueda  staff   102B Dec  6 11:28 .settings
-rw-r--r--   1 carueda  staff    69K Dec  6 11:28 ChangeLog.txt
-rw-r--r--   1 carueda  staff   3.3K Dec  6 11:28 ReadMe-BioPortal.txt
-rw-r--r--   1 carueda  staff   3.9K Dec  6 11:28 ReadMe.txt
drwxr-xr-x   8 carueda  staff   272B Dec  6 11:28 WebContent
drwxr-xr-x   2 carueda  staff    68B Dec  6 11:28 bin
drwxr-xr-x   2 carueda  staff    68B Dec  6 11:28 build
-rw-r--r--   1 carueda  staff   8.1K Dec  6 11:28 build.xml
-rw-r--r--   1 carueda  staff   1.0K Dec  6 11:28 javadoc.xml
drwxr-xr-x  10 carueda  staff   340B Dec  6 11:28 onts
-rw-r--r--   1 carueda  staff    47K Dec  6 11:28 org.mmisw.ont.client.jar
drwxr-xr-x   3 carueda  staff   102B Dec  6 11:28 resource
-rw-r--r--   1 carueda  staff   4.3K Dec  6 11:28 sample.build.properties
drwxr-xr-x   3 carueda  staff   102B Dec  6 11:28 src
-rw-r--r--   1 carueda  staff   275B Dec  6 11:28 version.properties

$ git status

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

# Github repo

Created repository https://github.com/mmisw/ont and then pushed the local repo to it:
```
$ git remote add origin https://github.com/mmisw/ont.git
$ git push -u origin --all
```
