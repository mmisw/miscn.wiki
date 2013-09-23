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


# Log

2013-09-22
- reviewed server status at new hosting and did basic installations
