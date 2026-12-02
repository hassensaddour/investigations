# 🛡️ LetsDefend SOC Alert Investigations

Welcome to my **SOC Alert Analysis & Incident Response** repository! This repository contains detailed, step-by-step walkthroughs of security alerts investigated on the [LetsDefend](https://letsdefend.io/) Blue Team training platform.

Each Markdown (`.md`) file documents a complete investigation lifecycle—from initial alert triage and log analysis to threat intelligence enrichment, containment actions, and final playbook reporting.

---

## 📋 Investigation Index

Below is the list of documented SOC alert investigations currently available in this repository:

| Event ID | Rule ID | Alert Name / Description | Walkthrough File |
| :--- | :--- | :--- | :--- |
| **75** | `SOC105` | Requested TTP / Suspicious Activity | [View Walkthrough](./LetsDefend_SOC_Walkthrough_75_SOC105.md) |
| **76** | `SOC137` | Malicious File / Activity Detected | [View Walkthrough](./LetsDefend_SOC_Walkthrough_76_SOC137.md) |
| **84** | `SOC104` | Malware Detected | [View Walkthrough](./LetsDefend_SOC_Walkthrough_84_SOC104.md) |
| **92** | `SOC145` | Ransomware Detected | [View Walkthrough](./LetsDefend_SOC_Walkthrough_92_SOC145.md) |
| **N/A** | `SOC282` | Phishing Alert | [View Walkthrough](./LetsDefend_SOC_Walkthrough_SOC282.md) |

> **Note:** Make sure the links in the table above match your exact filenames if any titles were truncated in the repository view.

---

## 🔍 Investigation Methodology

Every walkthrough in this repository follows a structured Security Operations Center (SOC) triage workflow:

1. **Alert Triage & Ownership:** Reviewing alert metadata (Source/Destination IPs, Hostnames, File Hashes, Timestamps) and taking ownership of the case.
2. **Log & Traffic Analysis:** Inspecting SIEM logs, proxy/firewall traffic, and HTTP requests to understand the scope and origin of the activity.
3. **Endpoint & Process Investigation:** Checking EDR telemetry, process trees, command-line arguments, and network connections on affected hosts.
4. **Threat Intelligence & Malware Analysis:** Analyzing suspicious hashes, URLs, and domains using OSINT tools (e.g., VirusTotal, AbuseIPDB, Any.Run, URLhaus) and email header analyzers.
5. **Containment & Eradication:** Isolating compromised endpoints via EDR when a True Positive is confirmed.
6. **Playbook Execution & Reporting:** Answering incident response playbook questions, documenting Indicators of Compromise (IoCs), and closing the alert as a **True Positive** or **False Positive**.

---

## 🛠️ Tools & Platforms Used

* **SIEM & EDR:** LetsDefend Log Management, Endpoint Security, & Email Security
* **Threat Intelligence:** VirusTotal, AbuseIPDB, Talos Intelligence, URLhaus
* **Sandbox & Malware Analysis:** Any.Run, Hybrid Analysis
* **Network & Header Analysis:** MXToolbox, CyberChef, Whois

---

## 🤝 Connect & Feedback

Feel free to explore the write-ups, open an issue if you have questions or alternative investigation approaches, or connect with me on GitHub [@hassensaddour](https://github.com/hassensaddour)!
