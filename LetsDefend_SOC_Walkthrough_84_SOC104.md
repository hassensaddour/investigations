# LetsDefend SOC Walkthrough
# EventID: 84 - SOC104 - Malware Detected
```
EventID : 84
Event Time : Mar, 21, 2021, 01:04 PM
Rule : SOC104 - Malware Detected
Level : Security Analyst
Source Address : 172.16.17.5
Source Hostname : SusieHost
File Name :winrar600.exe
File Hash :c74862e16bcc2b0e02cadb7ab14e3cd6
File Size :2.95 Mb
Device Action :Allowed
File (Password:infected) :Download
```

## Lets Start 
first lets download the file 

## lets upload it into VIRUSTOTAL
<img width="1779" height="873" alt="image" src="https://github.com/user-attachments/assets/b11ad86f-725e-4ed9-b9b9-a3820afb7ba1" />
<img width="1842" height="606" alt="image" src="https://github.com/user-attachments/assets/246ca6fd-d5f6-4321-a741-8e37779b2488" />


it looks clean even with 1 vendor flagged we have nothing in the behavior we can check also with anyrun
## Any.Run Time 
<img width="1918" height="884" alt="image" src="https://github.com/user-attachments/assets/b05f5d01-76a5-426e-9d47-a11c208ff64c" />
any.run shows that this file is a Winrar Installer 
and its not suspecious !

## Select OTHER
<img width="1274" height="559" alt="image" src="https://github.com/user-attachments/assets/9b51e106-5b45-4257-b5ca-2885be510a23" />

## Not Quaranteined
<img width="1115" height="528" alt="image" src="https://github.com/user-attachments/assets/f4dc7459-d4ad-4a55-9666-9b3ead32af5b" />

## its WINRAR so non malicious !
<img width="1067" height="631" alt="image" src="https://github.com/user-attachments/assets/c1c0668b-2354-45fa-938f-84d0780374b0" />

## Now lets Add Artifacts
<img width="1045" height="644" alt="image" src="https://github.com/user-attachments/assets/e0752417-7174-49f9-b904-0cf4627430bd" />

## adding our analysis comments.

<img width="1054" height="720" alt="image" src="https://github.com/user-attachments/assets/d3656579-31fd-428b-8afb-172824a99977" />

## Now lets close it with False Positive 
<img width="1062" height="505" alt="image" src="https://github.com/user-attachments/assets/8fd47577-39b7-43a4-8df2-1795660565b7" />

# END
