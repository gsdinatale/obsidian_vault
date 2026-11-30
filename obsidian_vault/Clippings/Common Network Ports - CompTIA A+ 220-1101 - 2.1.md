---
title: "Common Network Ports - CompTIA A+ 220-1101 - 2.1"
source: "https://www.youtube.com/watch?v=dh8h-4u7Wak&list=PLG49S3nxzAnnOmvg5UGVenB_qQgsh01uC&index=26"
author:
  - "[[Professor Messer]]"
published:
created: 2026-11-30
description: "A+ Training Course Index: https://professormesser.link/1101videosProfessor Messer’s Course Notes: https://professormesser.link/1101notes- - - - -We use port ..."
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=dh8h-4u7Wak)

A+ Training Course Index: https://professormesser.link/1101videosProfessor Messer’s Course Notes: https://professormesser.link/1101notes- - - - -We use port ...

## Transcript

### Port numbers

**0:02** · In our previous video, we talked about how services have port numbers that they use so that other devices can communicate and use those services.

**0:10** · We refer to these as well-known port numbers because both the server and the client need to know exactly what port number they'll use to communicate.

**0:19** · This is not only important for the server and the client, but it's also important for any firewalls that may be in the middle of that communication.

**0:26** · Firewalls have to decide whether to allow or disallow this traffic, and they often make that decision based on the port number.

**0:33** · As we go through this video, you'll see that there are a lot of different port numbers that you should use.

**0:38** · And if you've never worked with port numbers before, this will seem like rote memorization.

**0:42** · But the port numbers themselves become easier and easier to remember as you continue to use them.

**0:48** · It's important to know these port numbers and what protocols are often used by a particular port number, but it's also important to know when you would use these protocols.

**0:57** · For example, your exam might ask you what port number is used by an application that transfers data in a particular way across the network.

**1:05** · Let's start our conversation of port numbers with FTP, or the file transfer protocol.

**1:10** · As the name implies, this is a protocol that transfers files from one device to another.

**1:15** · There are two port numbers used by FTP.

**1:18** · One is TCP port 20.

**1:20** · This is for data transfers.

**1:22** · And TCP port 21, which is used to control the data transfer.

**1:27** · FTP is a generic way to transfer data between devices, but it commonly requires some type of authentication to log in to that remote device.

**1:36** · So you might use a username and password, although some systems will allow you to log in as anonymous and use any password to gain access.

**1:44** · The FTP protocol also includes a number of file management functions.

**1:48** · So when you connect to an FTP server you can list all of the files on that server.

**1:52** · You can add, delete, rename, and perform other file management functions all by using FTP.

**1:58** · There may be times when you need to connect to a remote device through a terminal or command line front end.

**2:04** · It's common to use Secure Shell, or SSH, to provide this terminal connection to a remote device.

**2:10** · SSH commonly communicates over TCP using port 22, and it has this text-based front end to be able to access that remote device.

**2:19** · Although we see plain text on our screen, any communications sent over the network is sent as encrypted data.

**2:25** · That's where the secure comes from in the name Secure Shell.

**2:29** · There's another way to connect to a remote device using this text-based or console front end, and it's using Telnet, or the telecommunication network protocol.

### Telnet

**2:39** · Telnet commonly uses TCP port 23 to provide this connection, just like SSH.

**2:44** · Telnet provides this text-based front end that allows us to connect to the remote console of another device.

**2:50** · But unlike SSH, all of the communication between this Telnet front end and the Telnet server is all sent in the clear, or not encrypted.

**2:59** · This means that anyone who might be capturing packets between these two devices will see everything that you're sending over this link, including usernames, passwords, and everything else.

**3:10** · This is why we often say that you shouldn't use Telnet on your production networks and instead you should always use SSH for terminal communication.

**3:19** · There are probably millions of email servers that are located on the Internet.

### SMTP - Simple Mail Transfer Protocol

