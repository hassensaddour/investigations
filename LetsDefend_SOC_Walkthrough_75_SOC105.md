# LetsDefend SOC Walkthrough
# EventID: 75 - SOC105 - Requested T.I. URL address

```
EventID :75
Event Time :Mar, 07, 2021, 05:47 PM
Rule :SOC105 - Requested T.I. URL address
Level :Security Analyst
Source Address :10.15.15.12
Source Hostname :MarksPhone
Destination Address :67.199.248.10
Destination Hostname :bit.ly
Username :Mark
Request URL :https://bit.ly/TAPSCAN
User Agent :Mozilla/5.0 (Windows NT 5.1; Win64; x64) AppleWebKit/537.36 
(KHTML, like Gecko) Chrome/60.0.3112.90 Safari/537.36
Device Action :Allowed
```

## Lets Start by opening Playbook 
## Fisrt lets Analyze Threat Intel Data

<img width="1100" height="718" alt="image" src="https://github.com/user-attachments/assets/13724d5d-a0d9-457c-af7d-b6b69bf2d156" />


fisrt lets check it in virustotal 

<img width="780" height="664" alt="image" src="https://github.com/user-attachments/assets/1369f425-577c-4e16-8b78-b9e0c18cf98a" />


## Now Checking the ip Address using AbuseIPDB 

<img width="924" height="778" alt="image" src="https://github.com/user-attachments/assets/0c70ca0d-787f-4aec-bc4f-80c4c3b0ea63" />


there is some minor abuse reported but we have to some minor abuse reported

## Virustotal Time

<img width="1100" height="546" alt="image" src="https://github.com/user-attachments/assets/a727bcec-9840-427d-9cb4-17d41fce2476" />


its Clean !! 

<img width="953" height="728" alt="image" src="https://github.com/user-attachments/assets/d7ba8d4c-2ecb-4426-9443-fab74a178439" />

<img width="957" height="906" alt="image" src="https://github.com/user-attachments/assets/2d10d812-c5a1-4581-84f9-2cd87991c100" />


```
After conducting additional analysis, the URL and the destination website were 
checked against multiple threat intelligence sources and were not identified as malicious.
 No additional Indicators of Compromise (IOCs) were detected during 
the review. Therefore, the alert is considered a False Positive.
```

<img width="1919" height="825" alt="image" src="https://github.com/user-attachments/assets/b8bb46d9-5817-4a6d-9f98-7501112fe137" />


# END.
