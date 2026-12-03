# LetsDefend SOC Walkthrough
# 36 - SOC104 - Malware Detected

1. donwload Lab files 

<img width="1514" height="645" alt="image" src="https://github.com/user-attachments/assets/d1454c9b-46f0-4b4c-b2e4-f947abc86859" />


2. Open playbook and leave it in Page
select Other !

<img width="1394" height="578" alt="image" src="https://github.com/user-attachments/assets/54f054f1-868f-4136-9aaf-22e9321cef43" />


3. lets check if the malware is quarantined/cleaned. by checking Log Management and Endpoint Security

4. checking Logs of the SRC address 

<img width="1514" height="613" alt="image" src="https://github.com/user-attachments/assets/16b94943-3457-4a3c-9687-3cb7f0107552" />
Nothing Suspecious !

* Now lets check END POINTS 
<img width="1528" height="736" alt="image" src="https://github.com/user-attachments/assets/188dea30-26d8-406c-b96a-6b64d09181fc" />

<img width="1363" height="757" alt="image" src="https://github.com/user-attachments/assets/26ff677b-39c8-464b-ab88-a0d86e26570d" />

after checking both LOGS AND END point i decide "Not Quaranteed"

5. its Virustotal time

<img width="1919" height="915" alt="image" src="https://github.com/user-attachments/assets/a140b9d3-9984-4f3a-afa0-a2144a5d9c10" />

after check with the file hash, virus total indicate that this file is a Trojan "Malicious file"

6. lets move to AnyRun

<img width="1919" height="895" alt="image" src="https://github.com/user-attachments/assets/785ed4e1-93a9-401b-b39d-e13e961325c1" />
<img width="1919" height="905" alt="image" src="https://github.com/user-attachments/assets/902c5b42-399c-4998-88d5-4644c0e75d0c" />

7. choise malicious
<img width="1192" height="687" alt="image" src="https://github.com/user-attachments/assets/a87f4265-d94b-4c61-993e-9f858017c3cf" />


8. Check If Someone Requested the C2 using Log managment section

<img width="1531" height="773" alt="image" src="https://github.com/user-attachments/assets/15c59e58-fae8-4466-a1c5-c5eb82a3927d" />
<img width="1084" height="599" alt="image" src="https://github.com/user-attachments/assets/9fbfa2c7-9473-4bd2-aac7-c01e728778e4" />


9. now lets contain the user machine! 

<img width="1500" height="721" alt="image" src="https://github.com/user-attachments/assets/a6e19e25-1d1c-41da-a423-5a4e10501ced" />

<img width="1919" height="903" alt="image" src="https://github.com/user-attachments/assets/d8adba85-1297-493b-84e0-504f06535b82" />
<img width="1919" height="903" alt="image" src="https://github.com/user-attachments/assets/c137f7f4-ec44-4858-9120-6492ad4e31ed" />


10. Choise True Positive
<img width="1107" height="565" alt="image" src="https://github.com/user-attachments/assets/793d80f0-6c5d-4fca-91e6-20987fb42e33" />

# END
