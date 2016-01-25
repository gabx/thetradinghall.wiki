# Email server

----
There are a number of components that make up a complete email system. Below is a brief description of each one:

* Mail User Agent

This is the part of the system that the typical user is likely to be most familiar with. The Mail User Agent (MUA), or mail client, is the application that is used to write, send and read email messages. Anyone who has written and sent a message on any computer has used a Mail User Agent of one type or another.

* Mail Transfer Agent

The Mail Transfer Agent (MTA) is the part of the email system that does much of the work of transferring the email messages from one computer to another (either on the same local network or over the internet to a remote system). Once configured correctly, most users will not have any direct interaction with their chosen MTA unless they wish to re-configure it for any reason. The two most popular choices of MTA available for Linux are [sendmail](http://www.sendmail.com/sm/open_source/) and [Postfix](http://www.postfix.org/). 

* Mail Delivery Agent

Another part of the infrastructure that is typically hidden from the user, the Mail Delivery Agent (MDA) sits in the background and performs filtering on the email messages between the Mail Transfer Agent and the mail client (MUA). The most popular form of MDA is a spam filter to remove all the unwanted email messages from the system before they reach the inbox of the user’s mail client (MUA). Popular MDAs are [Spamassassin](http://spamassassin.apache.org/) and [Procmail](http://www.procmail.org/). 

* SMTP

SMTP is an acronym for Simple Mail Transport Protocol. This is the protocol used by the email systems to transfer mail messages from one server to another. This protocol is essentially the communications language that the MTAs use to talk to each other and transfer messages back and forth.

One important point to make about the SMTP protocol is that it does not require authentication. This allows anyone on the Internet to send email to anyone else or even to large groups of people. It is this characteristic of SMTP that makes junk email or spam possible.

## Mail Transfert Agent

Install postfix and openssl packages.

### Configuration
#### DNS record

An MX record should point to the mail host. Usually this is done from configuration interface of your [DNS provider](https://dns.he.net).

**_NOTE_**: Some mail servers will not deliver mail to you if your MX record points to a CNAME. For best results, always point an MX record to an A record definition. For more information, see e.g. [Wikipedia:List of DNS record types](https://en.wikipedia.org/wiki/List_of_DNS_record_types).


AXFR output:
```
mail.thetradinghall.com.	86400	IN	A	212.147.52.214
thetradinghall.com.	        86400	IN	MX  10  mail.thetradinghall.com.
```

#### Ports

465 is needed for SMTP with SSL and 587 for SMTP

#### Postfix

```/etc/postfix/master.cf``` is the master configuration file where you can specify what kinds of protocols you will serve.
```/etc/postfix/main.cf``` is the main configuration file where everything is configured.

#### SSL

[Disable SSL3](http://disablessl3.com/)

## Simple Mail Transfer Protocol
### IMAP

When using an **IMAP** mail server, email messages remain on the server where users can read or delete them. **IMAP** also allows client applications to create, rename, or delete mail directories on the server to organize and store email. The default server under Fedora is [dovecot](http://dovecot.org/) and is provided by the dovecot package.


## Ressources

* [Email server on Fedora](http://www.techotopia.com/index.php/Configuring_a_Fedora_Linux_Email_Server)
* [Fedora official documentation: mail servers](http://docs.fedoraproject.org/en-US/Fedora/22/html/System_Administrators_Guide/ch-Mail_Servers.html)
* [Archlinux wiki: postfix](https://wiki.archlinux.org/index.php/Postfix)
