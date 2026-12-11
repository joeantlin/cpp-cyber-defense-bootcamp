# Cal Poly Pomona Cyber Defense Bootcamp

**Jul 2026 – Sep 2026** · Extracurricular cyber defense training and competitive team preparation

**Result:** Completed the bootcamp and was selected as one of 9 students from approximately 40 applicants for Cal Poly Pomona's competitive CCDC team.

## About the Bootcamp

The Cal Poly Pomona Cyber Defense Bootcamp is a hands-on blue-team training program run by former members of the school's CCDC team, with the goal of preparing students to try out for that team. It ran as weekly trainings, six in Summer and three in Fall, each with a homework assignment; the documents in this repo are those assignments, which counted toward tryout scores. Rather than focusing on isolated tools, it teaches participants how to operate and defend a complete business environment where critical services must stay secure, functional, and available. The curriculum progresses through networking, Linux security, Windows security, and common enterprise services such as Active Directory, SSH, SMB, web servers, and databases.

## Tryouts

The bootcamp ended in a formal tryout: a live competition in which each participant defended a pre-built business environment against an active red team while keeping scored services available, completing written business injects, and handling live requests from the Orange Team. Selection was based on tryout performance together with bootcamp participation, attendance, and homework completion. The tryout environment itself is confidential, but the team publishes its selection rubric at [cysec.team/tryouts-info](https://cysec.team/tryouts-info/).

## Featured: Fall HW2 – Troubleshooting Tickets

Eight ticket-style issues across a Debian Linux server and a Windows Server domain controller, each documented as **issue → troubleshooting → root cause → fix**. Issues include blocked root SSH, a database bound only to localhost, anonymous FTP, swapped `vim`/`nano` executables, RDP logon rights, an APIPA address breaking connectivity, misconfigured firewall rules, and a missing DNS record.

📄 [fall-hw-2.pdf](fall/fall-hw-2.pdf)

## Progression

I completed the Summer assignments first, then the Fall assignments. Several topics come back in Fall with more depth.

| Skill | Summer | Fall |
|---|---|---|
| Networking & NAT | HW3: static IPs and 1:1 NAT, plus one Windows ICMP rule | HW1: same NAT setup, plus stateful iptables with default-deny on Debian, RDP blocked over TCP and UDP, and each rule tested |
| Web & database | HW4: Apache and MariaDB on one machine, with a PHP page | HW2: fixed a database that only listened locally and limited access to the Windows host's IP · HW3: WordPress on Windows with its database on a separate Linux server |
| Active Directory & file sharing | HW5: built a domain, added users, set up an SMB share | HW3: joined Linux to the domain and limited SSH, RDP, FTP, and SMB to one domain user |
| Documentation | Step-by-step reports of what I did | HW2: ticket format (issue → troubleshooting → root cause → fix) · HW3: a guide someone else could follow |

## Assignments

### Summer Phase

| # | Assignment | Focus | Key Tools | Document |
|---|---|---|---|---|
| 01 | HW3 – pfSense & 1:1 NAT | Router WAN setup, virtual IPs, 1:1 NAT, static addressing, Windows ICMP rule | pfSense, Debian, Windows | [PDF](summer/sum-hw-3.pdf) |
| 02 | HW4 – Apache, MariaDB & PHP | Linux users and iptables questions, Apache web server, MariaDB database, PHP page displaying database data | Apache2, MariaDB, PHP, Git, awk | [PDF](summer/sum-hw-4.pdf) |
| 03 | HW5 – Active Directory & SMB | AD, Group Policy, LDAP, and Kerberos questions, AD DS install, domain users, SMB share accessed from Linux | Windows Server, AD DS, PowerShell, smbclient | [PDF](summer/sum-hw-5.pdf) |

### Fall Phase

| # | Assignment | Focus | Key Tools | Document |
|---|---|---|---|---|
| 04 | HW1 – NAT & Host Firewalls | 1:1 NAT, stateful iptables with implicit deny, SSH block on Debian, RDP block on Windows, firewall testing | pfSense, iptables, Windows Defender Firewall, netcat | [PDF](fall/fall-hw-1.pdf) |
| 05 | HW2 – Troubleshooting Tickets | Eight Linux and Windows issues documented from symptom to root cause to fix | sshd, MariaDB, vsftpd, secpol.msc, DNS Manager | [PDF](fall/fall-hw-2.pdf) |
| 06 | HW3 – AD, Remote Access & Services | Linux domain join, SSH/RDP limited to one user, FTP and SMB shares, remote MariaDB, WordPress on XAMPP, service hardening question | realmd, sssd, xfreerdp, vsftpd, IIS, MariaDB, XAMPP | [PDF](fall/fall-hw-3.pdf) |

## Injects

Injects are timed business tasks: a scenario coworker or executive sends a request, and the response has to be written up professionally in 30 minutes or less. These four are from the bootcamp, written for audiences ranging from engineers to a non-technical CEO.

| # | Request | Audience | Document |
|---|---|---|---|
| 01 | Diagnose failing RDP to a new server | Senior Network Engineer | [PDF](injects/inject-01.pdf) |
| 02 | List of phishing warning signs for a conference talk | CEO (non-technical) | [PDF](injects/inject-02.pdf) |
| 03 | Report on how CCDC works and team roles | CISO | [PDF](injects/inject-03.pdf) |
| 04 | Beginner guide to Windows Defender Firewall and iptables | IT Manager → new intern | [PDF](injects/inject-04.pdf) |

### What I'd Do Differently

- **Inject 01:** The prompt asked me to document what I did, but my response was a narrative only. Next time I'd include the commands, screenshots, and the name of the firewall rule that was disabled, the way I documented tickets in Fall HW2.
- **Inject 02:** I'd group the warning signs by sender, message content, and links or attachments so they're easier to present, and add suspicious attachments to the list.
- **Inject 03:** At the time I picked the Linux Web role because of my web development background. Since joining the team I've worked mainly on networking and firewalls.
- **Inject 04:** The guide shows the commands but doesn't explain inbound vs. outbound or block vs. allow, and it doesn't mention that iptables rules are lost on reboot unless saved with netfilter-persistent. A new intern would need both.

## Skills Demonstrated

| Area | What I Did | Evidence |
|---|---|---|
| Networking & NAT | Configured static IPv4 addressing, default gateways, DNS settings, pfSense WAN settings, and 1:1 NAT; verified routes and connectivity with ping, ip route, ipconfig, and PowerShell | [01](summer/sum-hw-3.pdf), [04](fall/fall-hw-1.pdf) |
| Firewalls | Applied stateful, loopback, and implicit-deny iptables rules on Debian; restricted RDP over TCP and UDP in Windows Defender Firewall; validated with Test-NetConnection, netcat, and rule counters | [04](fall/fall-hw-1.pdf), [06](fall/fall-hw-3.pdf) |
| Linux administration | Managed users, groups, and sudo privileges; wrote an awk command to filter /etc/passwd by UID and export user accounts | [02](summer/sum-hw-4.pdf) |
| Windows Server & Active Directory | Installed AD DS, managed domain users and policies, joined Linux to the domain, and limited remote access to a single domain user | [03](summer/sum-hw-5.pdf), [06](fall/fall-hw-3.pdf) |
| Web & database services | Deployed Apache2 from a Git repo, built MariaDB databases, connected Apache, PHP, and MariaDB, and hosted WordPress against a remote database | [02](summer/sum-hw-4.pdf), [06](fall/fall-hw-3.pdf) |
| File sharing | Configured SMB and FTP shares and tested least-privilege access from Linux and Windows | [03](summer/sum-hw-5.pdf), [06](fall/fall-hw-3.pdf) |
| Troubleshooting & documentation | Diagnosed and resolved Linux and Windows service issues; documented work with commands, screenshots, configuration details, and verification tests | [05](fall/fall-hw-2.pdf) |
| Business communication | Wrote timed responses for technical and non-technical audiences: a troubleshooting summary, a phishing awareness list, a team roles report, and a beginner firewall guide | [I-01](injects/inject-01.pdf), [I-02](injects/inject-02.pdf), [I-03](injects/inject-03.pdf), [I-04](injects/inject-04.pdf) |

## Lab Environment

Each lab ran on a pre-built pod cloned for that assignment, with the virtual machines and operating systems already installed. My work started at configuration: networking, firewalls, services, users, and access control.

All IP addresses in these documents are private addresses in an isolated lab environment. Credentials are replaced with placeholders.
