# 🎫 osTicket IT Help Desk Home Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?logo=ubuntu&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2.4-D22128?logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.8-003545?logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?logo=php&logoColor=white)
![osTicket](https://img.shields.io/badge/osTicket-1.18.5-F7941D)

I built a small IT help desk from scratch on an Ubuntu server and then used it the way a real support team would. I set up the server, installed osTicket, configured departments, help topics and SLAs, worked through sample tickets, and wrote knowledgebase articles based on the problems I solved.

> **Note:** The users and tickets in this lab are made up, but I handled each one like a real request: triage, reply to the user, write internal notes, and close it out.

---

## 📑 Contents
1. [Environment](#-environment)
2. [Server Setup](#1-server-setup-lamp-stack)
3. [Database](#2-database)
4. [osTicket Install and Lockdown](#3-osticket-install-and-lockdown)
5. [Help Desk Configuration](#4-help-desk-configuration)
6. [Working Tickets](#5-working-tickets)
7. [Knowledgebase](#6-knowledgebase)
8. [Problems I Ran Into](#-problems-i-ran-into)
9. [What I Learned](#-what-i-learned)

---

## 🖥 Environment

| Part | What I used |
|---|---|
| Host | MacBook (Apple M1) running UTM |
| Server OS | Ubuntu 26.04 LTS (ARM64) virtual machine |
| Web server | Apache 2 |
| Database | MariaDB 11.8 |
| Language | PHP 8.4 (from the Sury repository) |
| Help desk software | osTicket v1.18.5 |

---

## 1. Server Setup (LAMP stack)

- Installed Apache, MariaDB and PHP 8.4 on Ubuntu Server
- Checked that services were running with `systemctl status apache2`
- Tested the web server with the Apache default page

<p align="center"><img src="images/01-apache-it-works.png" width="700"></p>

Ubuntu 26.04 comes with PHP 8.5, but osTicket only supports PHP 8.2 to 8.4. I added the Sury PHP repository, checked its signing key fingerprint, and installed PHP 8.4:

<p align="center"><img src="images/02-php-version.png" width="700"></p>

---

## 2. Database

- Ran `mariadb-secure-installation`
- Created a separate `osticket` database
- Created an `osticketuser` account that only has access to that one database (least privilege)

```sql
CREATE DATABASE osticket;
CREATE USER 'osticketuser'@'localhost' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON osticket.* TO 'osticketuser'@'localhost';
FLUSH PRIVILEGES;
```

<p align="center"><img src="images/03-database.png" width="550"></p>

---

## 3. osTicket Install and Lockdown

- Downloaded the latest osTicket release and placed it in `/var/www/html/osticket`
- Ran the web installer after all prerequisite checks passed

<p align="center"><img src="images/04-prerequisites.png" width="700"></p>

After the install finished, I locked the server back down:

```bash
# Make the config file (which holds the database password) read-only
sudo chmod 0644 /var/www/html/osticket/include/ost-config.php

# Remove the installer so nobody can run setup again
sudo rm -rf /var/www/html/osticket/setup
```

<p align="center"><img src="images/05-install-complete.png" width="700"></p>

---

## 4. Help Desk Configuration

### Departments and agent access
I set up three departments and gave my agent account access to each one:
- **IT Support**: computers, software, printers
- **Network & Infrastructure**: Wi-Fi, internet, VPN
- **Accounts & Access**: passwords, lockouts, new user accounts

<p align="center"><img src="images/07-department-access.png" width="700"></p>

### Help topics and SLAs
Each help topic automatically sends the ticket to the right department, sets the priority, and applies an SLA (response deadline).

| Help topic | Department | Priority | SLA |
|---|---|---|---|
| Password Reset / Locked Account | Accounts & Access | 🔴 High | Urgent - 4 Hours |
| Wi-Fi / Internet Problem | Network & Infrastructure | 🔴 High | Urgent - 4 Hours |
| New Employee Account | Accounts & Access | 🟡 Normal | Standard - 24 Hours |
| VPN Access | Network & Infrastructure | 🟡 Normal | Standard - 24 Hours |
| Computer / Software Problem | IT Support | 🟡 Normal | Standard - 24 Hours |
| Printer Problem | IT Support | 🟢 Low | Low - 72 Hours |

<p align="center"><img src="images/08-help-topics.png" width="700"></p>

The SLAs count **business hours** (Mon to Fri, 8 AM to 5 PM), not 24/7, which is how most real help desks work.

<p align="center"><img src="images/09-sla-plans.png" width="700"></p>

I also disabled old default topics that were routing tickets to a department no one was watching.

---

## 5. Working Tickets

I submitted tickets as different employees through the user portal, checked that they were routed correctly, and then worked them as IT staff.

### Testing the automation
All tickets came in with the right priority, with the most urgent ones at the top of the queue:

<p align="center"><img src="images/10-open-tickets.png" width="700"></p>

### Triage
I sorted the queue by **impact**, not just the order tickets arrived:

1. **Sales floor has no internet**: about 15 people couldn't work, so I escalated it from High to **Emergency**
2. Locked out after password change: one person completely blocked
3. Wi-Fi drops in one room: one person, partly working
4. New hire starting Monday: has a deadline but isn't urgent today
5. VPN error: one person, can still work from the office
6. Printer: annoying, but other printers work

<p align="center"><img src="images/11-outage-escalation.png" width="700"></p>

For each ticket I claimed it, replied to the user, wrote an internal note with what I found and the root cause, and resolved it with a final reply.

| Ticket | Issue | Fix (simulated) |
|---|---|---|
| Sales floor has no internet | Outage, about 15 users | Network switch lost power. Reconnected it and recommended a UPS |
| Locked out after password change | Account lockout | Old password saved on phone. Verified identity, unlocked account |
| Wi-Fi drops in Room 204 | Weak signal | Wired connection as a workaround, requested a new access point |
| New hire starting Monday | Onboarding | Split into tasks, got HR approval for folder access |
| VPN "authentication failed" | Login error | Password had expired, user reset it |
| Printer says paper jam | False jam | Cleaned a dusty sensor and restarted the printer |

### Using tasks for onboarding
I split the new-hire ticket into three tasks (email account, computer login, folder access). osTicket won't let you close a ticket while tasks are still open, which stops a new employee from showing up to missing access:

<p align="center"><img src="images/12-tasks-safeguard.png" width="550"></p>

### All tickets resolved

<p align="center"><img src="images/13-closed-tickets.png" width="700"></p>

---

## 6. Knowledgebase

I turned the tickets most likely to come up again into self-help articles written for regular employees:
- Locked out after changing your password?
- VPN says "authentication failed"?
- Wi-Fi keeps disconnecting?

<p align="center"><img src="images/14-knowledgebase.png" width="700"></p>

---

## 🔧 Problems I Ran Into

| Problem | Cause | Fix |
|---|---|---|
| osTicket might not run on the server | Ubuntu 26.04 ships PHP 8.5, osTicket supports up to 8.4 | Added the Sury repository, verified the key, installed PHP 8.4 |
| Copy and paste stopped working in the VM | Clipboard service restarted during package install | Rebooted the VM |
| "Enter a valid email" on the ticket form | osTicket checks the domain's MX record, and `.local` has none | Turned off domain checking for the lab (would leave it on in production) |
| Internal note wouldn't post | Note body was empty | Read the error and filled in the right field |
| Ticket wouldn't close | Ticket still had 3 open tasks | Closed the tasks first, then resolved the ticket |
| Knowledgebase didn't show for users | Feature was turned off in settings | Enabled it in Admin Panel |
| Due dates looked wrong at first | SLAs count business hours, not 24/7 | Understood the schedule. Weekends don't count |

---

## 📚 What I Learned

- How a LAMP server fits together and how to check each piece
- Why compatibility checks matter before installing software
- Least privilege for database accounts and file permissions
- How routing, priorities and SLAs work together in a ticketing system
- How to triage tickets by impact and keep users updated
- Writing simple how-to articles for non-technical users
