# LetsDefend SOC Walkthrough - SOC282 - Phishing Alert
# EventID: 257 - SOC282 Deceptive Mail Detected 
 
## LETS START

<img width="1456" height="616" alt="image" src="https://github.com/user-attachments/assets/6e322871-316b-4c39-ad48-87b3c74adf4c" />
<img width="1351" height="544" alt="image" src="https://github.com/user-attachments/assets/3197eab1-9e3a-4b09-8f16-70877cd735d4" />

* As we can see, there is a phishing email alert. Let’s check it more closely.




## Keep the playbook in a new tab because it shows us the steps to solve this lab 

<img width="1304" height="668" alt="image" src="https://github.com/user-attachments/assets/3deb7b9b-5223-4f01-9fe1-8d526a697cdc" />

we should answer the playbook Questions 
* When was it sent?
* What is the email's SMTP address?
* What is the sender address?
* What is the recipient address?
* Is the mail content suspicious?
* Are there any attachment?




## in the alert we have the SMTP Address 

<img width="1319" height="673" alt="image" src="https://github.com/user-attachments/assets/4012c994-8066-47da-9141-2a81d3becefa" />

its 103.80.134.63




## Now we enter the Email Security section from the left sidebar to check the email content 

<img width="1893" height="648" alt="image" src="https://github.com/user-attachments/assets/c256fc6a-45dd-4bc3-b4c9-75d8ecfe051e" />
<img width="1592" height="771" alt="image" src="https://github.com/user-attachments/assets/25c661d6-f922-4bf0-88d9-f9d99eaf5a36" />

* Now we have the date the email was received and the content of the email.
* It includes an attached file, along with the sender and recipient addresses.





## Now let’s check if the attached file is malicious or not

* We download it (the password is "infected").

* After extracting it, Windows Defender shows that it is a malicious file.

* It says the file is a backdoor virus.

<img width="1919" height="842" alt="9" src="https://github.com/user-attachments/assets/8d101dd8-7027-473b-bb69-ef4380b535cc" />

* If we upload the file to [virustotal](https://www.virustotal.com/) it shows that it is malicious software classified as a trojan.




## Now we have all the information we need. Let’s start closing the alert

<img width="1039" height="568" alt="image" src="https://github.com/user-attachments/assets/404639d5-8d4f-4a25-a5e2-790b826e3da6" />
<img width="1031" height="675" alt="image" src="https://github.com/user-attachments/assets/69983e31-1d27-4772-bd39-77abe3b47f19" />
<img width="1056" height="455" alt="image" src="https://github.com/user-attachments/assets/4a7556ec-cadc-41ec-b47e-ea3faacb60ef" />





## Let’s delete the email from the customer’s mailbox 
<img width="1048" height="441" alt="image" src="https://github.com/user-attachments/assets/6342cf52-f4cb-4a3b-8421-cefc214c3168" />

* Click the delete button in the top right corner. 

<img width="1515" height="674" alt="image" src="https://github.com/user-attachments/assets/3d9d3081-f81f-4b09-a3f3-2b1ea41bead8" />
<img width="1027" height="563" alt="image" src="https://github.com/user-attachments/assets/6d45aa2b-b7be-4033-9935-911aac867586" />

## Let’s contain the user’s machine
<img width="1028" height="451" alt="image" src="https://github.com/user-attachments/assets/af98b1f5-34ba-491c-8356-eabd07017da5" />


## Go to the "EDR" page and contain the user’s machine

* Go to the EDR page and contain the user’s machine by searching for the victim’s address 172.16.20.3.
<img width="1397" height="672" alt="image" src="https://github.com/user-attachments/assets/9a7a47a9-bc14-4d81-b68e-816983a9352c" />

<img width="1031" height="785" alt="image" src="https://github.com/user-attachments/assets/1b9cd47c-99aa-4a52-8a05-8be6c91ca994" />

<img width="1022" height="595" alt="image" src="https://github.com/user-attachments/assets/0a56364d-93fc-4b7d-89f6-1f6ed74d6e78" />

* true positive alert
<img width="1038" height="510" alt="image" src="https://github.com/user-attachments/assets/1ca1f0a0-ba12-41f9-8fb3-f839a6114af9" />

# END
