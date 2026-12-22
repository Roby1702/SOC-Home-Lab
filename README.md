# 🛡️ SOC Home Lab — Attack & Detection

![Focus](https://img.shields.io/badge/Focus-Blue_Team_%2F_SOC-2563EB)
![Attacker](https://img.shields.io/badge/Attacker-Kali_Linux-557C94?logo=kalilinux&logoColor=white)
![Target](https://img.shields.io/badge/Target-Ubuntu_Server-E95420?logo=ubuntu&logoColor=white)
![Lab](https://img.shields.io/badge/Lab-VirtualBox-183A61?logo=virtualbox&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/Mapped_to-MITRE_ATT%26CK-C72C48)
![License](https://img.shields.io/badge/License-MIT-green)

A hands-on home lab where I reproduce common attacks against my own machines and
then detect them from the defender's side, the way a Tier 1 SOC analyst would.
Built while working through the TryHackMe **Cyber Security 101** path, as the
practical side of my path toward a SOC Analyst role.

Each scenario follows the same loop:

> **Run the attack → find it in the logs → write the detection logic → document it in an incident report.**

## 🧪 Lab setup

| Host | Role | OS | Lab IP (host-only) |
| --- | --- | --- | --- |
| `troy` | 🎯 Target (victim) | Ubuntu Server 26.04.1 LTS | 192.168.56.20 |
| `kali` | 💀 Attacker | Kali Linux | 192.168.56.102 |

- **Network:** VirtualBox host-only network (`192.168.56.0/24`), isolated from
  the home network and the internet.
- **Virtualization:** Oracle VirtualBox.
- **Tools used so far:** THC-Hydra, OpenSSH, native Linux logs (`auth.log`).
- **Next:** centralise logs in a SIEM (Splunk) and turn the detection logic into
  live alerts.

## 🎯 Scenarios

| # | Scenario | Attack | Detection | MITRE ATT&CK |
| --- | --- | --- | --- | --- |
| 1 | SSH brute-force | Hydra against SSH | Burst of failed logins from one IP in `auth.log` | T1110.001 |

*(more coming: port scanning, reverse shell, SIEM alerting)*

## 🔎 Scenario 1 — SSH brute-force

An SSH password brute-force was run from the Kali host against a decoy account
(`jsmith`) on `troy`. After five failed attempts, Hydra recovered the weak
password and opened a valid session. The attack was then identified on the
target by reviewing the SSH authentication logs.

**💀 Attack (from Kali)** — Hydra recovers the password:

![Hydra brute-force finds the password](screenshots/01-hydra-attack.png)

**🔎 Detection (on troy)** — failed logins, all from the same source IP, followed
by a success:

![Failed SSH logins in auth.log](screenshots/02-auth-log-failed.png)

**📊 Detection logic** — count failed logins per source IP:

![Failed attempts counted by source IP](screenshots/03-failed-count-by-ip.png)

📄 Full write-up: [reports/incident-report-ssh-bruteforce.md](reports/incident-report-ssh-bruteforce.md)

## ⚠️ Disclaimer

All activity in this repository was performed by me, against systems I own, on an
isolated lab network with no internet access, for educational purposes only.
Accounts such as `jsmith` are decoys created with weak passwords for
demonstration. No third-party or production systems were involved.

## 👤 About me

**Roberto Barra** — aspiring SOC analyst, building defensive security skills.
