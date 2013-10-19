# errors with PHP 5.3.3

(2013-10-02)

```shell
$ links http://localhost
$ tail -f /var/log/httpd/marinemeatadata_error_log.1380758400
...
PHP Notice:  Undefined offset: 8192 in /var/lib/marinemetadata/mmi/includes/common.inc on line 601
... and several other similar in other places ...
```

Since the drupal images are identical, seems like PHP v 5.3.3 is more strict than v.5.1.6 (used in previous host).

How to solve this?

- one possibility to explore is to downgrade PHP to 5.1.x on CentoOS, but some searching/and attempts seem to indicate this is not a "straightforward" to do.  (Not to mention that the whole Drupal/PHP thing is so old now!).
One ref: http://lowendtalk.com/discussion/957/installing-php-5-1-on-centos-6

- other possible option would be to build/install PHP 5.1.x from source:
Links:
-- http://museum.php.net/php5/php-5.1.6.tar.gz
-- http://www.wolflabs.org/2008/12/08/installing-php-from-source-on-centos-x86_64-w-apache/

```
$ wget http://museum.php.net/php5/php-5.1.6.tar.gz
$ sudo yum groupinstall 'Development Tools'
$ sudo yum install -y libxml2 libxml2-devel
$ ./configure
...
+--------------------------------------------------------------------+
|                        *** WARNING ***                             |
|                                                                    |
| You will be compiling the CGI version of PHP without any           |
| redirection checking.  By putting this cgi binary somewhere in     |
| your web space, users may be able to circumvent existing .htaccess |
| security by loading files directly through the parser.  See        |
| http://www.php.net/manual/security.php for more details.           |
+--------------------------------------------------------------------+

$ make
$ sudo make install
```

Now, enable Apache with this old PHP ...
... problems:

configuring PHP again to enable apxs :
```
$ ./configure --with-apxs2   --with-mysql --with-mysqli --with-zlib
```

problems ... 
.. trying install apache from source (httpd-2.2.25):
```
# yum install openssl-devel
# ./configure --enable-ssl --enable-so
# yum install openssl-devel
# make
# make install
```

- one other option would be to downgrade the OS itself  (it seems it would be easier to install PHP 5.1.x under CentOS 5).  The old host has CentOS 5.5.


..... well, this approach is proving time-consuming and not getting anywhere `:/`

Summary for now:
Two options:
- Try to fix the PHP 5.3 errors, so we could continue using CentOS 6.4 and PHP 5.3.3 on the new host; or
- Downgrade new host to CentOS 5.5 and redo the whole thing again