**3:24** · And the protocol that those emails server use to communicate with each other is the Simple Mail Transfer Protocol, or SMTP.

**3:31** · SMTP commonly uses TCP using port 25.

**3:36** · Not only is SMTP used to communicate between mail servers, but it's also used for our mail clients to send mail to a mail server.

**3:44** · So if you're using a mail client on your mobile device or your desktop computer and you're sending an email message, you could be using SMTP.

**3:52** · Although it's common to use SMTP to send mail, receiving mail is done using a completely different set of protocols.

**3:59** · So if you were to look at your email client, you're probably using IMAP or POP3 to be able to receive mail and SMTP to be able to send mail.

**4:09** · If you need to connect to a remote website, you would probably type into your browser www.professormesser.com and hit Enter.

**4:17** · Behind the scenes, your system needs to be able to communicate with the Professor Messer web server, but it has no idea what the IP address is for that server.

**4:26** · To be able to resolve an IP address from that fully qualified domain name, your system will use DNS, or the domain name system.

**4:35** · DNS commonly uses UDP port 53 to be able to make this connection between you and the DNS server.

**4:41** · These are obviously very critical resources because we don't often memorize IP addresses of servers, and very often server IP addresses can change without any type of notification.

**4:52** · It's DNS that provides that resolution between a name that we're typing in on the browser and the IP address that will be used for the actual communication.

**5:02** · If you've ever used your mobile device on the Wi-Fi network of a coffee shop, then you've automatically received an IP address that you can use on that network.

### DHCP - Dynamic Host Configuration Protocol

**5:12** · This IP address was assigned automatically using the Dynamic Host Configuration Protocol, or DHCP.

**5:19** · The well-known ports for DHCP are UDP port 67 and UDP port 68.

**5:25** · Of course, you need a DHCP server to assign these IP addresses to devices on your network, but that functionality is commonly built into the routers and wireless access points that we use these days.

**5:36** · This DHCP server will have a large pool of IP addresses that can then be assigned to devices on your network.

**5:43** · All of these IP addresses are assigned in real time.

**5:45** · So when you start up your computer, it queries the DHCP server and the DHCP server assigns your device all of your IP configuration details.

**5:54** · DHCP uses a leasing system to assign these IP addresses, so you are only using this IP address for a certain amount of time.

**6:02** · And after that lease expires and you're no longer on the network, that IP address goes back in the pool for someone else to use.

**6:09** · Network administrators can also configure DHCP servers to always assign the same IP address to certain devices.

**6:16** · So if there are routers, firewalls, switches, and other infrastructure devices on your network, your network administrator may configure DHCP reservations so those devices always receive the same IP address every time they're booted up.

**6:31** · This also means that if you need to change any of the IP configurations on these devices, you don't have to go to the devices to make those changes.

**6:38** · You simply make them on the DHCP server.

**6:41** · The next time that device requests a DHCP address, it will receive the new configuration.

**6:47** · If you've ever used a web browser, then you've used HTTP and HTTPS.

### HTTP and HTTPS

**6:53** · HTTP is the hypertext transfer protocol, and this is the common protocol used by our browsers to communicate to web servers.

**7:00** · There are two different protocols depending on the type of communication that you'll be doing.

**7:04** · If you're communicating in the clear, or in a non-encrypted form, you would be using the HTTP protocol, which uses TCP and port 80.

**7:13** · If your browser's communicating over an encrypted connection, then it's probably using HTTPS, the S being for secure, and that uses TCP port 443.

**7:25** · We mentioned earlier that sending email messages can use SMTP, or the Simple Mail Transfer Protocol.

### POP3 / IMAP

**7:31** · But to receive email messages, you would commonly use POP3 or IMAP.

**7:36** · POP3 is the Post Office Protocol version 3, and it commonly uses TCP port 110.

**7:41** · POP3 was designed to retrieve email messages to an email client, but it wasn't built for multiple email clients.

