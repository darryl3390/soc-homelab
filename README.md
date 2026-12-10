# Home SOC Lab
 
**Darryl Briggs** · SOC Analyst · CompTIA CySA+, Security+, Network+, A+ · PMP
 
A segmented, enterprise-style virtual environment where I deploy detection tooling, generate real attacker activity, and verify every step: does the telemetry arrive, does the alert fire, is the verdict defensible? Every session is written up in the [build log](build-log.md), including what broke and what I got wrong.
 
![Network diagram](diagrams/homelab-network-diagram_v2.1.png)
 
---
 
## Start here
 
If you only read three entries, read these:
 
| Write-up | What it shows | Build log |
|---|---|---|
| **IDS running, detecting nothing** | Suricata had 386 rules loaded and HOME_NET counted the attack segment as internal. I enabled the ET Open categories, built a lab HOME_NET alias, and verified ET SCAN alerts (SIDs 2001219, 2010935, 2010937, 2010939). | Phase 2 · Entry 009 |
| **"Confirmed working" that wasn't** | The Wazuh → Splunk pipeline was silently broken. I ruled out each hop in order and found the forwarder `inputs.conf` had never been written. Verified with `index=main sourcetype=wazuh_alerts`. | Phase 2 · Entry 008 |
| **Level-12 alert → false positive** | Wazuh rule 92058, application shimming (MITRE T1546.011). Investigated the parent process and file path, closed it as a documented false positive, and flagged it for tuning. | Phase 2 · Entry 011 |
 
---
 
## Architecture (Phase 2: virtual)
 
Three isolated zones. The firewall is the only path between them, and nothing crosses a boundary without an explicit rule.
 
| Zone | Purpose | Systems |
|---|---|---|
| **ATTACK** | Adversary simulation | Kali Linux, Metasploitable2 / DVWA |
| **AD_LAB** | Enterprise identity and endpoints | DC01 (AD DS, DNS), WIN11 (domain-joined), Ubuntu Desktop |
| **DEFENDER** | Detection, logging, governance | Splunk + Universal Forwarders, Wazuh manager, Eramba (GRC), apt-cacher-ng (controlled egress) |
 
**Firewall:** pfSense with default deny. ATTACK → AD_LAB allowed, AD_LAB → DEFENDER allowed for log forwarding, AD_LAB → internet blocked (patches go through the internal proxy). **Domain:** `homelab.local` · **Host:** iMac 2017, i7, 48 GB RAM, VirtualBox
 
## Detection stack
 
| Layer | Tool | Coverage |
|---|---|---|
| SIEM | Splunk Enterprise | pfSense logs, Wazuh alerts, Windows events via Universal Forwarders |
| EDR / host | Wazuh + Sysmon (Windows), auditd (Linux) | 4 endpoints, centralized group config |
| Network IDS | Suricata on pfSense (ET Open) | ATTACK and AD_LAB interfaces |
| Audit policy | `CySA - Audit and Logging` GPO | Command-line process auditing (4688), PowerShell script block logging (4104), account management |
| Vulnerability mgmt | Nessus Essentials | Unauthenticated and credentialed scans; scan → remediate → verify cycles |
| Compliance | OpenSCAP / DISA STIG | Automated Ubuntu benchmark scans plus manual STIG review |
 
## Findings and investigations
 
| Finding | Source | Status |
|---|---|---|
| pfSense admin GUI reachable from the workstation segment | Nmap from WIN11 (Entry 014) | Remediation logged |
| Intra-segment traffic bypasses both SIEM and firewall logging | Exploitation test against Metasploitable2 (Entry 007) | Documented telemetry gap |
| Event 4720 missing from Wazuh: narrowed from 4 causes to 1 | Pipeline check (Entry 015) | Open item |
| CVE-2013-3900 (WinVerifyTrust) and other credentialed-scan findings | Nessus → [risk register](grc-artifacts/) | Tracked in Eramba |
 
## Governance
 
Findings don't stop at the alert. Credentialed scan results go into an Eramba risk register with likelihood, impact, treatment and residual risk, mapped to **NIST CSF 2.0** and **CIS Controls v8**. Investigations follow the **NIST SP 800-61** lifecycle, and detections are tagged with **MITRE ATT&CK** technique IDs. NIST CSF *Recover* is a known gap: the backup and restore drill is planned but not done yet.
 
## Phase 3: physical build (live)
 
The lab now runs on real hardware, documented in its own repo: **[home-lab-physical-build](https://github.com/Darryl3390/home-lab-physical-build)**.
 
| Component | Role | Status |
|---|---|---|
| Sophos XGS 136 running OPNsense | Perimeter firewall, 5 VLANs, default deny | In service; 8 of 8 zone tests passed |
| Aruba 2530-24G-PoE+ | Layer-2 switching, management isolated on VLAN 10 | In service; hardened and baselined |
| Aruba AP-505 (Instant) | WPA2/WPA3 networks mapped to HOME, IOT, GUEST | In service |
| Dell Precision 3450 running Proxmox VE | Hypervisor for the LAB zone, with two-factor login | In service |
| MoCA 2.5 link | Lab uplink over in-wall coax | In service; see incident IR-2026-002 |
 
Next: move these VMs onto Proxmox behind OPNsense, add a separate attack VLAN, and rebuild the detection stack (Splunk, Wazuh, Security Onion on a mirror port).
 
## Lab evolution
 
- **Phase 1:** flat network with Active Directory and a first Nessus scan → remediate → verify cycle. Kept in the build log on purpose.
- **Phase 2:** re-architected after realizing a flat network gave no boundaries to enforce and no perimeter logs to read.
- **Phase 3:** physical hardware and real VLANs ([home-lab-physical-build](https://github.com/Darryl3390/home-lab-physical-build)).
 
## Repo structure
 
```
├── README.md
├── build-log.md            # dated entries, newest first, Phase 1 and Phase 2
├── diagrams/               # network architecture
├── grc-artifacts/          # risk register summary (NIST CSF / CIS mapped)
├── investigations/         # standalone alert-triage write-ups
└── screenshots/            # evidence referenced by build log entries
```
 
## Certifications
 
CompTIA CySA+ · Security+ · Network+ · A+ · PMP · MBA · M.S. Cybersecurity & Information Assurance (WGU, expected 2027) · PenTest+ (in progress)
 
[LinkedIn](https://www.linkedin.com/in/darryl-briggs-mba-pmp-5893b5139) · darryl.briggs3390@gmail.com
 
