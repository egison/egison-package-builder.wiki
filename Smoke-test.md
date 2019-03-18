## Environment
* egison 3.7.14
* AWS t2.micro instances
* AMI is x86_64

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