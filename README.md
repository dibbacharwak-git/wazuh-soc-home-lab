# wazuh-soc-home-lab

# Wazuh SOC Home Lab

I built this lab to practice what a SOC analyst actually does: collect logs, run simulated attacks, and check whether the SIEM catches them. It runs on one laptop with two virtual machines.

## Setup

- **Wazuh server (Ubuntu 24.04, VMware):** collects logs, runs detection rules, and hosts the dashboard. Wazuh 4.14.
- **Windows 11 endpoint (VMware):** the monitored machine, enrolled as the agent `win_endpoint`.
- Both VMs sit on VMware's private NAT network.

The lab is for learning only. I don't use real malware. The "attacks" are simple commands that copy the behavior of real techniques.

## Tests so far

| # | Technique | What I ran | What Wazuh caught |
|---|-----------|------------|-------------------|
| 1 | T1053.005 Scheduled Task | Created and deleted a scheduled task | Rule 60228 from Windows event 4698 |
| 2 | T1059.001 and T1027 Encoded PowerShell | Ran PowerShell with `-EncodedCommand` | Default rule 67027 logged the process. My custom rule 100002 flagged it. |

Write-ups for each test are in the [tests](tests/) folder.

## What I learned

- Default Wazuh rules log a lot but don't flag everything. Test 2 showed a gap, so I wrote a custom rule.
- Windows doesn't log full PowerShell command lines unless you turn that on.
- A detection is only useful if you can explain what it means. Every test write-up ends with what an analyst would check next.

## Folder structure

- `tests/` write-ups for each technique
- `rules/` custom Wazuh rule
- `screenshots/` dashboard and alert screenshots

## Next steps

I'm adding more techniques, starting with credential access and suspicious services.
