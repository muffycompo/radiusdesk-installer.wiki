### Frequently Ask Questions

1. Why do I get an SSL3 handshake error when running RADIUSDesk Installer on Ubuntu 14.x?  
    -  Ubuntu 14.x comes with python 2.7.6 and will need to be upgraded to 2.7.9+ as follows:

```bash
apt-add-repository ppa:fkrull/deadsnakes-python2.7
apt-get update
apt-get upgrade
```

2. Why does RADIUSDesk Installer fail to start MySQL and FreeRADIUS on CentOS by showing a connection error?
   - Usually, this is caused by having SELinux enabled or iptables running the default rules. Make sure SELinux is set to Permissive (`setenforce 0`) or disabled (`vi /etc/sysconfig/selinux`)