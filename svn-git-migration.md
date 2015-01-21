Migration of the MMI ORR code from Google Code to Github.

Good reference: https://www.atlassian.com/git/tutorials/migrating-overview

## authors

From a previous migration exercise (with a particular subproject, org.mmisw.ont) and with some attempt to use Github's importer (whose author mapping didn't seem to work well), I manually created an `authors.txt` file with the authors (or lack thereof) associated with the commits under https://mmisw.googlecode.com/svn/trunk:

```
carueda = Carlos Rueda <**@***>
carueda@gmail.com = Carlos Rueda <**@***>
(no author) = no_author <no_author@no_author>
```

## git svn clone

```
$ mkdir GitSpace
$ cd GitSpace
$ git svn clone https://mmisw.googlecode.com/svn/trunk --authors-file=authors.txt --no-metadata
Initialized empty Git repository in /home/cruedavelasquez/GitSpace/trunk/.git/
r1 = a47815f1655863bf56826c71866548796acd9807 (refs/remotes/git-svn)
	A	ont/ChangeLog.txt
...
r1461 = 37277fc04c32eb3a3d1562fc1ad5ba3224fab16d (refs/remotes/git-svn)
Checked out HEAD:
  https://mmisw.googlecode.com/svn/trunk r1461
creating empty directory: org.mmisw.ont/bin
creating empty directory: org.mmisw.ont/build
creating empty directory: org.mmisw.orrclient/bin

$ mv trunk mmiorr
$ cd mmiorr/
```

## Github repo

Logged in as user `mmisw`, created repository https://github.com/mmisw/mmiorr and then pushed the local repo to it:
```
$ git remote add origin https://github.com/mmisw/mmiorr.git
$ git push -u origin --all
```

Voila: https://github.com/mmisw/mmiorr



