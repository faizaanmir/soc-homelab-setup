# SOC Detection Homelab Setup

A step-by-step guide to building a personal SOC detection lab on a single machine using free and open-source tools. Use it to practice detection engineering, test Sigma rules, simulate attacks with Atomic Red Team, and build hands-on experience outside of work.

---

## Lab Architecture

```
┌─────────────────────────────────────────────────┐
│                  Host Machine                   │
│           (Windows 10/11 or Linux)              │
│                                                 │
│  ┌─────────────────┐   ┌─────────────────────┐  │
│  │   Victim VM     │   │    SIEM / Analyst   │  │
│  │  Windows 10     │   │      VM             │  │
│  │  + Sysmon       │   │  Splunk Free        │  │
│  │  + Atomic RT    │──▶│  (or Elastic SIEM)  │  │
│  │  + winlogbeat   │   │                     │  │
│  └─────────────────┘   └─────────────────────┘  │
│                                                 │
│         VirtualBox / VMware Workstation         │
└─────────────────────────────────────────────────┘
```

**Cost:** Free  
**RAM required:** Minimum 8GB (16GB recommended)  
**Disk:** ~60GB free space

---

## Components

| Tool | Role | Link |
|---|---|---|
| VirtualBox | Hypervisor | https://www.virtualbox.org |
| Windows 10 Evaluation | Victim VM OS | https://www.microsoft.com/evalcenter |
| Sysmon | Endpoint telemetry | https://learn.microsoft.com/sysinternals/sysmon |
| Sysmon Modular Config | High-quality Sysmon rules | https://github.com/olafhartong/sysmon-modular |
| Winlogbeat | Log shipper | https://www.elastic.co/beats/winlogbeat |
| Splunk Free | SIEM (500MB/day free) | https://www.splunk.com/en_us/download.html |
| Atomic Red Team | Attack simulation | https://github.com/redcanaryco/atomic-red-team |
| sigma-cli | Convert Sigma rules to SPL/KQL | https://github.com/SigmaHQ/sigma-cli |

---

## Setup Guide

### Phase 1 — Hypervisor and VMs

See [docs/01-vm-setup.md](docs/01-vm-setup.md)

1. Install VirtualBox
2. Create two VMs: **Victim** (Windows 10) and **SIEM** (Ubuntu 22.04 or Windows Server)
3. Set both VMs to use a Host-Only network adapter (isolates lab from your real network)
4. Snapshot both VMs before installing any tools — easy rollback after attack simulations

---

### Phase 2 — Sysmon on the Victim VM

See [docs/02-sysmon-setup.md](docs/02-sysmon-setup.md)

```powershell
# Download Sysmon
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive Sysmon.zip -DestinationPath .\Sysmon

# Download sysmon-modular config (high-quality community config)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" -OutFile "sysmonconfig.xml"

# Install Sysmon with config
.\Sysmon\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Sysmon provides: process creation (Event 1), network connections (Event 3), file creation (Event 11), registry changes (Event 13), DNS queries (Event 22), and more.

---

### Phase 3 — Splunk Setup on SIEM VM

See [docs/03-splunk-setup.md](docs/03-splunk-setup.md)

1. Download Splunk Free from splunk.com (no license needed for lab — 500MB/day limit)
2. Install and start Splunk:
```bash
sudo dpkg -i splunk-*.deb
sudo /opt/splunk/bin/splunk start --accept-license
```
3. Access Splunk at `http://localhost:8000`
4. Create an index called `wineventlog`

---

### Phase 4 — Winlogbeat (Log Forwarding)

See [docs/04-winlogbeat-setup.md](docs/04-winlogbeat-setup.md)

Install Winlogbeat on the Victim VM to forward Windows events (Security, Sysmon) to Splunk:

```yaml
# winlogbeat.yml (key sections)
winlogbeat.event_logs:
  - name: Security
  - name: Microsoft-Windows-Sysmon/Operational

output.logstash:
  hosts: ["<SIEM_VM_IP>:5044"]
```

---

### Phase 5 — Atomic Red Team (Attack Simulation)

See [docs/05-atomic-red-team.md](docs/05-atomic-red-team.md)

```powershell
# Install Atomic Red Team
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
Install-AtomicRedTeam -getAtomics

# Simulate a technique (e.g. T1059.001 - PowerShell)
Invoke-AtomicTest T1059.001

# Simulate credential dumping (T1003.001)
Invoke-AtomicTest T1003.001
```

After running a technique, go to Splunk and search for the generated events. Try to write an SPL query that detects it.

---

### Phase 6 — Testing Sigma Rules

See [docs/06-sigma-testing.md](docs/06-sigma-testing.md)

```bash
# Install sigma-cli
pip install sigma-cli
sigma plugin install splunk

# Convert a Sigma rule to SPL and test it in Splunk
sigma convert -t splunk ../sigma-detection-rules/credential-access/ntlm-password-spray.yml
```

---

## Practice Workflow

```
1. Pick a MITRE ATT&CK technique
2. Read the technique page on attack.mitre.org
3. Simulate it with Atomic Red Team
4. Find the raw events in Splunk
5. Write an SPL query that detects it
6. Convert to a Sigma rule
7. Document findings in a short write-up
```

Repeat. This is how detection engineers build intuition.

---

## Recommended First Techniques to Simulate

| Technique | ID | Atomic Test |
|---|---|---|
| PowerShell encoded command | T1059.001 | `Invoke-AtomicTest T1059.001` |
| Scheduled task persistence | T1053.005 | `Invoke-AtomicTest T1053.005` |
| LSASS credential dump | T1003.001 | `Invoke-AtomicTest T1003.001` |
| Registry run key persistence | T1547.001 | `Invoke-AtomicTest T1547.001` |
| Certutil download cradle | T1105 | `Invoke-AtomicTest T1105` |

---

## Resources

- [MITRE ATT&CK](https://attack.mitre.org)
- [Sigma Rules (Community)](https://github.com/SigmaHQ/sigma)
- [Atomic Red Team Docs](https://github.com/redcanaryco/atomic-red-team)
- [Sysmon Modular Config](https://github.com/olafhartong/sysmon-modular)
- [Splunk Security Essentials App](https://splunkbase.splunk.com/app/3435)
- [LOLBAS Project](https://lolbas-project.github.io)

---

*Author: Faizaan Sajjad — Security Specialist, Orange Cyber Defense*  
*Built for personal skill development. All simulations performed in isolated lab environment.*
