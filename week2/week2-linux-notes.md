# Week 2: The Linux Command Line

- **Date:** 26 December 2026
- **Environment:** Kali Linux 2026.2 in VirtualBox

## Commands I can now use
| Command | What it does |
| --- | --- |
| `pwd`, `ls`, `cd` | Find my way around the folder tree |
| `mkdir`, `cp`, `mv`, `rm` | Create, copy, move and delete |
| `grep`, `sort`, `uniq -c`, `wc -l` | Search and count lines in logs |
| `chmod`, `sudo` | Change permissions and act as root |
| `ps`, `kill`, `systemctl`, `ss`, `journalctl` | Check processes, services, ports and logs |

## Investigation: SSH brute force in a sample log
- **Failed logins:** 9
- **Main attacking IP:** 203.0.113.45 (7 attempts, trying the usernames root, admin, test and kali)
- **Did it get in?** Yes: `Accepted password for kali from 203.0.113.45` at 08:19:31
- **What it did next:** 34 seconds later, it used `sudo` to read `/etc/shadow`, the file that stores password hashes

A second IP, 198.51.100.23, failed twice. The successful login from 192.168.1.20 came from inside the local network, so it was probably the real user.

The outside IP addresses (203.0.113.x and 198.51.100.x) belong to ranges reserved for examples, so this sample is safe to publish.

![Log investigation](log-investigation.png)

## Evidence of my own failed SSH logins
I switched on SSH in Kali, failed three logins on purpose, and found them with `journalctl`: three `Failed password for kali from ::1` lines, all from the same SSH session. Then I switched SSH off again, since every listening service is an open door.

![My failed SSH logins](ssh-failed-logins.png)

## OverTheWire Bandit
Reached level 3. Biggest lesson: odd file names, like one called `-` or one full of spaces, trip up commands unless I use a path (`./`) or quotes.

## What I learned
- Logs tell a story: `grep` and pipes turned 13 lines into a clear timeline of a break-in.
- Permissions protect secrets: only root can read `/etc/shadow`, which is exactly what the attacker went after.
- Every listening service is an open door: start only what you need, and stop it afterwards.
