# LetsDefend SOC Walkthrough
# EventID: 76 - SOC137 - Malicious File/Script Download Attempt

```
EventID :76
Event Time :Mar, 14, 2021, 07:15 PM
Rule :SOC137 - Malicious File/Script Download Attempt
Level :Security Analyst
Source Address :172.16.17.37
Source Hostname :NicolasPRD
File Name :INVOICE PACKAGE LINK TO DOWNLOAD.docm
File Hash :f2d0c66b801244c059f636d08a474079
File Size :16.66 Kb
Device Action :Blocked
Download (Password:infected) :https://files-ld.s3.us-east-2.amazonaws.com/f2d0c66b801244c059f636d08a474079.zip
```

##  Playbook Answers
Select Threat Indicator Other.

## Malware quarantined/cleaned?

to check that Lets Go to Endpoint Security and type NicolasPRD in search bar.

<img width="1163" height="735" alt="image" src="https://github.com/user-attachments/assets/34272f53-2be0-4857-9d4e-34332406fca2" />


We do not find anything suspicious

So its quarantined

<img width="1097" height="553" alt="image" src="https://github.com/user-attachments/assets/66bae2e2-025b-4aea-b05e-4193c7297127" />


## to Analyze Malware Lets check the MD5 in VirusTotal

<img width="1768" height="939" alt="image" src="https://github.com/user-attachments/assets/4bac9682-7e41-46ac-9248-b46e66dde31c" />


its Flagged as Malicious by 41 security vendors and 5 sandboxes.

<img width="1793" height="777" alt="image" src="https://github.com/user-attachments/assets/8af0764d-e23e-4248-8ddd-ee2930f12ff0" />
<img width="1059" height="613" alt="image" src="https://github.com/user-attachments/assets/352e22fa-4eb0-4ef4-876e-95fc553ec3a8" />
check in the log management if there is a suspicious connection to other ip address to be considered like C2 
<img width="1520" height="687" alt="image" src="https://github.com/user-attachments/assets/ca084614-f7b7-4f8f-9474-41af2041be04" />
<img width="1415" height="577" alt="image" src="https://github.com/user-attachments/assets/363d58a5-930b-4bcc-84f2-1327920d54ac" />
<img width="1379" height="578" alt="image" src="https://github.com/user-attachments/assets/b1ebd660-2418-43d7-a567-af405c18d5dd" />
<img width="1339" height="554" alt="image" src="https://github.com/user-attachments/assets/40e726cb-2709-413d-bfcc-2b8e938b3ffe" />
<img width="1034" height="597" alt="image" src="https://github.com/user-attachments/assets/a319520b-9495-45a3-8cbf-913709ff931b" />
<img width="1035" height="622" alt="image" src="https://github.com/user-attachments/assets/b8df9eb3-25d8-48a9-8dae-00163457f247" />
<img width="1070" height="635" alt="image" src="https://github.com/user-attachments/assets/5a40fadf-fbe6-4baf-bddf-dc6fdda400dc" />
<img width="1073" height="587" alt="image" src="https://github.com/user-attachments/assets/1e410d2d-e65c-420d-964d-3b9929074d45" />
<img width="1427" height="784" alt="image" src="https://github.com/user-attachments/assets/42f945a5-dfca-4b17-ac04-a6fb79db4307" />

# END. 
