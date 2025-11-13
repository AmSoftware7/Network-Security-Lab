# Network Security Lab — Firewall + IDS + Attack Detection

This lab simulates a small enterprise environment with:

- FortiGate Firewall
- Security Onion (Snort + Zeek)
- Splunk SIEM
- Windows Server 2019 (Active Directory)
- Windows 10 Client (Sysmon)
- Kali Linux Attack Box

You will:
- Build the network topology
- Simulate attacks (Nmap scan, brute-force, malware)
- Capture and analyze network traffic
- Generate IDS/IPS alerts
- Build Splunk dashboards
- Write an incident report

## Architecture

Subnets (example):
- 192.168.10.0/24 — Users
- 192.168.20.0/24 — Servers
- 192.168.30.0/24 — SOC tools

See `diagrams/network_architecture.png` for the high-level diagram (replace placeholder with your own).

## Attack Scenarios

1. **Port Scan (Nmap)**  
   Command:
   ```bash
   nmap -sS -T4 192.168.10.10
   ```
   Save output to `attacks/nmap_scan.txt`.

2. **RDP Brute-force (Hydra)**  
   Command:
   ```bash
   hydra -l admin -P rockyou.txt rdp://192.168.10.10
   ```
   Save output to `attacks/hydra_bruteforce.txt`.

3. **Malware Test (EICAR)**  
   Download and execute the EICAR test file.  
   Record detections in Snort/Zeek/Splunk and document in `detection/` and the report.

Advanced attacks examples are under `attacks/advanced/`.

## Detection

- Custom Snort rules: `detection/snort_custom_rules.rules`
- Snort alerts: `detection/snort_alerts.txt`
- Zeek logs: `detection/zeek_logs.txt`
- Sysmon logs from Windows: `detection/sysmon_logs.xml`

## Splunk

Use the sample searches in `splunk/detection_searches.txt` and the dashboard XML in `splunk/dashboard.xml` to build your own detection dashboards.

## Documentation

Use `documentation/report_template.md` to write your final report, then export to PDF for recruiters or hiring managers.

---
Made for learning and portfolio use.
