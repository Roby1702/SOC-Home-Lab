# 🛡️ SOC Home Lab — Attack & Detection

![Focus](https://img.shields.io/badge/Focus-Blue_Team_%2F_SOC-2563EB)
![Attacker](https://img.shields.io/badge/Attacker-Kali_Linux-557C94?logo=kalilinux&logoColor=white)
![Target](https://img.shields.io/badge/Target-Ubuntu_Server-E95420?logo=ubuntu&logoColor=white)
![Lab](https://img.shields.io/badge/Lab-VirtualBox-183A61?logo=virtualbox&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM-Splunk-65A637?logo=splunk&logoColor=white)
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
| `troy` | Target (victim) + SIEM | Ubuntu Server 26.04.1 LTS | 192.168.56.20 |
| `kali` | Attacker | Kali Linux | 192.168.56.102 |

- **Network:** VirtualBox host-only network (`192.168.56.0/24`), isolated from
  the home network and the internet.
- **Virtualization:** Oracle VirtualBox.
- **Tools:** THC-Hydra, OpenSSH, native Linux logs (`auth.log`), Splunk Enterprise.

## 🎯 Scenarios

| # | Scenario | Attack | Detection | MITRE ATT&CK |
| --- | --- | --- | --- | --- |
| 1 | SSH brute-force | Hydra against SSH | Burst of failed logins from one IP in `auth.log` | T1110.001 |
| 2 | Brute-force detection in a SIEM | Hydra against SSH | Scheduled Splunk alert on failed logins per IP | T1110.001 |

*(more coming: port scanning, reverse shell)*

## 🔎 Scenario 1 — SSH brute-force

An SSH password brute-force was run from the Kali host against a decoy account
(`jsmith`) on `troy`. After several failed attempts, Hydra recovered the weak
password and opened a valid session. The attack was then identified on the target
by reviewing the SSH authentication logs.

**💀 Attack (from Kali)** — Hydra recovers the password:

![Hydra brute-force finds the password](screenshots/Hydra_attack.png)

**🔎 Detection (on troy)** — failed logins, all from the same source IP, followed
by a success:

![Failed SSH logins in auth.log](screenshots/auth-log-failed.png)

**📊 Detection logic** — count failed logins per source IP:

![Failed attempts counted by source IP](screenshots/failed-count-by-ip.png)

📄 Full write-up: [reports/incident-report-ssh-bruteforce.md](reports/incident-report-ssh-bruteforce.md)

## 🚨 Scenario 2 — Brute-force detection in a SIEM (Splunk)

The same attack, now detected **automatically**. Splunk Enterprise was installed
on `troy` and set to ingest `/var/log/auth.log`. A scheduled search counts failed
logins per source IP and raises an alert when one IP crosses the threshold.

**🔎 Detection search** — failed logins per source IP, above the threshold:

![Splunk search: failed logins per IP](screenshots/splunk-search.png)

Search used:

```
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})"
| stats count by src_ip
| where count > 3
```

**🎚️ Tuning the threshold.** The first attack logged 5 failed attempts, so the
`> 4` rule caught it. But when I replayed the attack, Hydra stopped as soon as it
guessed the password, logging only 4 failures — and the `> 4` rule missed it. I
lowered the threshold to `> 3` (4 or more failures), which reliably catches the
attack while staying a meaningful brute-force indicator. Tuning a detection to the
environment is a normal part of the job.

**⚙️ Alert configuration** — scheduled every 5 minutes, triggers on any result:

![Splunk alert configuration](screenshots/splunk-alert-config.png)

**🚨 Alert fired** — with the tuned threshold, the SIEM raised the alert on its
own, with no manual review:

![Splunk triggered alert](screenshots/splunk-alert-fired.png)

📄 Full write-up: [reports/incident-report-siem-alert.md](reports/incident-report-siem-alert.md)

## ⚠️ Disclaimer

All activity in this repository was performed by me, against systems I own, on an
isolated lab network with no internet access, for educational purposes only.
Accounts such as `jsmith` are decoys created with weak passwords for
demonstration. No third-party or production systems were involved.

## 👤 About me

**Roberto Barra** — aspiring SOC analyst, building defensive security skills.
