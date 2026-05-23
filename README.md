# Operation Phantom Pursuit

## Project Overview
A simulated enterprise breach investigation covering the full incident response lifecycle — from SIEM alert triage to live host forensics and deleted malware recovery.

## Technical Stack
- **OS:** Ubuntu Server (THK Lab Environment)
- **Tools:** Elasticsearch, Kibana, Docker, Netcat, The Sleuth Kit (fls, icat), sha256sum
- **Environment:** ELK SIEM, Dockerized quarantined host, synthetic disk image

## Project Phases
1. **SIEM Correlation** — Queried Kibana to identify the attacker's source IP from a critical alert
2. **Live Triage & Chain of Custody** — Entered quarantined container, identified C2 process on port 4444, generated SHA256 hash of evidence disk image
3. **Disk Autopsy** — Used The Sleuth Kit to recover a deleted beacon.exe from a forensic disk image

## Portfolio Artifacts
- `Incident_Response_Report.md` — Official incident response report with all findings
