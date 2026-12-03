# NETWORK-WALKS---WEEK-4---MEDIROZAL-

## LIABILITY DISCLAIMER
This was done strictly with my personal devices and systems and I was given official authorization before engaging in this work. These resources are all exclusively used for research purposes. Nothing from here should be used against the law. The instructor, the authors, or Networkwalks are not responsible for what you do with this information. Every action you take is your responsibility. A criminal record, heavy legal fines, loss of job, and criminal charges are all possible outcomes of misuse of the information provided here. Most countries prohibit unauthorized access, even when no harm is done.


## INTRODUCTION
This report includes using multiple Kali Linux tools to footprint the Medizoral.com domain (W4-PM1) and using John The Ripper to extract sensitive information like the document hashes.  Together, with this modules:  including the reconnaissance and the password hashing phase, I have successfully illustrated how an attacker proceeds to obtaining sensitive company data . I'm in the fourth week of my ongoing internship at Networkwalks. All commands were executed on a Windows computer running Kali Linux, SQL and AI. The precise command used, the outcome I saw, a screenshot as proof, and a brief explanation of the significance of the discovery from the perspective of an attacker are all included in each step below.


## TOOLS USED
The following are the tools used in this work 
### Tools Incorporated

Below is a table list of each tool used in the course of my research and report.

| Tools | Purpose |
| :--- | :--- |
| **Kali Linux and Windows** | Operating systems utilized in reconnaissance operations |
| **Networkwalks hash calculator** | For extracting the document hashes |
| **Networkwalks Paaswork cracker** | To expose the document password into a readable text . |
| **WGET** | To download files from the directory |
| **QPDF** | used to inspect, modify, decrypt, and repair PDF files. |
| **Chrome** | To access Medizoral hospital website. |
| **Gobuster** | To scan for hidden files in the Medizoral website


## ACTIVITIES CARRIED OUT
I performed reconnaissance on the medizoral.com domain using six Kali Linux tools: curl,WGET and QPDF. Each tool was used to collect a different type of information about the target.

I began by locating the domain's name servers and obtaining publicly available domain registration information using WHOIS. The results provided information about domain registration and hosting 

I further used WGET to download the PDFs after getting access to it 

Additionally, I used Gobuster to scan for hidden files.

## ISSUES EXPERIENCED IN THE PROCESS 
1) I couldn’t run the website effectively via chrome on Kali Linux because my network was disconnected due to the previous static IP configuration I did on my Kali Virtual machine. It had to be changed to dynamic (DHCP). I resolved it using this code :
## Reset Wired Connection to DHCP

Run these commands in the terminal to clear static IP settings and switch back to automatic DHCP:

```bash
sudo nmcli con mod "Wired connection 1" ipv4.method auto ipv4.addresses "" ipv4.gateway ""
sudo nmcli con up "Wired connection 1"
```



##  Summary of my findings 

| # | Vulnerability | Location | Risk |
| :--- | :--- | :--- | :--- |
| **1** | List of usernames on the login page | `patient/login.php`| 🔵 **Medium** |
| **2** | SQL injection login bypass | `patient/login.php`  | 🔴 **Critical** |
| **3** | Accessible encrypted PDFs following a login bypass | `patient/reports/`  | 🟠 **High** |
| **4** | Wordlist-crackable weak PDF passwords | `patient_report_*.pdf` | 🟠 **High** |
| **5** |Directory listing enabled but forgotten backup folder | `old/` |  🔵 **Medium** |
| **6** | Shareholder information and confidential employee salaries in plain text | `old/mediroza_db_backup_2019.sql`  | 🔴 **Critical** |


## Recommendations
Username enumeration: When a username and password are entered incorrectly, the same error message is displayed.Never disclose which one didn't work. 



• SQL injection: Make use of prepared statements or parameterized queries. Never use raw data when creating SQL queries.
input from the user.


• PDF access control: Keep PDFs behind appropriate access controls or outside of the web root. Make use of powerful
distinct passwords for every file.


• PDF metadata: Before distributing patient files, remove all metadata. Exiftool -all= filename.pdf can be used to
tidy files.


• Backup exposure and directory listing: Turn off directory listing for every folder. Take out or move outdated backup documents. Database backups should never be kept in a public web folder.


## EVIDENCES COLLECTED
<img width="614" height="472" alt="IMG_8323" src="https://github.com/user-attachments/assets/744abf11-d3dd-466d-adb3-bd45fd346f3f" />

<img width="818" height="465" alt="IMG_8324" src="https://github.com/user-attachments/assets/aa024115-cba2-4d35-8371-1961c0d49115" />

<img width="658" height="509" alt="IMG_8325" src="https://github.com/user-attachments/assets/80eefe66-e09a-4f47-9124-98e3194e1cb9" />

<img width="633" height="477" alt="IMG_8326" src="https://github.com/user-attachments/assets/8e518b3e-f825-4a6c-8061-7a038295383a" />

<img width="604" height="467" alt="IMG_8327" src="https://github.com/user-attachments/assets/20178d63-3009-4e95-b493-3f58202f91b9" />

<img width="627" height="462" alt="IMG_8328" src="https://github.com/user-attachments/assets/074ef07a-fa52-4e29-a3e2-f689c69a5809" />

<img width="639" height="512" alt="IMG_8329" src="https://github.com/user-attachments/assets/5771eb56-e54a-4d47-ae4d-831390e1ab9c" />

<img width="627" height="477" alt="IMG_8331" src="https://github.com/user-attachments/assets/7de6ffc2-c602-48f2-96a1-451376693ba1" />

<img width="645" height="1398" alt="IMG_8330" src="https://github.com/user-attachments/assets/499a1ce6-1f92-4d94-996a-13e554a6177a" />


