## See Also

The [Let's Encrypt](https://github.com/msimerson/Mail-Toaster-6/wiki/letsencrypt) page has additional resources for TLS testing.

## create jail 'monitoring'

Keep all the testing and monitoring stuff in a jail.

```sh
. mail-toaster.sh && provision monitor
```

### Test SMTP

Send an email with swaks:

```sh
jexec monitor swaks -to postmaster@$TOASTER_MAIL_DOMAIN -server $(get_jail_ip haraka)
=== Trying 172.16.15.9:25...
=== Connected to 172.16.15.9.
<-  220 haraka ESMTP Haraka 2.7.2 ready
 -> EHLO monitor
<-  250-haraka Hello monitor [172.16.15.11], Haraka is at your service.
<-  250-PIPELINING
<-  250-8BITMIME
<-  250-SIZE 26214400
<-  250 STARTTLS
 -> MAIL FROM:<root@monitor>
<-  250 sender <root@monitor> OK
 -> RCPT TO:<postmaster@imac27.simerson.net>
<-  250 recipient <postmaster@imac27.simerson.net> OK
 -> DATA
<-  354 go ahead, make my day
 -> Date: Mon, 14 Dec 2015 20:45:18 -0800
 -> To: postmaster@imac27.simerson.net
 -> From: root@monitor
 -> Subject: test Mon, 14 Dec 2015 20:45:18 -0800
 -> X-Mailer: swaks v20130209.0 jetmore.org/john/code/swaks/
 -> 
 -> This is a test mailing
 -> 
 -> .
<-  250 ok 1450154720 qp 21123 (E0CD6466-E60A-42A2-8612-2F7FF334D884.1)
 -> QUIT
<-  221 haraka closing connection. Have a jolly good day.
=== Connection closed with remote host.
```

Voila, Haraka accepted the message. 

### Test with TLS

Make sure encryption is set up properly:

```sh
jexec monitor swaks -to postmaster@$TOASTER_MAIL_DOMAIN -server $(get_jail_ip haraka) -tls
<snip>
<-  250 STARTTLS
 -> STARTTLS
<-  220 Go ahead.
=== TLS started with cipher TLSv1.2:ECDHE-RSA-AES256-GCM-SHA384:256
=== TLS no local certificate set
=== TLS peer DN="/C=US/ST=Wash/L=Seat/O=TNPI/CN=imac27.simerson.net"
 ~> EHLO monitor
<~  250-haraka Hello monitor [172.16.15.11], Haraka is at your service.
<snip>
```

The connection was TLS encrypted and the message was again delivered.

### What happened to our messages?

```sh
cat $ZFS_JAIL_MNT/haraka/var/log/maillog
```

See [the output](https://gist.github.com/msimerson/40c534999e30102810ac).

Upon reading the haraka logs, we can see that the message was scanned by spamassassin, clamav, avg, and a few other Haraka plugins. After passing all the filter checks, it was forwarded to the vpopmail jail.

We can also see what happened to the messages next:

```sh
cat $ZFS_JAIL_MNT/vpopmail/var/log/maillog
Dec 14 20:45:20 vpopmail qmail: 1450154720.929402 new msg 28724
Dec 14 20:45:20 vpopmail qmail: 1450154720.930006 info msg 28724: bytes 1066 from <root@monitor> qp 21123 uid 89
Dec 14 20:45:20 vpopmail qmail: 1450154720.934323 starting delivery 2: msg 28724 to local simerson.net-postmaster@imac27.simerson.net
Dec 14 20:45:20 vpopmail qmail: 1450154720.934696 status: local 1/10 remote 0/20
Dec 14 20:45:20 vpopmail qmail: 1450154720.938745 delivery 2: success: did_0+0+1/
Dec 14 20:45:20 vpopmail qmail: 1450154720.938842 status: local 0/10 remote 0/20
Dec 14 20:45:20 vpopmail qmail: 1450154720.938875 end msg 28724
```

Qmail accepted the message and piped it to vdelivermail (part of vpopmail) which then dropped it into the postmaster's Maildir format mailbox. We can see the message file itself:

```sh
# ls $ZFS_JAIL_MNT/vpopmail/usr/local/vpopmail/domains/imac27.simerson.net/postmaster/Maildir/new/                                
1450154720.21125.vpopmail,S=1132  1450156139.21436.vpopmail,S=1203
```

Those are the messages we just sent.

## Check emails simulating a MUA

### Check with POP3

```sh
# nc $(get_jail_ip dovecot) 110
+OK Mail Toaster (Dovecot) ready.
user postmaster@imac27.simerson.net
+OK
pass %99#7DRTyb1eLk
+OK Logged in.
list
+OK 2 messages:
1 1158
2 1230
.
quit
+OK Logging out.
```

### Check with IMAP

```sh
# nc $(get_jail_ip dovecot) 143
* OK [CAPABILITY IMAP4rev1 LITERAL+ SASL-IR LOGIN-REFERRALS ID ENABLE IDLE STARTTLS AUTH=PLAIN AUTH=LOGIN AUTH=DIGEST-MD5 AUTH=CRAM-MD5] Mail Toaster (Dovecot) ready.
. login postmaster@simerson.net %99#7DRTyb1eLk
. OK [CAPABILITY IMAP4rev1 LITERAL+ SASL-IR LOGIN-REFERRALS ID ENABLE IDLE SORT SORT=DISPLAY THREAD=REFERENCES THREAD=REFS THREAD=ORDEREDSUBJECT MULTIAPPEND URL-PARTIAL CATENATE UNSELECT CHILDREN NAMESPACE UIDPLUS LIST-EXTENDED I18NLEVEL=1 CONDSTORE QRESYNC ESEARCH ESORT SEARCHRES WITHIN CONTEXT=SEARCH LIST-STATUS BINARY MOVE SPECIAL-USE QUOTA] Logged in
. EXAMINE INBOX
* FLAGS (\Answered \Flagged \Deleted \Seen \Draft)
* OK [PERMANENTFLAGS ()] Read-only mailbox.
* 2 EXISTS
* 0 RECENT
* OK [UNSEEN 1] First unseen.
* OK [UIDVALIDITY 1450156592] UIDs valid
* OK [UIDNEXT 3] Predicted next UID
* OK [HIGHESTMODSEQ 1] Highest
. OK [READ-ONLY] Examine completed (0.000 + 0.000 secs).
. logout
* BYE Logging out
. OK Logout completed.
```

I've got two messages in my inbox.

### IMAP SSL

Same as above but with TLS encryption:

```sh
openssl s_client -connect $(get_jail_ip dovecot):993
```

### webmail

Get the URL to your server to copy/paste into your web browser:

```sh
get_public_ip && echo http://$PUBLIC_IP4/
```

Point a web browser at your servers public IP and you should be treated to a HTML 5 index page with links to the web interfaces of installed applications.

![Roundcube Image](https://cloud.githubusercontent.com/assets/261635/11802895/472dfcfa-a2aa-11e5-9283-9d9770ea47c3.png)