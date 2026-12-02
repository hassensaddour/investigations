# LetsDefend SOC Walkthrough
# EventID: 92 - SOC145 - Ransomware Detected
```
EventID : 92
Event Time : May, 23, 2021, 07:32 PM
Rule : SOC145 - Ransomware Detected
Level : Security Analyst
Source Address : 172.16.17.88
Source Hostname : MarkPRD
File Name : ab.exe
File Hash : 0b486fe0503524cfe4726a4022fa6a68
File Size : 775.50 Kb
Device Action : Allowed
File (Password:infected) : Download
```

## Let's Start

## Now Let's Check It in VirusTotal and Any.Run
* Now let's check the hash file with VirusTotal.
<img width="1820" height="920" alt="image" src="https://github.com/user-attachments/assets/729311c1-e67d-4086-8595-b69a341cc7bd" />
<img width="1867" height="874" alt="image" src="https://github.com/user-attachments/assets/03c9ff1c-b6cd-4392-a0b5-a10dfc65e2ed" />
* Now let's check the file with any.run.
<img width="1919" height="912" alt="image" src="https://github.com/user-attachments/assets/0faaf9d9-0340-4361-9e98-1889fae92d02" />

It is ransomware!

## Now Let's Start the Playbook

<img width="1052" height="472" alt="image" src="https://github.com/user-attachments/assets/d38f108e-c6e1-4935-bd5c-1b643b2059c6" />

## Now Let's Check If the Malware Is Quarantined

<img width="1509" height="649" alt="image" src="https://github.com/user-attachments/assets/09254e12-dab0-42ab-9fbc-a7ab171fbd6a" />

The logs do not show anything. Let’s check the endpoints.

<img width="1529" height="727" alt="image" src="https://github.com/user-attachments/assets/eae5df2c-d109-47d4-84b1-5d2ce2a7b45f" />

It shows that the file was executed on the MarkPRD device.

## Contain the Device

<img width="1452" height="722" alt="image" src="https://github.com/user-attachments/assets/e884a824-1c74-40ce-98b8-949101764a90" />

## Select Not Quarantined

<img width="1061" height="573" alt="image" src="https://github.com/user-attachments/assets/bf34bdfb-0750-4492-a98d-bd91f41d5b2b" />

## Select Malicious

<img width="1038" height="629" alt="image" src="https://github.com/user-attachments/assets/acf9dae5-3b83-4e44-99be-6a238d1fadd9" />

## Select Not Accessed

<img width="1015" height="569" alt="image" src="https://github.com/user-attachments/assets/87dff07e-b716-4bbe-b7ec-e83d3a597d3a" />

## Add Artifacts

<img width="1032" height="629" alt="image" src="https://github.com/user-attachments/assets/8263590f-2e6b-4638-aee0-248ed5b4f2a6" />

## Add notes
<img width="1015" height="601" alt="image" src="https://github.com/user-attachments/assets/54ec9f7a-8fdc-4980-ae5e-7eb484ef1aaf" />


## Submit as True Positive

<img width="1033" height="494" alt="image" src="https://github.com/user-attachments/assets/4c95ec11-1f92-4439-a1de-0a87b0607da9" />


# END
