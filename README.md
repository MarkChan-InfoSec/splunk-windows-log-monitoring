# splunk-windows-log-monitoring

A local blue-team SIEM lab built with Splunk Enterprise on a Windows host to ingest Windows Security Event Logs, detect suspicious authentication and account changes using SPL (Search Processing Language), and display results in a 3-panel triage dashboard. All hostnames, usernames, and sample exports are anonymized so anyone can reproduce the searches safely.

## Data Flow

```text
[Windows Security Event Log]
            │
            ▼  (Local Event Log Collection)
[Splunk Enterprise — index: lab_security]
            │
            ▼  (SPL Detection Queries)
[3-Panel SOC Monitoring Dashboard]
```
## Repository Structure
- `README.md` — Project overview, pipeline diagram, detection mapping, and reproduction steps.
- `docs/lab-setup.md` — Step-by-step Splunk configuration for creating `lab_security` and enabling Windows Security log collection.
- `queries/` — Numbered SPL detection files ordered from initial failed access (`01`) to account creation (`02`) and cleanup (`03`).
- `samples/windows_security_sample.csv` — Sanitized event export so reviewers can test the queries without configuring Windows logging.
- `screenshots/` — Numbered captures of the data input setup (`01`) and final monitoring dashboard (`02`).

## Detection Summary

| Event ID | Activity | Query File | Description |
| :--- | :--- | :--- | :--- |
| `4625` | Failed logon burst | `queries/01_failed_logons.spl` | Counts failed logons per account and source address, alerting at 3 or more attempts. |
| `4720` | Local account created | `queries/02_account_created.spl` | Lists newly created local accounts with timestamp, host, creator, and target user. |
| `4726` | Local account deleted | `queries/03_account_deleted.spl` | Tracks removed local accounts to confirm cleanup or flag unauthorized deletion. |


## How to Reproduce
1. Follow `docs/lab-setup.md` to create the `lab_security` index in Splunk Enterprise.
2. Upload `samples/windows_security_sample.csv` into `lab_security` (or enable Local Event Log Collection for **Security** on Windows).
3. Run each file inside `queries/` from Splunk **Search & Reporting**.

## Data Sanitization
Real machine names, account names, and private network details were replaced with placeholder values (`win-host-01`, `labadmin`) before committing.
--------------------------------------------------------------------------------------------------------------------------------------------------------------
## Lab Simulation
### Step 1: The local security log collection was turned on in Splunk

A new index is created
<img width="1917" height="923" alt="image" src="https://github.com/user-attachments/assets/5fb60ced-c6ad-443f-9b96-42fa33f6c20f" />

Next in data inputs, Local event log collection was selected
<img width="1900" height="922" alt="image" src="https://github.com/user-attachments/assets/b355fbec-184d-4a27-8c1d-9cf05c16bc5c" />

In the Select event logs, Choose Security
<img width="425" height="305" alt="image" src="https://github.com/user-attachments/assets/42a7810f-496d-4c0d-b019-9c171fad4397" />

The new index that was created which is lab_security is the selected index then the settings are saved.
<img width="590" height="240" alt="image" src="https://github.com/user-attachments/assets/b0f4b533-6a52-49c7-a561-277bb43f927a" />
<img width="1651" height="911" alt="image" src="https://github.com/user-attachments/assets/c0692c7d-d4ee-4d40-89ef-60708f4b5f8e" />

### Step 2: Generate the 3 Safe Test Events
On Windows Powershell run these three commands.

Trigger failed login events (Event ID 4625)
```
1..5 | ForEach-Object { net use \\localhost\IPC$ WrongPass123 /user:labtest 2>$null }
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fb813722-1384-43be-8571-78dc000f3e13" />
Create a temporary local user (Event ID 4720)
```
New-LocalUser -Name "labuser_temp" -NoPassword
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fbbcdbd4-0f74-4fb4-a18f-caa15d3ac940" />
Remove the temporary local user right away (Event ID 4726)
```
Remove-LocalUser -Name "labuser_temp"
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/798ff3da-b2fa-46d0-963b-bc0df92f8238" />

### Step 3: Verify Events & Save the 3 Dashboard Panels
In the left sidebar in the Apps category, choose Search & Reporting.
<img width="377" height="602" alt="image" src="https://github.com/user-attachments/assets/22866589-4acf-4f6d-a027-87f5d4ac89e6" />

<img width="1682" height="927" alt="image" src="https://github.com/user-attachments/assets/cce3f7a3-c6d1-40bc-b6d9-e4f40cfea398" />
In the time picker change last 24 hours to last 15 minutes
<img width="875" height="661" alt="image" src="https://github.com/user-attachments/assets/0c0b5a86-a476-4a6f-93ad-d14210cfb607" />
Paste this command in the serach bar
```
index=lab_security EventCode IN (4625, 4720, 4726)
| stats count by EventCode
```
<img width="546" height="131" alt="image" src="https://github.com/user-attachments/assets/9fdf76ac-2200-4d5d-a39c-fd4a21fe3b29" />
After clicking the serach icon, you should see the 3 eventcodes 
<img width="1917" height="925" alt="image" src="https://github.com/user-attachments/assets/c843d8a5-41d1-4b41-9e0f-190401fb5844" />

### Step 4: Build the 3 Dashboard Panels
Panel 1 — Failed Login Bursts (4625)
```
index=lab_security EventCode=4625
| stats count as failed_attempts by Account_Name, Source_Network_Address
| where failed_attempts >= 2
| sort - failed_attempts
```
<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/fe74bed9-1910-46a6-9a84-6801cde29b75" />
Save it as New Dashboard and give it a dashboard and panel title
-----------------------------------------------------------------------------------------------------------------------------------------------------
Panel 2 — Local Account Created (4720):
```
index=lab_security EventCode=4720
| table _time, host, SubjectUserName, TargetUserName
| sort - _time
```
<img width="1917" height="915" alt="Panel 2 Log" src="https://github.com/user-attachments/assets/a3e711ad-4995-4803-9ed3-569a1f19f440" />
Save it as Existing dashboard
-------------------------------------------------------------------------------------------------------------------------------------------------------
Panel 3 — Local Account Deleted (4726):
```
index=lab_security EventCode=4726
| table _time, host, SubjectUserName, TargetUserName
| sort - _time
```
<img width="1917" height="927" alt="Panel 3 Log" src="https://github.com/user-attachments/assets/f035bb50-9a4b-416c-9bf7-8b5c7a780612" />
Save it as Existing Dashboard
-------------------------------------------------------------------------------------------------------------------------------------------------------
## View SOC Log Monitoring
Go to the Dashboard and view the logs there all together

<img width="1917" height="925" alt="SOC Monitoring" src="https://github.com/user-attachments/assets/77bd5e0d-8780-45c9-a808-4ca68e3ace10" />







