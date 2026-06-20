# Linux & Bash Cheat Sheet for Cyber Security 🛡️

[![Linux](https://shields.io)](https://linux.org)
[![Debian](https://shields.io)](https://debian.org)
[![Security](https://shields.io)](https://github.com)

A personal, highly organized repository designed to document essential Linux commands, Bash scripting techniques, and networking concepts. Built specifically for Cyber Security studies, penetration testing laboratories, and daily system administration tasks.

---

## 📂 Repository Structure

Below is the roadmap of this repository. Each file contains detailed command usage, practical security examples, and crucial flags.

| File Name | Description (Descrição) | Primary Focus (Foco Principal) |
| :--- | :--- | :--- |
| 📁 [01-navigation-and-files.md](./01-navigation-and-files.md) | File system navigation & manipulation | cd, ls -la, cat, mkdir, rm |
| 📁 [02-system-administration.md](./02-system-administration.md) | Privilege escalation & process management | sudo, chmod, chown, ps aux, id |
| 📁 [03-package-management-debian.md](./03-package-management-debian.md) | Debian-based package control (Kali/Ubuntu) | apt update, apt install -y, dpkg |
| 📁 [04-networking-and-recon.md](./04-networking-and-recon.md) | Network analysis & reconnaissance | ip a, ping, nmap -sV, netstat |
| 📁 [05-bash-scripting-and-automation.md](./05-bash-scripting-and-automation.md) | Output redirection & automation scripts | | (pipes), >, >>, for loops |

---

## 🎯 Golden Rules for my Labs (Regras de Ouro)

1. *Understand Before Executing:* Never run a command using sudo if you do not completely understand what its flags do.
2. *Document Everything:* Every time a new helpful flag is discovered in a CTF or lab, it must be committed to this repository.
3. *Isolate Environments:* Dedicated SSD environments (e.g., Kali Linux) should be strictly used for security testing and education, never for personal credentials.

---

## 🚀 Future Additions (Próximos Passos)
- [ ] Add advanced Docker commands for vulnerability labs.
- [ ] Document essential Wireshark / tshark command-line filters.
- [ ] Build a custom multi-target automated ping/nmap Bash script.

---
Created and maintained as part of my ongoing Cybersecurity & Systems journey.