**7:49** · And of course, these days, we tend to walk around with many different mobile devices, all accessing the same email inbox.

**7:56** · To be able to synchronize across all of these different mailboxes, we commonly use IMAP4, or the Internet Message Access Protocol version 4.

**8:04** · IMAP commonly uses TCP port 143 to be able to download and manage that mailbox.

**8:11** · Many operating systems have their own method of transferring files and information between devices using that operating system.

**8:19** · Windows commonly uses Server Message Block, or SMB, to be able to provide this connection.

**8:25** · This is the protocol commonly used by Microsoft Windows, so if you're transferring files between devices or you're sending a print job to a printer, it's probably using SMB.

**8:34** · You might also hear SMB referenced as CIFS, or the Common Internet File System.

**8:40** · SMB uses a number of different protocols to be able to communicate.

**8:44** · And if you're communicating to an older Windows machine, you're probably using NetBIOS over TCP/IP.

**8:50** · NetBIOS is the Network Basic Input Output System.

**8:53** · This uses UDP port 137 as a name service function so that it can find devices on your network by the name and uses TCP port 139 to set up a session and transfer data between devices.

**9:06** · On most modern versions of Windows, NetBIOS isn't used.

**9:09** · Devices can communicate directly between each other using TCP/IP.

**9:13** · In those cases, it would use a direct SMB connection using TCP port 445.

**9:19** · This allows us to have a direct SMB communication between two devices by using only TCP/IP.

**9:26** · If you plan on doing any work as a network administrator, you'll become very familiar with SNMP, or the Simple Network Management Protocol.

### SNMP - Simple Network Management Protocol

**9:34** · SNMP allows a network management device to query these infrastructure devices for performance details and receive those metrics in return.

**9:42** · This uses UDP port 161 to perform these queries.

**9:46** · You can also configure the infrastructure device to monitor for certain metrics.

**9:50** · And if it exceeds any of those metrics, it can send an alert to the management station.

**9:55** · We refer to these alerts as traps, and the traps use UDP port 162.

**10:01** · If you're configuring SNMP on a device, it will ask you if you're using version 1, version 2, or version 3.

**10:07** · Version 1 was obviously the original SNMP version.

**10:11** · It sends structured information across the network but all of this information was sent in the clear, or in a non-encrypted form.

**10:18** · We introduced a newer version of SNMP with SNMP version 2, which allowed us to do bulk transfers of information, but still all of that information was being sent in a non-encrypted form.

**10:30** · To be able to include additional security with SNMP, you need to use SNMP v3.

**10:35** · This includes encryption that allows us to have message integrity, authentication, and encryption of all of the SNMP data.

**10:44** · We use directories extensively on our modern networks, and one very common protocol to use to query these directories is LDAP.

**10:52** · LDAP is the Lightweight Directory Access Protocol, and it commonly uses TCP port 389.

**10:58** · There are many implementations of LDAP, but one of the most popular is Microsoft Active Directory, which allows you to query that Active Directory server using the LDAP protocol.

**11:10** · If you've ever worked in a support role or on a help desk, then you've probably performed some type of remote access to someone's desktop.

### RDP - Remote Desktop Protocol

**11:18** · One very popular protocol to provide this remote communication is RDP, or the Remote Desktop Protocol.

**11:24** · This is the standard protocol used by Windows for the remote sharing, and it commonly uses TCP port 3389.

**11:32** · These remote desktop services are available in many different editions of Windows.

**11:37** · And if you're using Windows today, then you probably have built into the operating system the ability to connect to or receive a remote desktop session.

**11:46** · RDP can be used to take over and control an entire system, or just to run a single application from that server.

**11:53** · Although you'll find servers running RDP almost exclusively on Windows, there are clients that you can run on almost any operating system.

**12:02** · So if you're running Linux, Mac OS, Android, or any other operating system, there's probably an application you can load that would allow you to connect to a Windows device using the remote desktop protocol.