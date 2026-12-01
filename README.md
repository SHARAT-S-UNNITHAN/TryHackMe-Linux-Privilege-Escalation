
<div align="center">

# LINUX PRIVILEGE ESCALATION

### TryHackMe | Hands-on Security Learning

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00D9FF&center=true&vCenter=true&width=650&lines=Enumerate+%E2%86%92+Identify+%E2%86%92+Exploit;Understanding+Linux+Privilege+Escalation;From+Low-Privilege+User+to+Root" alt="Typing SVG" />

<br>

<img src="https://img.shields.io/badge/Platform-TryHackMe-red?style=for-the-badge&logo=tryhackme&logoColor=white" />
<img src="https://img.shields.io/badge/Focus-Linux%20Security-00D9FF?style=for-the-badge&logo=linux&logoColor=white" />
<img src="https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge" />
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />

<br><br>

**A practical walkthrough exploring seven Linux privilege-escalation techniques and a final capstone challenge.**

<br>

[READ THE FULL ARTICLE ON MEDIUM](https://medium.com/@sharatsunnithan3/linux-privilege-escalation-7-techniques-every-security-learner-should-understand-tryhackme-215c8f9bf21c)

</div>

---

## About This Walkthrough

Linux privilege escalation is an essential skill in penetration testing and Linux security.

Obtaining initial access to a Linux machine does not necessarily mean having administrative privileges. Misconfigured permissions, vulnerable software, insecure scheduled tasks, and poorly configured services can create opportunities to move from a standard user account to root.

This repository documents my learning experience with the **TryHackMe Linux Privilege Escalation** room.

The walkthrough covers practical enumeration, vulnerability identification, privilege-escalation techniques, command-line tools, and the reasoning behind each finding.

> **Learning objective:** Understand how Linux privilege boundaries can fail, how to identify potential weaknesses, and how to approach them methodically.

## Attack Path Overview

```text
                  LINUX TARGET
                       |
                       v
               SYSTEM ENUMERATION
                       |
          +------------+-------------+
          |            |             |
          v            v             v
       Kernel         Sudo          SUID
      Exploits    Misconfiguration  Binaries
          |            |             |
          +------------+-------------+
                       |
          +------------+-------------+
          |            |             |
          v            v             v
     Capabilities    Cron Jobs     PATH Hijack
          |            |             |
          +------------+-------------+
                       |
                       v
                 NFS MISCONFIG
                       |
                       v
               CAPSTONE CHALLENGE
                       |
                       v
                  ROOT ACCESS
```

## Techniques Covered

<details>
<summary><strong>01 — Linux Enumeration</strong></summary>

Identify the system, kernel, user privileges, processes, network configuration, and potentially vulnerable files.

**Key commands:**

```bash
hostname
uname -a
cat /etc/issue
id
sudo -l
ps aux
find / -perm -u=s -type f 2>/dev/null
```

</details>

<details>
<summary><strong>02 — Kernel Exploitation</strong></summary>

Investigate an outdated Ubuntu kernel and the historical OverlayFS vulnerability.

- CVE-2015-1328
- Kernel version identification
- SearchSploit
- Exploit verification
- Understanding local privilege escalation

</details>

<details>
<summary><strong>03 — Sudo Misconfiguration</strong></summary>

Explore how excessive sudo permissions can turn legitimate Linux utilities into privilege-escalation paths.

- `sudo -l`
- `find`
- `less`
- `nano`
- GTFOBins

</details>

<details>
<summary><strong>04 — SUID Binary Exploitation</strong></summary>

Discover incorrectly configured SUID executables and understand how privileged file access can expose sensitive information.

- SUID enumeration
- Base64
- `/etc/passwd`
- `/etc/shadow`
- John the Ripper
- Unshadow

</details>

<details>
<summary><strong>05 — Linux Capabilities</strong></summary>

Understand Linux capabilities and how dangerous capability assignments can compromise privilege separation.

- `getcap`
- `CAP_SETUID`
- Vim
- View
- Capability auditing

</details>

<details>
<summary><strong>06 — Cron Job Exploitation</strong></summary>

Investigate scheduled tasks and the risks of privileged scripts that can be modified by unprivileged users.

- `/etc/crontab`
- Script permissions
- Scheduled execution
- Writable scripts

</details>

<details>
<summary><strong>07 — PATH Hijacking</strong></summary>

Understand how environment variables and executable search paths can influence privileged programs.

- PATH enumeration
- Writable directories
- Command resolution
- SUID program behavior

</details>

<details>
<summary><strong>08 — NFS Misconfiguration</strong></summary>

Explore insecure NFS exports and the security implications of `no_root_squash`.

- NFS enumeration
- `showmount`
- `/etc/exports`
- Root squashing
- SUID permissions

</details>

<details>
<summary><strong>09 — Capstone Challenge</strong></summary>

Combine multiple weaknesses into a complete privilege-escalation chain.

**Attack chain:**

```text
Leonard
   |
   v
SUID Base64
   |
   v
Password Hash Extraction
   |
   v
John the Ripper
   |
   v
Missy Account
   |
   v
Sudo Find Misconfiguration
   |
   v
ROOT
```

</details>

---

## Tools & Technologies

<div align="center">

| Tool | Purpose |
|:---|:---|
| <img src="https://cdn.simpleicons.org/linux/FCC624" width="18"/> Linux | Operating system and command-line environment |
| Nmap | Network enumeration |
| SearchSploit | Exploit research |
| GTFOBins | Unix binary security reference |
| John the Ripper | Password hash auditing |
| GCC | C compilation |
| Python | Scripting and file transfer |
| NFS Utilities | Network file-system enumeration |

</div>

## Key Findings & Learning Outcomes

| Area | Security lesson |
|---|---|
| Kernel | Outdated kernels can expose local vulnerabilities |
| Sudo | Excessive permissions can enable privilege escalation |
| SUID | Misconfigured executables can expose privileged operations |
| Capabilities | Granular permissions can still be dangerous |
| Cron | Writable root-executed scripts create serious risks |
| PATH | Untrusted executable paths can affect privileged programs |
| NFS | Insecure export settings can undermine privilege boundaries |

### What I Learned

- Why enumeration should come before exploitation.
- How to recognize common Linux privilege-escalation vectors.
- How SUID and Linux capabilities differ.
- Why writable scripts and directories matter.
- How password hashes can be exposed and audited.
- How multiple small weaknesses can combine into root access.
- Why understanding an exploit is more important than blindly executing it.

---

## Full Walkthrough & Documentation

The complete walkthrough includes command explanations, practical methodology, lab findings, flag references, troubleshooting notes, and additional security context.

<div align="center">

<a href="https://medium.com/@sharatsunnithan3/linux-privilege-escalation-7-techniques-every-security-learner-should-understand-tryhackme-215c8f9bf21c">

<img src="https://img.shields.io/badge/READ%20FULL%20WALKTHROUGH-MEDIUM-000000?style=for-the-badge&logo=medium&logoColor=white" />

</a>

<br><br>

**Learn the weakness. Understand the technique. Know the impact.**

</div>

---

## Author

<div align="center">

### SHARAT S UNNITHAN

*Web Developer | Technology Enthusiast | Cybersecurity Learner*

<a href="https://github.com/SHARAT-S-UNNITHAN">
<img src="https://img.shields.io/badge/GitHub-SHARAT--S--UNNITHAN-181717?style=for-the-badge&logo=github" />
</a>

<a href="https://medium.com/@sharatsunnithan3">
<img src="https://img.shields.io/badge/Medium-Follow%20My%20Articles-000000?style=for-the-badge&logo=medium" />
</a>

<br><br>

**Keep learning. Keep building. Keep exploring.**

</div>

---

## Disclaimer

This repository is intended strictly for educational purposes and authorized cybersecurity training.

All demonstrations and techniques are documented in the context of the TryHackMe training environment. Do not attempt to access, exploit, or modify systems without explicit authorization.

**Use your knowledge responsibly.**
