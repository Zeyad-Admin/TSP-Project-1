# TSP Project 1 — Mail Server Environment

## Project Evaluation Checklist

| Task | Completed |
|---|---|
| **Create The Environment** (pfSense NAT Router/Gateway) | complete |
| **Install and Configure Postfix** | complete |
| **Configure POP/IMAP** | complete |
| **Configure Webmail** | complete |

---

## Table of Contents

1. [Network Overview](#network-overview)
2. [Activity 1 — Create the Environment](#activity-1--create-the-environment)
3. [Activity 2 — Install and Configure Postfix](#activity-2--install-and-configure-postfix)
4. [Activity 3 — Configure POP/IMAP](#activity-3--configure-popimap)
5. [Activity 4 — Configure Webmail](#activity-4--configure-webmail)
6. [Questions & Answers](#questions--answers)
7. [Configuration Files](#configuration-files)
8. [Troubleshooting](#troubleshooting)

---

## Network Overview

### Full Network Topology

![Full Network Topology](screenshots/full-network-topology.png)

### Mail Flow Diagram

![Mail Flow Diagram](screenshots/mail-flow.png)

### VirtualBox VM Layout

![VirtualBox Layout](screenshots/virtualbox-layout.png)

### Network Addressing

| Device | Hostname | IP Address | Role |
|---|---|---|---|
| pfSense Router | gateway.tsp | WAN: DHCP / LAN: 192.168.10.1 | NAT Gateway, DHCP, DNS |
| Mail Server 1 | mail.alpha.tsp | 192.168.10.10 | Postfix, Dovecot, Apache, SquirrelMail |
| Mail Server 2 | mail.bravo.tsp | 192.168.10.20 | Postfix, Dovecot, Apache, SquirrelMail |

### Services & Ports

| Service | Port | Protocol | Purpose |
|---|---|---|---|
| SMTP (Postfix) | 25 | TCP | Send/receive email between servers |
| IMAP (Dovecot) | 143 | TCP | Retrieve mail — keeps mail on server |
| POP3 (Dovecot) | 110 | TCP | Retrieve mail — downloads to client |
| HTTP (Apache) | 80 | TCP | SquirrelMail webmail access |
| DNS (pfSense) | 53 | UDP/TCP | Name resolution & MX records |
| DHCP (pfSense) | 67/68 | UDP | Automatic IP assignment |

---

## Activity 1 — Create the Environment

### Objective
Set up a pfSense router as the gateway, DHCP server, and DNS resolver. Install a CentOS virtual machine that can communicate across the network and reach the internet.

### Step 1: VirtualBox Configuration

1. Download and install VirtualBox on Windows host
2. Create a **NAT Network** or **Internal Network** in VirtualBox
3. **Disable VirtualBox DHCP** — pfSense will handle DHCP
   - Go to: File > Preferences > Network > NAT Networks > Edit
   - Uncheck "Supports DHCP"

### Step 2: Install pfSense

1. Download pfSense ISO from https://www.pfsense.org/download/
2. Create a new VM:
   - Type: BSD, FreeBSD 64-bit
   - RAM: 1024 MB
   - Disk: 8 GB
   - **NIC 1**: Bridged Adapter (WAN — connects to school network)
   - **NIC 2**: Internal Network (LAN — connects to CentOS VMs)
3. Install pfSense using default options
4. After install, configure interfaces:
   - WAN: `em0` — DHCP (gets IP from school network)
   - LAN: `em1` — Static IP: `192.168.10.1/24`

### Step 3: Configure pfSense Services

**DHCP Server** (Services > DHCP Server > LAN):
- Enable DHCP
- Range: `192.168.10.100` to `192.168.10.200`
- DNS Server: `192.168.10.1`
- Gateway: `192.168.10.1`

**DNS Resolver** (Services > DNS Resolver):
- Enable DNS Resolver
- Check: "Register DHCP leases in the DNS Resolver"
- Under General Settings > Display Custom Options, add MX records:

```
local-data: "alpha.tsp. IN MX 10 mail.alpha.tsp."
local-data: "bravo.tsp. IN MX 10 mail.bravo.tsp."
```

**Apply changes and reboot pfSense.**

### pfSense Services Overview

![pfSense Services](screenshots/pfsense-services.png)

### Step 4: Install CentOS (Mail Server 1)

1. Download CentOS 7 x86_64 ISO
2. Create a new VM:
   - Type: Linux, Red Hat 64-bit
   - RAM: 2048 MB
   - Disk: 20 GB
   - NIC: Internal Network (same as pfSense LAN)
3. Install CentOS — choose **Server with GUI**
4. After install, run updates:

```bash
yum update -y
reboot
```

### Step 5: Disable SELinux and Firewall on CentOS

**Disable SELinux:**
```bash
vi /etc/selinux/config
```
Change:
```
SELINUX=enforcing
```
To:
```
SELINUX=disabled
```
**Reboot after editing this file:**
```bash
reboot
```

**Disable Firewall:**
```bash
systemctl stop firewalld
systemctl disable firewalld
```

### Step 6: Verify Connectivity

```bash
# Check IP address
ip addr show

# Ping the gateway
ping 192.168.10.1

# Ping the internet
ping google.ca

# Check DNS resolution
nslookup google.ca
```

---

## Activity 2 — Install and Configure Postfix

### Objective
Install and configure Postfix on both CentOS mail servers. Each server must send mail to a Maildir directory for at least one local user.

### Step 1: Clone CentOS VM for Server 2

1. Clone the first CentOS VM in VirtualBox (full clone)
2. Change the hostname on the second server:

```bash
hostnamectl set-hostname mail.bravo.tsp
```

### Step 2: Install Postfix (Both Servers)

```bash
yum install postfix mailx -y
```

### Step 3: Install Telnet Client

```bash
yum install telnet -y
```

### Step 4: Create Test Users (Both Servers)

```bash
# Server 1
useradd testuser1
passwd testuser1

# Server 2
useradd testuser2
passwd testuser2
```

### Step 5: Configure Postfix — Server 1 (mail.alpha.tsp)

Edit `/etc/postfix/main.cf`:

```bash
vi /etc/postfix/main.cf
```

Key parameters:
```
myhostname = mail.alpha.tsp
mydomain = alpha.tsp
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
inet_interfaces = all
mynetworks = 192.168.10.0/24, 127.0.0.0/8
home_mailbox = Maildir/
```

### Step 6: Configure Postfix — Server 2 (mail.bravo.tsp)

Edit `/etc/postfix/main.cf`:

```
myhostname = mail.bravo.tsp
mydomain = bravo.tsp
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
inet_interfaces = all
mynetworks = 192.168.10.0/24, 127.0.0.0/8
home_mailbox = Maildir/
```

### Step 7: Enable and Start Postfix

```bash
# Enable on runlevels 2, 3, and 5
chkconfig postfix on

# Start Postfix
systemctl start postfix
systemctl enable postfix

# Verify status
systemctl status postfix
```

### Step 8: Test Mail Delivery

**Send local mail using `mail` command:**
```bash
echo "Test message body" | mail -s "Test Subject" testuser1
```

**Check Maildir for delivery:**
```bash
ls /home/testuser1/Maildir/new/
```

**Send mail between servers using telnet:**
```bash
telnet mail.bravo.tsp 25
EHLO mail.alpha.tsp
MAIL FROM:<testuser1@alpha.tsp>
RCPT TO:<testuser2@bravo.tsp>
DATA
Subject: Test from Server 1
This is a test email from alpha.tsp to bravo.tsp.
.
QUIT
```

**Verify delivery on Server 2:**
```bash
ls /home/testuser2/Maildir/new/
cat /home/testuser2/Maildir/new/*
```

### Postfix Internal Architecture

![Postfix Architecture](screenshots/postfix-architecture.png)

### Postfix Management Commands

```bash
# Start / Stop / Restart / Reload
systemctl start postfix
systemctl stop postfix
systemctl restart postfix
systemctl reload postfix

# Check mail queue
mailq

# Flush mail queue
postfix flush

# View Postfix configuration
postconf -n
```

---

## Activity 3 — Configure POP/IMAP

### Objective
Install and configure Dovecot for POP3 and IMAP access on both mail servers. Configure a mail client (MUA) to retrieve mail.

### Step 1: Install Dovecot (Both Servers)

```bash
yum install dovecot -y
```

### Step 2: Configure Dovecot

**Enable protocols** — Edit `/etc/dovecot/dovecot.conf`:
```bash
vi /etc/dovecot/dovecot.conf
```
```
protocols = imap pop3
listen = *
```

**Set mail location** — Edit `/etc/dovecot/conf.d/10-mail.conf`:
```
mail_location = maildir:~/Maildir
```

**Disable plaintext auth restriction (for lab)** — Edit `/etc/dovecot/conf.d/10-auth.conf`:
```
disable_plaintext_auth = no
auth_mechanisms = plain login
```

**Disable SSL (for lab)** — Edit `/etc/dovecot/conf.d/10-ssl.conf`:
```
ssl = no
```

### Step 3: Start and Enable Dovecot

```bash
systemctl start dovecot
systemctl enable dovecot
systemctl status dovecot
```

### Step 4: Test IMAP First

**Using telnet to test IMAP (port 143):**
```bash
telnet mail.alpha.tsp 143
a1 LOGIN testuser1 <password>
a2 SELECT INBOX
a3 FETCH 1 BODY[]
a4 LOGOUT
```

### Step 5: Test POP3 Second

**Using telnet to test POP3 (port 110):**
```bash
telnet mail.alpha.tsp 110
USER testuser1
PASS <password>
LIST
RETR 1
QUIT
```

### Dovecot POP/IMAP Architecture

![Dovecot POP/IMAP](screenshots/dovecot-pop-imap.png)

### Step 6: Configure Mail Client (MUA)

Configure Thunderbird or another mail client:

| Setting | Value |
|---|---|
| Incoming Server (IMAP) | mail.alpha.tsp, Port 143, No SSL |
| Incoming Server (POP3) | mail.alpha.tsp, Port 110, No SSL |
| Outgoing Server (SMTP) | mail.alpha.tsp, Port 25, No SSL |
| Username | testuser1 |
| Authentication | Normal Password |

**Test:** Send mail from the client and verify it arrives in the recipient's mailbox.

---

## Activity 4 — Configure Webmail

### Objective
Install Apache and SquirrelMail to provide webmail access on both servers.

### Step 1: Install Apache (Both Servers)

```bash
yum install httpd -y
systemctl start httpd
systemctl enable httpd
```

### Step 2: Install SquirrelMail

SquirrelMail is available from the EPEL repository:

```bash
yum install epel-release -y
yum install squirrelmail -y
```

### Step 3: Configure SquirrelMail

Run the configuration script:
```bash
/usr/share/squirrelmail/config/conf.pl
```

Key settings to configure:
1. **Organization Preferences** — Set organization name
2. **Server Settings:**
   - Domain: `alpha.tsp` (or `bravo.tsp` on Server 2)
   - IMAP Server: `localhost`
   - IMAP Port: `143`
   - SMTP Server: `localhost`
   - SMTP Port: `25`
3. Save and exit

### Step 4: Configure Apache for SquirrelMail

Check/edit the Apache config:
```bash
vi /etc/httpd/conf.d/squirrelmail.conf
```

Ensure access is allowed:
```apache
Alias /webmail /usr/share/squirrelmail

<Directory /usr/share/squirrelmail>
    Options Indexes FollowSymLinks
    AllowOverride All
    DirectoryIndex index.php
    Require all granted
</Directory>
```

Restart Apache:
```bash
systemctl restart httpd
```

### Webmail Architecture

![Webmail Architecture](screenshots/webmail-architecture.png)

### Step 5: Access Webmail

Open a browser on the CentOS GUI and navigate to:
```
http://localhost/webmail
```
Or from another machine:
```
http://192.168.10.10/webmail
http://192.168.10.20/webmail
```

Login with `testuser1` / `testuser2` credentials.

### Step 6: Test Send/Receive

1. Log into SquirrelMail on Server 1 as `testuser1`
2. Compose an email to `testuser2@bravo.tsp`
3. Log into SquirrelMail on Server 2 as `testuser2`
4. Verify the email was received
5. Reply back to `testuser1@alpha.tsp`
6. Verify the reply on Server 1

---

## Questions & Answers

### Activity 1 — Create the Environment

**1. Which DNS server resolves the names for your private network?**
The pfSense router at 192.168.10.1 acts as the DNS resolver for the private network. It runs Unbound DNS Resolver, which handles local name resolution (including MX records for alpha.tsp and bravo.tsp) and forwards external queries to upstream DNS servers.

**2. What is the address of the router that passes traffic directly to the school network?**
The pfSense WAN interface, which receives its IP via DHCP from the school network. The LAN-side gateway is 192.168.10.1.

**3. What is the MAC address of the machine the CentOS box is communicating with?**
This can be found using the `arp` command:
```bash
arp -a
```
The MAC address of the pfSense LAN interface will be listed as the gateway (192.168.10.1).

**4. When you edited the SELinux config file, what did you change?**
Changed `SELINUX=enforcing` to `SELINUX=disabled` in `/etc/selinux/config`. This disables SELinux mandatory access controls, which can interfere with mail services during initial configuration.

**5. How did you disable the firewall on CentOS?**
```bash
systemctl stop firewalld
systemctl disable firewalld
```
This stops the firewall immediately and prevents it from starting on boot.

**6. Did you document what went right and what went wrong?**
Yes. Key issues encountered and resolved include: ensuring VirtualBox DHCP was disabled so pfSense could serve as the sole DHCP server, verifying MX records were properly configured in the DNS Resolver custom options, and confirming network connectivity before proceeding with mail server configuration.

**7. Could you rebuild this setup from your notes?**
Yes. This documentation contains all configuration steps, files, and commands needed to rebuild the entire environment from scratch.

---

### Activity 2 — Install and Configure Postfix

**1. What is an open relay? When might you use one?**
An open relay is a mail server that allows anyone on the internet to send email through it, regardless of whether the sender or recipient is a local user. Open relays are exploited by spammers. You might use one in a controlled internal lab environment for testing, but never in production. Postfix prevents this by default through the `mynetworks` and `relay_domains` parameters.

**2. What is a runlevel?**
A runlevel defines the state of the machine and which services are running. In CentOS/RHEL:
- Runlevel 0: Halt/Shutdown
- Runlevel 1: Single-user mode
- Runlevel 2: Multi-user without networking
- Runlevel 3: Multi-user with networking (no GUI)
- Runlevel 5: Multi-user with networking and GUI
- Runlevel 6: Reboot

**3. How do you add users to the system?**
```bash
useradd username
passwd username
```
The `useradd` command creates the user account and home directory. The `passwd` command sets the user's password.

**4. Were you able to use your hostname to telnet to your local machine? Why or why not?**
Yes, after configuring the pfSense DNS Resolver with the proper host records and enabling "Register DHCP leases in the DNS Resolver." The DNS resolver maps `mail.alpha.tsp` to `192.168.10.10`, allowing telnet to resolve the hostname correctly.

**5. What is the difference between mbox and maildir?**
- **mbox**: Stores all messages for a user in a single file (e.g., `/var/spool/mail/username`). Simple but prone to corruption and locking issues with concurrent access.
- **Maildir**: Stores each message as an individual file in a directory structure (`~/Maildir/new/`, `~/Maildir/cur/`, `~/Maildir/tmp/`). More reliable, no locking issues, and better for IMAP access. We use Maildir in this project (`home_mailbox = Maildir/`).

---

### Activity 3 — Configure POP/IMAP

**1a. List the SMTP process steps in your own words.**
1. The sending MUA (mail client) connects to the local Postfix server on port 25
2. The client sends EHLO to identify itself
3. MAIL FROM specifies the sender address
4. RCPT TO specifies the recipient address
5. Postfix queries the DNS resolver for the MX record of the recipient's domain
6. The DNS resolver returns the MX record pointing to the destination mail server
7. Postfix opens an SMTP connection to the destination server on port 25
8. The message is transferred and the destination Postfix delivers it to the user's Maildir
9. Both servers log the transaction

**1b. Were you able to reconstruct the message?**
Yes. Using Wireshark to capture traffic on port 25, the SMTP conversation is visible in plaintext, including the EHLO, MAIL FROM, RCPT TO, DATA, and the full message body. The entire email can be reconstructed from the packet capture.

**2. How did you confirm messages were being delivered to a maildir instead of an mbox?**
By checking for the Maildir directory structure in the user's home directory:
```bash
ls -la /home/testuser1/Maildir/
```
The presence of `new/`, `cur/`, and `tmp/` subdirectories confirms Maildir format. New unread messages appear as individual files in the `new/` directory.

**3. Check your user's maildir before reading mail, and then after it has been read. What happens?**
Before reading: Messages are stored in `~/Maildir/new/`
After reading: Messages are moved from `~/Maildir/new/` to `~/Maildir/cur/`
This is how Maildir tracks read/unread status — the `new` directory holds unread mail, and `cur` holds mail that has been accessed.

**4. What is SASL?**
SASL (Simple Authentication and Security Layer) is a framework for adding authentication support to connection-based protocols. In the context of Postfix, SASL allows SMTP clients to authenticate before sending mail, preventing unauthorized relay. Postfix can use Dovecot SASL or Cyrus SASL for this purpose.

**5. Is your method of authentication secure? How do you know?**
No, in this lab environment authentication is not secure. We are using plaintext authentication (`auth_mechanisms = plain login`) without SSL/TLS encryption. Credentials are sent in cleartext and can be captured with Wireshark. In production, you would enable SSL/TLS (`ssl = required`) and use certificates to encrypt the connection.

**6. What are the fundamental differences between POP and IMAP?**
| Feature | POP3 | IMAP |
|---|---|---|
| Mail Storage | Downloads to client, removes from server | Keeps mail on server |
| Multiple Devices | Not ideal — mail only on one device | Syncs across all devices |
| Bandwidth | Lower (downloads once) | Higher (syncs continuously) |
| Offline Access | Full access after download | Limited without cache |
| Server Storage | Minimal | Requires more server space |
| Port | 110 (995 with SSL) | 143 (993 with SSL) |

**7. What is yum?**
Yum (Yellowdog Updater, Modified) is the package manager for CentOS/RHEL systems. It handles installing, updating, and removing software packages along with their dependencies. It uses RPM packages from configured repositories. Example: `yum install postfix -y` installs Postfix and all its dependencies automatically.

---

### Activity 4 — Configure Webmail

**1. Where is your mailbox stored when using a web client to retrieve mail?**
The mailbox is stored on the server in the user's Maildir directory (`/home/username/Maildir/`). SquirrelMail connects to Dovecot via IMAP (port 143) to access the mail. The web client does not store mail locally — it reads directly from the server through IMAP, similar to how a desktop IMAP client works.

**2. How did you enable HTTP access to webmail?**
By installing Apache (`httpd`) and configuring the SquirrelMail alias in `/etc/httpd/conf.d/squirrelmail.conf`. The configuration creates an alias mapping `/webmail` to the SquirrelMail installation directory at `/usr/share/squirrelmail`, and sets the appropriate directory permissions with `Require all granted` to allow access.

---

## Configuration Files

All configuration files are located in the `configs/` directory:

| File | Description |
|---|---|
| `main.cf-server1` | Postfix config for mail.alpha.tsp |
| `main.cf-server2` | Postfix config for mail.bravo.tsp |
| `dovecot.conf` | Dovecot IMAP/POP3 configuration |
| `squirrelmail.conf` | Apache config for SquirrelMail |
| `pfsense-dns-custom-options.txt` | pfSense DNS Resolver MX records |

---

## Troubleshooting

### Common Issues & Solutions

| Issue | Solution |
|---|---|
| CentOS can't get IP | Verify pfSense DHCP is enabled, VirtualBox DHCP is disabled |
| Can't ping google.ca | Check pfSense WAN has IP, verify NAT is working |
| DNS not resolving local names | Enable "Register DHCP leases in DNS Resolver" in pfSense |
| Mail not delivered between servers | Check MX records in pfSense, verify Postfix is running on both |
| Dovecot login fails | Check `disable_plaintext_auth = no` and `ssl = no` for lab |
| SquirrelMail shows blank page | Check Apache error log: `tail -f /var/log/httpd/error_log` |
| Maildir not created | Send a test mail first — Maildir is created on first delivery |

### Useful Diagnostic Commands

```bash
# Check service status
systemctl status postfix
systemctl status dovecot
systemctl status httpd

# View mail logs
tail -f /var/log/maillog

# Check Postfix config
postconf -n

# Test DNS resolution
nslookup alpha.tsp 192.168.10.1
nslookup -type=MX alpha.tsp 192.168.10.1

# Test SMTP connectivity
telnet mail.bravo.tsp 25

# Test IMAP connectivity
telnet mail.alpha.tsp 143

# Check open ports
netstat -tlnp
```
