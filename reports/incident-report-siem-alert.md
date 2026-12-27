# Incident Report — Automated SIEM Detection of SSH Brute-Force

**Date:** 2026-12-27 · **Analyst:** Roberto Barra

Building on Scenario 1, the SSH brute-force attack against `troy` (192.168.56.20)
is now detected automatically by a SIEM (Splunk). A scheduled alert fired on
2026-12-27 at 14:45 UTC after an attack from 192.168.56.102, with no manual log
review. Carried out in an isolated home lab.

## Summary

In Scenario 1 the brute-force was found by reading logs by hand. Here the same
detection logic runs continuously inside a SIEM. Splunk Enterprise was installed
on `troy` and configured to ingest `/var/log/auth.log`. A scheduled search counts
failed SSH logins per source IP and raises an alert when one IP crosses the
threshold. The attack was replayed from Kali and the alert triggered on its own.

Classification: successful automated detection of a credential-access
brute-force. The control in place is detective (alerting), not preventive.

## Environment

| Host | Role | OS | Lab IP (host-only) |
| --- | --- | --- | --- |
| `troy` | Target + SIEM (Splunk Enterprise) | Ubuntu Server 26.04.1 LTS | 192.168.56.20 |
| `kali` | Attacker | Kali Linux | 192.168.56.102 |

Both VMs run on a VirtualBox host-only network (`192.168.56.0/24`), isolated from
the home network and the internet. Log source ingested by Splunk:
`/var/log/auth.log` (source type `linux_secure`).

## Timeline

All times in UTC (local time CET = UTC+1).

| Time (UTC) | Event |
| --- | --- |
| ~14:37 | Brute-force replayed from 192.168.56.102 (Hydra); 4 failed logins for `jsmith`, then success |
| 14:45:00 | Scheduled Splunk alert "SSH brute-force - multiple failed logins from one IP" fired automatically |

## Detection

Splunk runs this search on a schedule (cron `*/5 * * * *`, time range: last 60
minutes):

```
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})"
| stats count by src_ip
| where count > 3
```

- the base search keeps only failed SSH logins
- `rex` extracts the source IP into `src_ip`
- `stats count by src_ip` counts failures per IP
- `where count > 3` keeps only IPs with 4 or more failures

The alert condition is "Number of Results is greater than 0"; when it matches, the
result is written to Splunk's Triggered Alerts. The fired alert showed
192.168.56.102 as the single offending IP.

**Threshold tuning note.** The initial threshold was "more than 4" (5+ failures).
In practice the number of failed attempts varied: because Hydra stops as soon as
it guesses the password, a run can log only 4 failures. The threshold was lowered
to "more than 3" (4+ failures), which reliably catches the attack while still
being a meaningful brute-force indicator. This is a realistic example of tuning a
detection to the environment.

## Impact

Detective control only: the alert does not block the attack, it surfaces it for an
analyst to act on. In a production SOC this is the signal that would open a case
and start triage (confirm the source, check whether any login succeeded, contain
the account).

## MITRE ATT&CK mapping

| Technique | ID | Observed |
| --- | --- | --- |
| Brute Force: Password Guessing | T1110.001 | Repeated failed SSH logins from one IP, detected by the SIEM rule |

## Recommendations

- Keep the alert, and tune the threshold and time window to the environment's
  normal failure rate to balance detection and false positives.
- Enrich the alert: include the targeted username and whether a successful login
  followed the failures (a success after a burst is higher priority).
- Pair detection with prevention: SSH key authentication, fail2ban, MFA (see
  Scenario 1 report).
- Forward logs from more hosts into the SIEM so the same rule covers the whole
  environment, not just one server.

## Lab notes

This exercise was performed by the author against systems they own, on an isolated
host-only network with no internet access, for educational purposes only. The
account `jsmith` is a decoy with a weak password. No third-party or production
systems were involved.
