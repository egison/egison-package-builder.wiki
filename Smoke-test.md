## Environment
* egison 3.7.14
* AWS t2.micro instances
* AMI is x86_64

### Ubuntu 12.04

```
ubuntu@ip-172-31-17-234:~$ uname -a
Linux ip-172-31-17-234 3.2.0-58-virtual #88-Ubuntu SMP Tue Dec 3 17:58:13 UTC 2013 x86_64 x86_64 x86_64 GNU/Linux

ubuntu@ip-172-31-17-234:~$ cat /etc/issue
Ubuntu 12.04.4 LTS \n \l

ubuntu@ip-172-31-17-234:~$ sudo dpkg -i ./egison-3.7.14.x86_64.deb

ubuntu@ip-172-31-17-234:~$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a $b> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```


### CentOS 6.10

```
[centos@ip-172-31-34-21 ~]$ uname -a
Linux ip-172-31-34-21 2.6.32-754.10.1.el6.x86_64 #1 SMP Tue Jan 15 17:07:28 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux

[centos@ip-172-31-34-21 ~]$ cat /etc/redhat-release
CentOS release 6.10 (Final)

## centos 6 の yum は https 対応してなかった
[centos@ip-172-31-34-21 ~]$ sudo yum install ./egison-3.7.14.x86_64.rpm
[centos@ip-172-31-34-21 ~]$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a $b> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```

### CentOS 5.11

```
[root@ip-172-31-0-241 ~]# uname -a
Linux ip-172-31-0-241 2.6.18-398.el5 #1 SMP Tue Sep 16 20:50:52 EDT 2014 x86_64 x86_64 x86_64 GNU/Linux

[root@ip-172-31-0-241 ~]# cat /etc/redhat-release
CentOS release 5.11 (Final)

[root@ip-172-31-0-241 ~]# rpm -ivh ./egison-3.7.14.x86_64.rpm
error: Failed dependencies:
        rpmlib(FileDigests) <= 4.6.0-1 is needed by egison-3.7.14-1552916275.x86_64
        rpmlib(PayloadIsXz) <= 5.2-1 is needed by egison-3.7.14-1552916275.x86_64

[root@ip-172-31-0-241 ~]# tar zxvf egison-3.7.14.x86_64.tar.gz

[root@ip-172-31-0-241 ~]# ./egison-3.7.14/bin/egison
FATAL: kernel too old
Segmentation fault
```

### RHEL 7.6

```
[ec2-user@ip-172-31-37-48 ~]$ cat /etc/redhat-release
Red Hat Enterprise Linux Server release 7.6 (Maipo)

[ec2-user@ip-172-31-37-48 ~]$ sudo yum install -y https://github.com/egison/egison-package-builder/releases/download/3.7.14/egison-3.7.14.x86_64.rpm

[ec2-user@ip-172-31-37-48 ~]$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a _> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```

### Amazon Linux 2 (amzn-ami-hvm-2018.03.0.20181129-x86_64-gp2)

```
[ec2-user@ip-172-31-4-246 ~]$ sudo yum install -y https://github.com/egison/egison-package-builder/releases/download/3.7.14/egison-3.7.14.x86_64.rpm

[ec2-user@ip-172-31-4-246 ~]$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a _> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```

### Fedoraa 29 (Fedora-Cloud-Base-29-20180821.n.0.x86_64-hvm-eu-west-1-gp2-0)

```
[fedora@ip-172-31-25-73 ~]$ cat /etc/redhat-release
Fedora release 29 (Twenty Nine)

[fedora@ip-172-31-25-73 ~]$ sudo yum install -y https://github.com/egison/egison-package-builder/releases/download/3.7.14/egison-3.7.14.x86_64.rpm

[fedora@ip-172-31-25-73 ~]$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a _> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```

### CentOS 7

```
[centos@ip-172-31-28-105 ~]$ cat /etc/redhat-release
CentOS Linux release 7.6.1810 (Core)

[centos@ip-172-31-28-105 ~]$ sudo yum install -y https://github.com/egison/egison-package-builder/releases/download/3.7.14/egison-3.7.14.x86_64.rpm

[centos@ip-172-31-28-105 ~]$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a _> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```

### Ubuntu 18.04

```
ubuntu@ip-172-31-9-222:~$ cat /etc/issue
Ubuntu 18.04.1 LTS \n \l

ubuntu@ip-172-31-9-222:~$ wget https://github.com/egison/egison-package-builder/releases/download/3.7.14/egison-3.7.14.x86_64.deb

ubuntu@ip-172-31-9-222:~$ sudo apt install ./egison-3.7.14.x86_64.deb

ubuntu@ip-172-31-9-222:~$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a _> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```

### Debian 9

```
admin@ip-172-31-18-147:~$ cat /etc/issue
Debian GNU/Linux 9 \n \l

admin@ip-172-31-18-147:~$ wget https://github.com/egison/egison-package-builder/releases/download/3.7.14/egison-3.7.14.x86_64.deb

admin@ip-172-31-18-147:~$ sudo apt install ./egison-3.7.14.x86_64.deb

admin@ip-172-31-18-147:~$ egison -e '(match-all {1 2 3 4} (list integer) [<join $a _> a])'
{{} {1} {1 2} {1 2 3} {1 2 3 4}}
```