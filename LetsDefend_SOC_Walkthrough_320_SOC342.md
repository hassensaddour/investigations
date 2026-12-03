# LetsDefend SOC Walkthrough
# LetsDefend SOC342 — CVE‑2025‑53770 SharePoint ToolShell Auth Bypass and RCE

---

## Table of Contents

1. [Overview of CVE-2025–53770](#overview-of-cve-202553770)
2. [The Alert](#the-alert)
3. [Log Analysis](#log-analysis)
4. [EDR Analysis](#edr-analysis)
5. [CMD Execution and Dropped Files](#cmd-execution-and-dropped-files)
6. [Final Stage](#final-stage)
7. [IOCs](#iocs)
8. [Analyst Note](#analyst-note)
9. [Conclusion](#conclusion)
10. [References](#references)

---

## Overview of CVE-2025-53770

**CVE-2025-53770** is a **high-severity** vulnerability affecting Microsoft SharePoint servers. It allows an attacker to **bypass authentication** and **execute arbitrary code remotely** by exploiting a flaw in how SharePoint handles requests to the `ToolPane.aspx` page. Specifically, this vulnerability can be triggered via crafted **unauthenticated HTTP POST requests** that manipulate internal SharePoint components, such as the ToolPane interface, and ultimately allow the execution of embedded scripts or dropped files.

With a **CVSS score of 9.8**, this flaw represents a **critical risk**, particularly in internet-exposed environments where attackers can exploit it without credentials.

> **Related CVEs:**
> - **CVE-2025–49706:** Authentication bypass via crafted Referer headers.
> - **CVE-2025–49704:** Insecure deserialization leading to remote PowerShell code execution.

---

## The Alert

<img width="1507" height="676" alt="image" src="https://github.com/user-attachments/assets/e8969fd5-bb03-416a-bfe6-18fc2cb1c56c" />

This alert flags suspicious activity targeting Microsoft SharePoint's `ToolPane.aspx` endpoint, linked to **CVE-2025-53770** — a critical vulnerability allowing unauthenticated attackers to exploit SharePoint via a specially crafted POST request. Successful exploitation leads to **remote code execution** on the server without needing credentials.

---

## Log Analysis
<img width="828" height="651" alt="image" src="https://github.com/user-attachments/assets/a7c896f9-8043-44db-953c-a312e4a1fb9c" />

<img width="1508" height="771" alt="image" src="https://github.com/user-attachments/assets/26824e09-92d2-4387-87f5-c2b53240b14a" />


The web traffic log revealed an **unauthenticated POST request** to SharePoint's ToolPane, a page not typically intended for direct access. The following anomalies were observed:

| Anomaly | Description |
|---------|-------------|
| **Spoofed Referer** | Set to `/layouts/SignOut.aspx` to appear legitimate |
| **Large Payload** | **7,699 bytes** of encoded data (highly unusual) |
| **No Authentication Headers** | Exploiting a known bypass flaw |

This directly aligns with **CVE-2025–53770's** exploitation pattern, where attackers bypass authentication and inject code through the ToolPane interface. The delivery mechanism, headers, and payload structure were clearly crafted to avoid detection and execute commands stealthily.

---

## EDR Analysis

<img width="1444" height="760" alt="image" src="https://github.com/user-attachments/assets/0af15a88-3c1c-4e38-8558-e49722e98c41" />

EDR telemetry captured the post-exploitation activity in detail. A **PowerShell command** was executed that decoded into the following **ASPX script**:

## CMD Execution and Dropped Files

<img width="1166" height="678" alt="image" src="https://github.com/user-attachments/assets/7d5b20f9-f579-434d-92ca-18b46fd27b97" />

Shortly after, `cmd.exe` was executed with the following commands:

```batch
csc.exe /out:C:\Windows\Temp\payload.exe C:\Windows\Temp\payload.cs

cmd.exe /c echo <WebShell> > C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\16\TEMPLATE\LAYOUTS\spinstall0.aspx
```

### Malicious ASPX Webshell (`spinstall0.aspx`)

- Creates a malicious ASPX file (`spinstall0.aspx`) directly in the **SharePoint layouts directory**
- Embeds an `<object>` ActiveX tag that points to: `http://107.191.58.76/payload.exe`
- Acts as a **remote downloader** when the page is visited by a browser or triggered internally

<img width="750" height="375" alt="image" src="https://github.com/user-attachments/assets/63fd72b0-0c48-4913-bd10-13151ee5165a" />

### VirusTotal Verification

To confirm the malicious nature of the dropped ASPX file, the hash was uploaded to **VirusTotal**:

| Attribute | Value |
|-----------|-------|
| **SHA256** | `92bb4ddb98eeaf11fc15bb32e71d0a63256a0ed826a03ba293ce3a8bf057a514` |
| **Detection Rate** | **44/61** security vendors flagged it as malicious |

<img width="1911" height="922" alt="image" src="https://github.com/user-attachments/assets/772b64aa-8209-48ca-8a83-e805c69890eb" />


> **Result:** Confirmed malicious — a webshell capable of downloading remote payloads and executing arbitrary commands on the server.


---

## Final Stage

```powershell
"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -Command "[System.Web.Configuration.MachineKeySection]::GetApplicationConfig()"
```

In the final observed stage, the attacker manually invoked the method via **PowerShell**. This command accessed the server's **cryptographic machine key configuration**, extracting values such as:

- **ValidationKey**
- **DecryptionKey**
- **Encryption modes**

These keys are critical components used in securing **authentication tokens** and **view state data** in ASP.NET applications. By obtaining them, the attacker could potentially:

- **Forge authentication cookies**
- **Decrypt sensitive data**
- Gain **unauthorized access** to SharePoint or other web applications relying on the same cryptographic configuration

This confirms the initial webshell's intent — to extract **machine-level secrets** for later exploitation or privilege escalation.

---

## IOCs

<img width="1016" height="829" alt="image" src="https://github.com/user-attachments/assets/cbaa1b49-73e2-43a3-a480-5c87d965f37d" />


| Value                                                              | Comment                     | Type        |
| ------------------------------------------------------------------ | --------------------------- | ----------- |
| `172.16.20.17`                                                     | SharePoint server IP        | IP Address  |
| `107.191.58.76`                                                    | Malicious IP (C2)           | IP Address  |
| `107.191.58.76/payload.exe`                                        | Malicious download payload  | URL Address |
| `/_layouts/15/ToolPane.aspx`                                       | Initial attack vector       | URL Address |
| `92bb4ddb98eeaf11fc15bb32e71d0a63256a0ed826a03ba293ce3a8bf057a514` | spinstall0.aspx (malicious) | SHA256 Hash |


---

## Analyst Note

<img width="1041" height="837" alt="image" src="https://github.com/user-attachments/assets/87fb361f-3ab6-4f3b-8b26-810eeec02165" />
<img width="1070" height="538" alt="image" src="https://github.com/user-attachments/assets/b311e84b-7f61-4512-a3ec-61f3bf8644f0" />

---

## Conclusion

This was a super interesting alert to dig into - from **weaponized PowerShell** to **on-the-fly compilation** and a **sneaky webshell**, it had all the ingredients of a classic exploitation chain. **CVE-2025-53770** is no joke; extracting machine keys can lead to **token forgery** and **full compromise** of SharePoint environments. While it was a fun analysis, it's a **serious vulnerability** that should be **patched immediately** in any exposed system.

---

## References

1. [Rapid7 - Zero-Day Exploitation of Microsoft SharePoint Servers (CVE-2025-53770)](https://www.rapid7.com/blog/post/etr-zero-day-exploitation-of-microsoft-sharepoint-servers-cve-2025-53770/)
2. [Akamai - SharePoint Vulnerability RCE: Active Exploitation, Detections & Mitigations](https://www.akamai.com/blog/security-research/sharepoint-vulnerability-rce-active-exploitation-detections-mitigations)
3. [CISA - Update: Microsoft Releases Guidance on Exploitation of SharePoint Vulnerabilities](https://www.cisa.gov/news-events/alerts/2025/07/20/update-microsoft-releases-guidance-exploitation-sharepoint-vulnerabilities)

---

> **Tags:** `LetsDefend` `SOC` `CVE-2025-53770` `SharePoint` `RCE` `Auth Bypass` `WebShell` `PowerShell` `.NET Reflection` `MachineKey` `Cybersecurity` `Incident Response`

> **Platform:** LetsDefend — SOC342  
> **Event ID:** SOC342  
> **CVE:** CVE-2025-53770

---

# END
