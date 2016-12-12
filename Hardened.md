# Hardened


## Cryptography

### TLS




### Diffie-Hellman 

The [Diffie-Hellman](https://wiki.openssl.org/index.php/Diffie_Hellman) algorithm provides the capability for two communicating parties to agree upon a shared secret between them. Its an agreement scheme because both parties add material used to derive the key (as opposed to transport, where one party selects the key). The shared secret can then be used as the basis for some encryption key to be used for further communication. 

#### Diffie-Hellman in SSL/TLS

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


## Server certificates

### Types of certificates

There are, broadly speaking, three types of SSL certificates that Certificate Authorities issue, each with increasing levels of “identity assurance”. 

1- Domain Validated (DV certificates)

one must only proveOrganization Validated” or OV certificates that they control the host or domain to be certified

2- Organization Validated (OV certificates)

One must prove control of the domain using the same mechanisms allowed for DV but must also prove two additional things. First is who the legal entity that controls the domain is. Second is that the requester is acting on behalf of that entity.

3- Extended Validation (EV certificates)

These are logically the same as OV except the requirements that must be met when verifying the legal entity and requestor affiliation are higher


**Let’s Encrypt issues only Domain Validated certificates and only issues server certificates. They cannot validate user IDs.**

### Request validation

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


## System maintenance

*  Password Expiration of User
```
# chage -M 60 -w 7 User <<---- expires in 60 days with 7 days before warning
# chage -l User <<----- list setings for User
```

## Public Key Infrastructure 

[**PKI**](https://en.wikipedia.org/wiki/Public_key_infrastructure) is a set of roles, policies, and procedures needed to create, manage, distribute, use, store, and revoke digital certificates[1] and manage public-key encryption

TTH design is a _three tier_ structure hierarchy:

Root CA ----> Intermediate CA -----> Signing CA

### Glossary

* Certificate (cert)

The public half of a public/private key pair with some additional metadata about who issued it etc. It may be freely given to anyone.

* Private Key

A private key can verify that its corresponding certificate/public key was used to encrypt data. It is never given out publicly.

* Certificate Authority (CA)

A company that issues digital certificates. For SSL/TLS certificates, there are a small number of providers (e.g. Symantec/Versign/Thawte, Comodo, GoDaddy, LetsEncrypt) whose certificates are included by most browsers and Operating Systems. They serve the purpose of a “trusted third party”.

There are three types of CA:

Root CA
    CA at the root of a PKI hierarchy. Issues only CA certificates.
Intermediate CA
    CA below the root CA but not a signing CA. Issues only CA certificates.
Signing CA
    CA at the bottom of a PKI hierarchy. Issues only user certificates. 

* Certificate Signing Request (CSR)

A file generated with a private key. A CSR can be sent to a CA to request to be signed. The CA uses its private key to digitally sign the CSR and create a signed cert. Browsers can then use the CA’s cert to validate the new cert has been approved by the CA.

* X.509

A specification governing the format and usage of certificates.

_**Best practice**_:

* use two two distinct keys, one for signing and one for encryption
* use two openssl config files: one for CSR and one for CA

### Digital signature

A digital ID contains information such as your name and email address, the name of the company that issued your digital ID, a serial number, and an expiration date. You usually only have one, like a driver’s license, but you can have multiple for different signing circumstances. Essentially, it proves your identity to people that receive a document that you have signed digitally.

The overall scheme is the following one:

1- create the Certifate Authority
2- create the Certificate Signing Request
3- create the **PKCS12** signing certificate


In cryptography, [PKCS #12](https://en.wikipedia.org/wiki/PKCS_12) defines an archive file format for storing many cryptography objects as a single file. It is commonly used to bundle a private key with its X.509 certificate or to bundle all the members of a chain of trust. It is the defacto file format for moving private keys and certificates around. It was defined by RSA and Microsoft in the late 90s and is used by Windows extensively

#### Create the intermediate pair

An intermediate certificate authority (CA) is an entity that can sign certificates on behalf of the root CA. The root CA signs the intermediate certificate, forming a chain of trust.

We will use the the pair root CA cert and key created by Let's encrypt for thetradinghall.com. The private key, _privkey1.pem_, is placed inside ```/storage/development/private``` and the certificate, _cert1.pem_, inside directory ```/storage/development/certs```.

This consists of the root key and root certificate. _This pair forms the identity of your CA_. Typically, the root CA does not sign server or client certificates directly. The root CA is only ever used to create one or more intermediate CAs, which are trusted by the root CA to sign certificates on their behalf. This is best practice. It allows the root key to be kept offline and unused as much as possible, as any compromise of the root key is disastrous.


1- Create the directory structure. The index.txt and serial files act as a flat file database to keep track of signed certificates.

```
# mkdir /storage/development
# cd /storage/development
# mkdir certs crl newcerts private
# chmod 700 private
# touch index.txt
# echo 1000 > serial
# mkdir /storage/development/intermediate
# cd /storage/development/intermediate
# mkdir certs crl csr newcerts private
# chmod 700 private
# touch index.txt
# echo 1000 > serial
# echo 1000 > crlnumber
```

2- Write the openssl configuration files




User certificates have the user name as the CN, and their email address

Host certificates have the hostname as the CN

Verify the intermediate certificate against the root certificate. An OK indicates that the chain of trust is intact.

```
$ openssl verify -CAfile certs/ca.cert.pem intermediate/certs/intermediate1.cert.pem 
intermediate/certs/intermediate1.cert.pem: OK
```

Create the certificate chain file


When an application tries to verify a certificate signed by the intermediate CA, it must also verify the intermediate certificate against the root certificate. To complete the chain of trust, create a CA certificate chain to present to the application.

To create the CA certificate chain, concatenate the intermediate and root certificates together. We will use this file later to verify certificates signed by the intermediate CA.

```
$ cat intermediate/certs/intermediate.cert.pem \
      certs/ca.cert.pem > intermediate/certs/ca-chain.cert.pem
```



#### Sign Email client certificates

We will be signing certificates using our intermediate CA.


## DDoS attacks

https://www.nginx.com/blog/mitigating-ddos-attacks-with-nginx-and-nginx-plus/

A [Distributed Denial-of-Service (DDoS) attack](https://www.nginx.com/resources/glossary/what-is-distributed-denial-of-service/) is an attempt to make a service, usually a website, unavailable by bombarding it with so much traffic from multiple machines that the server providing the service is no longer able to function correctly because of resource exhaustion.

Typically, the attacker tries to saturate a system with so many connections and requests that it is no longer able to accept new traffic, or becomes so slow that it is effectively unusable.

NGINX and NGINX Plus have a number of features that – in conjunction with the characteristics of a DDoS attack mentioned above – can make them a valuable part of a DDoS attack mitigation solution.


### Limiting the Rate of Requests


## TCP/IP stack hardening

The following specifies a parameter set to tighten network security options of the kernel for the IPv4 protocol and related IPv6 parameters where an equivalent exists. 

```
/etc/sysctl.d/51-net.conf
-----------------------------
#### ipv4 networking and equivalent ipv6 parameters ####

## TCP SYN cookie protection (default)
## helps protect against SYN flood attacks
## only kicks in when net.ipv4.tcp_max_syn_backlog is reached
net.ipv4.tcp_syncookies = 1

## protect against tcp time-wait assassination hazards
## drop RST packets for sockets in the time-wait state
## (not widely supported outside of linux, but conforms to RFC)
net.ipv4.tcp_rfc1337 = 1

## sets the kernels reverse path filtering mechanism to value 1(on)
## will do source validation of the packet's recieved from all the interfaces on the machine
## protects from attackers that are using ip spoofing methods to do harm
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv6.conf.default.rp_filter = 1
net.ipv6.conf.all.rp_filter = 1

## tcp timestamps
## + protect against wrapping sequence numbers (at gigabit speeds)
## + round trip time calculation implemented in TCP
## - causes extra overhead and allows uptime detection by scanners like nmap
## enable @ gigabit speeds
net.ipv4.tcp_timestamps = 0
#net.ipv4.tcp_timestamps = 1

## log martian packets
net.ipv4.conf.default.log_martians = 1
net.ipv4.conf.all.log_martians = 1

## ignore echo broadcast requests to prevent being part of smurf attacks (default)
net.ipv4.icmp_echo_ignore_broadcasts = 1

## ignore bogus icmp errors (default)
net.ipv4.icmp_ignore_bogus_error_responses = 1

## send redirects (not a router, disable it)
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.send_redirects = 0

## ICMP routing redirects (only secure)
#net.ipv4.conf.default.secure_redirects = 1 (default)
#net.ipv4.conf.all.secure_redirects = 1 (default)
net.ipv4.conf.default.accept_redirects=0
net.ipv4.conf.all.accept_redirects=0
net.ipv6.conf.default.accept_redirects=0
net.ipv6.conf.all.accept_redirects=0
```


## Xinetd

## Libcap-ng

## Openscap

## R-digest

## Fips


## Ressources ##
* [Everything you want to know about TLS](http://www.robinhowlett.com/blog/2016/01/05/everything-you-ever-wanted-to-know-about-ssl-but-were-afraid-to-ask/)
* [CA/Browser Forum](https://cabforum.org/)
* [PKI Tutorial](https://pki-tutorial.readthedocs.org/en/latest/)
* [CACert WIKI](http://wiki.cacert.org/EmailCertificates)
* [Openssl x509v3](https://www.openssl.org/docs/manmaster/apps/x509v3_config.html)
* [Mozilla FIPS]https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/FIPS_Mode_-_an_explanation
* [infosecinstitute-gento hardening](http://resources.infosecinstitute.com/gentoo-hardening-part-2-introduction-pax-grsecurity/)
* [gentoo hardened project](https://wiki.gentoo.org/wiki/Project:Hardened)
* [gentoo security handbook](http://www.gentoo.org/doc/en/security/security-handbook.xml?part=1&chap=5)
* [Disable SSL2 and 3](http://disablessl3.com/)
* [Fail2ban manual](http://www.fail2ban.org/wiki/index.php/MANUAL_0_8)
* [Fail2ban Archwiki](https://wiki.archlinux.org/index.php/Fail2ban)
* [Diffie-Hellman for TLS](https://weakdh.org/sysadmin.html)
* [Archwiki: simple firewall with iptables](https://wiki.archlinux.org/index.php/Simple_stateful_firewall)
* [Fedora: edit ip tables](https://fedoraproject.org/wiki/How_to_edit_iptables_rules)
