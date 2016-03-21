# Hardened

## Diffie-Hellman 

The [Diffie-Hellman](https://wiki.openssl.org/index.php/Diffie_Hellman) algorithm provides the capability for two communicating parties to agree upon a shared secret between them. Its an agreement scheme because both parties add material used to derive the key (as opposed to transport, where one party selects the key). The shared secret can then be used as the basis for some encryption key to be used for further communication. 

### Diffie-Hellman in SSL/TLS

Current real-world deployment of Diffie-Hellman is less secure than previously believed.There are three recommendations for [correctly deploying Diffie-Hellman for TLS](https://weakdh.org/sysadmin.html):

#### Generate a Strong, Unique Diffie Hellman Group

```
# cd /etc/pki/tls/certs
# openssl dhparam -out dhparams.pem 2048
# ls
-rw-rw-r-- 1 root root   424 Jun 29 12:23 dhparams.pem
```

#### Safe Cipher Suites for Nginx

To be placed in ```/etc/nginx/ssl/ssl.conf``` : 
```
ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';

ssl_prefer_server_ciphers on;
```

#### Specify the Diffie Hellman parameters 

Add this line in ```/etc/nginx/ssl/ssl.conf```:

```
ssl_dhparam  /etc/pki/tls/certs/dhparams.pem;
```

* Deploy (Ephemeral) Elliptic-Curve Diffie-Hellman (ECDHE)


## Iptables
In most common use cases will only use two of these: **filter** and **nat**. Tables consist of chains, which are lists of rules which are followed in order. The default table, **filter**, contains three built-in chains: INPUT, OUTPUT and FORWARD which are activated at different points of the packet filtering process. The nat table includes PREROUTING, POSTROUTING, and OUTPUT chains.

**iptables** are managed by a systemd service _iptables_. Using this service needs to disable the default _firewall.d_ service.
```
# systemctl mask firewalld.service
Created symlink from /etc/systemd/system/firewalld.service to /dev/null.
```

### chains
1. INPUT
the default chain is used for packets addressed to the system. Use this to open or close incoming ports (such as 80,25, and 110 etc) and ip addresses / subnet (such as 202.54.1.20/29). 
2. OUTPUT 
the default chain is used when packets are generating from the system. Use this open or close outgoing ports and ip addresses / subnets.
3. FORWARD 
the default chains is used when packets send through another interface. Usually used when you setup Linux as router. For example, eth0 connected to ADSL/Cable modem and eth1 is connected to local LAN. Use FORWARD chain to send and receive traffic from LAN to the Internet.

### target
Target Meanings

1. the target ACCEPT means allow packet.
2. the target REJECT means to drop the packet and send an error message to remote host.
3. the target DROP means drop the packet and do not send an error message to remote host or sending host.

### editing rules
Rules are written in the configuration file ```/etc/sysconfig/iptables```. Rules can be added either by appending a rule to a chain or inserting them at a specific position on the chain.

_**NOTE**_: Because iptables processes rules in linear order, from top to bottom within a chain, it is advised to put frequently-hit rules near the start of the chain.

**we have to set the default policy for the INPUT chain to DROP in case something somehow slips by our rules. Dropping all traffic and specifying what is allowed is the best way to make a secure firewall**

First, we will drop forwarding as poppy is not acting as a router.
```
# iptables -P FORWARD DROP
# iptables-save > /etc/sysconfig/iptables
# systemctl restart iptables
# iptables -nvL
-----------------
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain FORWARD (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

```

```
# iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 5432 -j ACCEPT
```
After any change, save to keep changes persistent on reboot and restart the service

```
# iptables-save > /etc/sysconfig/iptables 
# systemctl restart iptables

```

```
# iptables-restore /etc/sysconfig/iptables 
# systemctl restart iptables

```


### listing rules
```
# iptables --line-numbers -n -L
# iptables -nvL
--------------------
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
```

Above output show no rules



## Partition ##
* Any directory tree a user should be able to write to (e.g. /home, /tmp) should be on a separate partition and use disk quotas.
* For extra security, static data can be put on a separate partition that is mounted read-only.
* When mounting an ext2 partition, you have several options you can apply to the file /etc/fstab. The options are:

    nosuid - Will ignore the SUID bit and make it just like an ordinary file

    noexec - Will prevent execution of files from this partition

    nodev - Ignores devices

### Journaled quotas ###
#### Enabling ####
Putting quotas on a file system restricts disk usage on a per-user or per-group basis.
* Modify ```/etc/fstab``` and add ```usrjquota=aquota.user,grpjquota=aquota.group,jqfmt=vfsv0``` to the partitions to restrict disk usage on.
* Create the quota files (aquota.user and aquota.group) and place them in the root of the partition with quotas. 
* Create the quota index for all partitions: ```# quotacheck -vguma ```
* Enable the quotas: ``` # quotaon -av```

#### Configuring ####
* Edit user quota: ```# edquota $USER```



## System settings ##
* ```/etc/securetty``` 

Allows to specify which tty (terminal) devices root is allowed to login to. Comment all lines except tty1 if you are using udev. This will ensure that root only can login once and only on one terminal.
* ```/etc/security/limits.conf```

Controlling resource usage can be very effective when trying to prevent a local Denial of Service or restricting the maximum allowed logins for a group or user
* ```/etc/security/access.conf```

This table is used to control who can and cannot login based on user name, group name or host name.



## Linux kernel
### Grsecurity ##
All tmp files should be placed under some user-owned private subdirectory in /tmp/. Use the /tmp/user.$USER/ name.chmod 700
* it fixes a problem where hardened kernels (like grsecurity) disallow programs from running binaries that are placed in directories writeable but someone else then user.

### Selinux

## Network

### fail2ban
[**Fail2ban**](http://www.fail2ban.org/wiki/index.php/Main_Page) is a service that monitors logfiles to detect potential intrusion attempts and places bans using a variety of methods. It is a client/server architecture. 

The server itself knows nothing about the configuration files. Thus, at start-up, the server is in a "default" state in which no jails are defined. **fail2ban-client** is the frontend of Fail2ban. It connects to the server socket file and sends commands in order to configure and operate the server.

Fail2ban main configuration file is ```/etc/fail2ban/jail.conf``` and contains the declaration of your jails.
DO NOT edite this file, instead, create local configuration files at ```/etc/fail2ban/jail.d/local.conf```. Every _.conf_ file can be overridden with a file named _.local_. The _.conf_ file is read first, then _.local_, with later settings overriding earlier ones.

See main settings:
```
# fail2ban-client -d
['set', 'syslogsocket', 'auto']
['set', 'logtarget', '/var/log/fail2ban.log']
['set', 'loglevel', 'INFO']
['set', 'dbpurgeage', 86400]
['set', 'dbfile', '/var/lib/fail2ban/fail2ban.sqlite3']
```

### Router

[Test UPn exposure](Phttps://www.grc.com).

Results:
```
GRC Port Authority Report created on UTC: 2015-06-07 at 13:09:12

Results from scan of ports: 0-1055

    2 Ports Open
    2 Ports Closed
 1052 Ports Stealth
---------------------
 1056 Ports Tested

Ports found to be OPEN were: 22, 80

Ports found to be CLOSED were: 443, 587
```

## Xinetd

## Libcap-ng

## Openscap

## R-digest

## Fips


## Ressources ##
* [Mozilla FIPS]https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/FIPS_Mode_-_an_explanation
* [infosecinstitute-gento hardening](http://resources.infosecinstitute.com/gentoo-hardening-part-2-introduction-pax-grsecurity/)
* [gentoo hardened project](https://wiki.gentoo.org/wiki/Project:Hardened)
* [gentoo security handbook](http://www.gentoo.org/doc/en/security/security-handbook.xml?part=1&chap=5)

* [Fail2ban manual](http://www.fail2ban.org/wiki/index.php/MANUAL_0_8)
* [Fail2ban Archwiki](https://wiki.archlinux.org/index.php/Fail2ban)
* [Diffie-Hellman for TLS](https://weakdh.org/sysadmin.html)
* [Archwiki: simple firewall with iptables](https://wiki.archlinux.org/index.php/Simple_stateful_firewall)
* [Fedora: edit ip tables](https://fedoraproject.org/wiki/How_to_edit_iptables_rules)
