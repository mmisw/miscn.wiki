## Basic installations

Basically following https://www.digitalocean.com/community/articles/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-6 except for httpd, which was already installed.

```shell
$ sudo yum install mysql-server
$ sudo service mysqld start
$ sudo /usr/bin/mysql_secure_installation
$ sudo yum install php php-mysql
$ sudo vim /var/www/html/info.php
$ sudo service httpd restart
$ w3m http://localhost/info.php
```
NOTE: seems like port 80 is not open to the world yet.

```shell
$ sudo yum install mailman   # --> 2.1.12-18.el6
```

## Start-up programs

```shell
$ /sbin/chkconfig --list httpd
httpd          	0:off	1:off	2:off	3:off	4:off	5:off	6:off
sudo chkconfig --level 235 httpd on
$ /sbin/chkconfig --list httpd
httpd          	0:off	1:off	2:on	3:on	4:off	5:on	6:off

$ /sbin/chkconfig --list mysqld
mysqld         	0:off	1:off	2:off	3:off	4:off	5:off	6:off
$ sudo chkconfig --level 235 mysqld on
$ /sbin/chkconfig --list mysqld
mysqld         	0:off	1:off	2:on	3:on	4:off	5:on	6:off

```


## Base location

```
/var/lib/marinemetadata/
```

## Drupal contents

On previous host:
```
$ cd /var/lib/marinemetadata/
$ du -sh *
33G	from_mbari
3.6G	mmi
4.3G	svnrepos

$ mkdir to_tamucc
$ cd to_tamucc
$ tar zcf mmi-drupal-site-2013-09-30.tgz mmi

$ sftp crueda@poseidon.tamucc.edu
sftp> put mmi-drupal-site-2013-09-30.tgz
sftp> ls -l
-rw-r--r--    1 1053     1018     3442997329 Oct  1 03:23 mmi-drupal-site-2013-09-30.tgz
```

On new host:
```
$ cd /var/lib/marinemetadata/
$ mkdir from_ucsd
$ cd from_ucsd && sftp crueda@poseidon.tamucc.edu
sftp> get mmi-drupal-site-2013-09-30.tgz
$ tar zxf from_ucsd/mmi-drupal-site-2013-09-30.tgz
$ du -sh *
3.6G	from_ucsd
3.6G	mmi

$ df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/vg_internal-lv_root
                      142G  9.5G  125G   8% /
tmpfs                 2.9G     0  2.9G   0% /dev/shm
/dev/sda1             485M   63M  397M  14% /boot
```

Fix file ownership/permissions:

The following according to http://drupal.org/node/244924, except that we are not allowing file uploads through the site:
```
$ cd /var/lib/marinemetadata/mmi/
$ sudo chgrp -R apache .
$ sudo find . -type d -exec chmod u=rwx,g=rx,o= {} \;
$ sudo find . -type f -exec chmod u=rw,g=r,o= {} \;
```

Adjust settings
```
$ vi sites/default/settings.php   # to adjust $db_url = 'mysql://uuuu:pppp@localhost/drupal_mmi';
```

## Database

on previous host:
```
$ mysqldump -u root -p drupal_mmi > drupal_mmi.dump-2013-09-30.sql
Enter password:
mysqldump: Got error: 1449: The user specified as a definer ('drupal_mmi'@'localhost') does not exist when using LOCK TABLES
-bash-3.2$ mysql -u root -p
Enter password:
Server version: 5.5.17 MySQL Community Server (GPL)
mysql> create user 'drupal_mmi'@'localhost' identified by 'xxxxxx';
Query OK, 0 rows affected (0.04 sec)
mysql> GRANT ALL PRIVILEGES ON *.* TO 'drupal_mmi'@'localhost';
Query OK, 0 rows affected (0.01 sec)

$ mysqldump -u root -p drupal_mmi > drupal_mmi.dump-2013-09-30.sql
# this took a lot of time and the dump seems to have gotten much bigger than before(?)
$ l -h drupal_mmi.dump-2013-09-30.sql
-rw-r--r-- 1 carueda 1068 24G Sep 30 20:03 drupal_mmi.dump-2013-09-30.sql
$ gzip drupal_mmi.dump-2013-09-30.sql
$ sftp crueda@poseidon.tamucc.edu
sftp> put drupal_mmi.dump-2013-09-30.sql.gz
sftp> ls -l
-rw-r--r--    1 1053     1018     415893754 Oct  1 03:25 drupal_mmi.dump-2013-09-30.sql.gz
-rw-r--r--    1 1053     1018     3442997329 Oct  1 03:23 mmi-drupal-site-2013-09-30.tgz
```

On new host:
```
$ cd /var/lib/marinemetadata/from_ucsd/
$ sftp crueda@poseidon.tamucc.edu
sftp> get drupal_mmi.dump-2013-09-30.sql.gz
sftp> ls -l
-rw-r--r--    1 crueda   MMI-sftp-users 415893754 Oct  1 03:25 drupal_mmi.dump-2013-09-30.sql.gz
-rw-r--r--    1 crueda   MMI-sftp-users 3442997329 Oct  1 03:23 mmi-drupal-site-2013-09-30.tgz
$ gunzip drupal_mmi.dump-2013-09-30.sql.gz

$ mysqlshow -u root -p
+--------------------+
|     Databases      |
+--------------------+
| information_schema |
| mysql              |
+--------------------+
$ mysql -u root -p
mysql> create database drupal_mmi;
Query OK, 1 row affected (0.01 sec)

$ mysql -u root -p drupal_mmi < drupal_mmi.dump-2013-09-30.sql
# took 2-3hrs

mysql> SELECT table_schema "DB Name",
    -> Round(Sum(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB"
    -> FROM   information_schema.tables
    -> GROUP  BY table_schema;
+--------------------+---------------+
| DB Name            | DB Size in MB |
+--------------------+---------------+
| drupal_mmi         |       22016.8 |
| information_schema |           0.0 |
| mysql              |           0.6 |
+--------------------+---------------+
3 rows in set, 1 warning (0.51 sec)
```

## `httpd.conf`

Set httpd configuration to dispatch the drupal site at `/var/lib/marinemetadata/mmi`
(see `httpd.conf` there for details.)

## Initial tests

Using `links` while ports are open to the world.

```
$ links http://localhost
```

Getting errors:

```
$ tail -f /var/log/httpd/marinemeatadata_error_log.1380758400
...
PHP Notice:  Undefined offset: 8192 in /var/lib/marinemetadata/mmi/includes/common.inc on line 601
...
```

Since the images are identical, perhaps the PHP v 5.3.3 on new host is more strict than v.5.1.6 (on old host)?


**TODO** Test the site once ports 80/443 are open to the world.

**TODO** Set cronjob to run drupal's cron.php once the final site/db transfer is complete:
```
10,25,40,55 * * * * curl -kO https://marinemetadata.org/cron.php >/dev/null 2>/dev/null
```

# Log

2013-10-02
- import drupal site and db
- php errors

2013-09-30
- drupal site tarball created and transferred to tamucc's ftp server ("sftp tamucc" connection was failing initially)
- mysql db (``drupal_mmi``) dump created and transferred to tamucc's ftp server.

2013-09-22
- reviewed server status at new hosting and did basic installations
