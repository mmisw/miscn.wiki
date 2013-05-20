## Base location

`/opt/MMI-ORR/`:

    $ sudo mkdir /opt/MMI-ORR
    $ sudo chown `whoami` /opt/MMI-ORR
    $ df -h
    Filesystem            Size  Used Avail Use% Mounted on
    /dev/mapper/vg_internal-lv_root
                          240G  2.3G  226G   1% /
    tmpfs                 2.9G     0  2.9G   0% /dev/shm
    /dev/sda1             485M   63M  397M  14% /boot

    $ mkdir /opt/MMI-ORR/code

## Software installed

### Required

* GCC

    $ sudo yum groupinstall 'Development Tools'
    $ gcc --version
    gcc (GCC) 4.4.7 20120313 (Red Hat 4.4.7-3)
    Copyright (C) 2010 Free Software Foundation, Inc.
    This is free software; see the source for copying conditions.  There is NO
    warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.


* Java ([installation on centos](http://www.if-not-true-then-false.com/2010/install-sun-oracle-java-jdk-jre-7-on-fedora-centos-red-hat-rhel/))

    $ cd /opt/MMI-ORR/Downloads
    $ # get the file from oracle (jdk-7u21-linux-x64.rpm)
    $ sudo rpm -Uvh jdk-7u21-linux-x64.rpm
    $ sudo alternatives --config java
    There are 5 programs which provide 'java'.
    
      Selection    Command
    -----------------------------------------------
    *+ 1           /usr/lib/jvm/jre-1.7.0-openjdk.x86_64/bin/java
       2           /usr/lib/jvm/jre-1.6.0-openjdk.x86_64/bin/java
       3           /usr/lib/jvm/jre-1.5.0-gcj/bin/java
       4           /usr/java/latest/jre/bin/java
       5           /usr/java/jdk1.7.0_21/jre/bin/java
    
    Enter to keep the current selection[+], or type selection number: 5
    [__@mmisw MMI-ORR]$ java -version
    java version "1.7.0_21"
    Java(TM) SE Runtime Environment (build 1.7.0_21-b11)
    Java HotSpot(TM) 64-Bit Server VM (build 23.21-b01, mixed mode)
    


* Apache HTTP server (devel)

    $ sudo yum install httpd-devel.x86_64

* Apache Tomcat

    $ wget "http://apache.mirrors.tds.net/tomcat/tomcat-7/v7.0.40/bin/apache-tomcat-7.0.40.tar.gz"
    $ cd /opt/
    $ sudo tar zxf ~-/apache-tomcat-7.0.40.tar.gz
    $ sudo ln -s /opt/apache-tomcat-7.0.40 ./tomcat


* subversion:

    $ sudo yum install subversion
    $ svn --version
    svn, version 1.6.11 (r934486)
       compiled Apr 11 2013, 16:13:51

* Apache Ant:

    $ wget "http://mirror.cogentco.com/pub/apache//ant/binaries/apache-ant-1.9.0-bin.tar.gz"
    $ cd /opt/
    $ sudo tar zxf ~-/apache-ant-1.9.0-bin.tar.gz


### Not required (but useful)

* w3m -- `sudo yum install w3m`


## Apache and Tomcat

### Building mod_jk

    $ wget "http://mirror.reverse.net/pub/apache//tomcat/tomcat-connectors/jk/tomcat-connectors-1.2.37-src.tar.gz"

    $ cd /opt/MMI-ORR/code
    $ tar zxf /opt/MMI-ORR/Downloads/tomcat-connectors-1.2.37-src.tar.gz
    $ cd tomcat-connectors-1.2.37-src/
    $ # according to BUILD.txt:
    $ cd native/
    $ ./configure --with-apxs=/usr/sbin/apxs
    $ make
    $ sudo make install

    $ ls -l /usr/lib64/httpd/modules/mod_jk.so
    -rwxr-xr-x. 1 root root 1113552 May 20 17:11 /usr/lib64/httpd/modules/mod_jk.so

### Edit `/etc/httpd/conf/httpd.conf`

    LoadModule jk_module modules/mod_jk.so
    <IfModule mod_jk.c>
            JKWorkersFile /etc/httpd/conf/workers.properties
            JKLogFile /var/log/httpd/mod_jk.log
            JKLogLevel info
            JkShmFile /var/log/httpd/mod_jk.shm
            JKMount /*.jsp mmi
            JKMount /servlet/* mmi
            JKMount /examples/* mmi
    </IfModule>

### Create `Create /etc/httpd/conf/workers.properties`

    # MMISW
    # Define some properties
    workers.apache_log=/var/log/httpd/mod_jk.log
    workers.tomcat_home=/opt/tomcat
    workers.java_home=/usr/java/jdk1.7.0_21
    worker.list=mmi
    # Set properties for mmi (ajp13)
    worker.mmi.type=ajp13
    worker.mmi.host=localhost
    worker.mmi.port=8009

### Update `/etc/httpd/conf.d/ssl.conf`

    ...
    # MMISW
    RewriteEngine On
    RewriteCond %{HTTPS} on
    RewriteRule ^/(.*) http://%{HTTP_HOST}%{REQUEST_URI}

    </VirtualHost>


### Tomcat init

* Created /etc/init.d/tomcat (copied/adapted from UCSD's /etc/init.d/apache) and then:

    $ sudo /sbin/chkconfig --add tomcat
    $ sudo /sbin/chkconfig --level 345 tomcat on
    $ sudo /sbin/chkconfig --list tomcat
    tomcat          0:off   1:off   2:off   3:on    4:on    5:on    6:off

