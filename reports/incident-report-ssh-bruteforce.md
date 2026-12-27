# Incident Report — SSH Brute-Force Against troy

**Date:** 2026-12-22 · **Analyst:** Roberto Barra

On 22 December 2026, the host `troy` (192.168.56.20) was targeted by an SSH
password brute-force from 192.168.56.102. The logs show five failed login
attempts against the local account `jsmith` and, within the same burst, a
successful login using a weak password. This exercise was carried out in a controlled, isolated home lab.

## Summary

A password-guessing (brute-force) attack was run against the SSH service of
`troy`, a Linux server in an isolated lab. The attacker host (Kali,
192.168.56.102) used THC-Hydra with a small password list against the local
account `jsmith`. Hydra recovered the password and opened a valid SSH session;
five failed attempts were logged in the same burst, the last one just after the
successful login. The attack was then reviewed from the defender's
side using the server's authentication logs.

Classification: successful credential access via brute-force against a weak
password; no further actions were taken after login. In a production context the
severity would be high, as it grants valid remote access to a user account.

## Environment

| Host | Role | OS | Lab IP (host-only) |
| --- | --- | --- | --- |
| `troy` | Target (victim) | Ubuntu Server 26.04.1 LTS | 192.168.56.20 |
| `kali` | Attacker | Kali Linux | 192.168.56.102 |

Both virtual machines run on a VirtualBox host-only network
(`192.168.56.0/24`), isolated from the home network and the internet. The
exposed service is OpenSSH on TCP port 22. The target account, `jsmith`, is a
local user created with a deliberately weak password as a decoy.

## Timeline

All times in UTC (local time CET = UTC+1).

| Time (UTC) | Event |
| --- | --- |
| 15:12:58 | First connection attempts from 192.168.56.102 (pre-auth) |
| 15:12:59 - 15:13:02 | Five failed password attempts for `jsmith` from 192.168.56.102 |
| 15:13:01 | Accepted password for `jsmith` from 192.168.56.102; session opened (uid 1001) |
| 15:13:01 | Session for `jsmith` closed |

## Detection

The attack was identified on the target by reviewing the SSH authentication
logs. Commands used:

1. List recent SSH events: `sudo grep sshd /var/log/auth.log | tail -n 30`
2. Isolate failed logins: `sudo grep "Failed password" /var/log/auth.log`
3. Count failures per source IP:
   `sudo grep "Failed password" /var/log/auth.log | grep -oE "from [0-9.]+" | sort | uniq -c | sort -rn`

Result: five failed attempts for `jsmith`, all from 192.168.56.102, within a few
seconds, with an accepted password from the same IP within the same burst. The
last failure was logged after the success: Hydra was running 4 parallel tasks.

Detection signature: a burst of failed SSH logins from a single source IP,
followed by a success, is the characteristic pattern of a successful
brute-force.

## Impact

In this lab the attacker obtained valid credentials for `jsmith` and an
interactive SSH session on `troy`, that is, initial access and a foothold on the
host. No privilege escalation, persistence or lateral movement was performed in
this scenario.

In a production environment the same outcome would let an attacker run commands
as the user, read any data the account can access, and attempt to escalate
privileges. With a weak or reused password and SSH exposed, this is a realistic
initial-access vector.

## MITRE ATT&CK mapping

| Technique | ID | Observed |
| --- | --- | --- |
| Brute Force: Password Guessing | T1110.001 | Hydra tried multiple passwords against `jsmith` over SSH |
| Valid Accounts | T1078 | The guessed credentials were used to open a legitimate SSH session |

## Recommendations

- Enforce strong, unique passwords and screen new passwords against
  common-password lists.
- Prefer SSH key authentication and disable password login
  (`PasswordAuthentication no`).
- Rate-limit and temporarily lock out repeated failures (for example with
  fail2ban).
- Disable direct root login (`PermitRootLogin no`).
- Add multi-factor authentication for SSH where possible.
- Restrict SSH exposure with a firewall or allowlist; avoid exposing it to the
  internet.
- Centralise logs in a SIEM and alert on the detection signature above, for
  example five or more failed logins from one source IP within one minute.

## Lab notes

This exercise was performed by the author against systems they own, on an
isolated host-only network with no internet access. The account `jsmith` was a
decoy created with a weak password for demonstration only. No third-party or
production systems were involved. The purpose of the exercise is to practise
defensive detection and incident reporting.
