# Splunk Lab Setup Notes

Quick setup steps used to configure Splunk Enterprise on a Windows host (`win-host-01`) for local Security Event Log collection.

## 1. Start the Splunk Service
Open Administrator Command Prompt and verify `Splunkd` is running:

cmd net start Splunkd sc query Splunkd    
Open Splunk Web at http://localhost:8000 and sign in.

## 2. Create the Dedicated Index

1. Go to **Settings > Indexes > New Index.**
2. Set Index Name to **lab_security** and click Save.

## 3. Enable Local Security Event Log Collection

1. Go to **Settings > Data inputs > Local event log collection.**
2. Select **Security** under Select Event Logs.
3. Set Index to **lab_security** and click Save.

## 4. Test With Sanitized Sample Data

To reproduce the queries without live Windows logs, go to Settings > Add Data > Upload, select samples/windows_security_sample.csv, route it into lab_security, and run the .spl files inside queries/.
4. Click **Commit changes...**, then **Commit changes** in the popup.

Once `queries/01_failed_logons.spl`, `queries/02_account_created.spl`, `queries/03_account_deleted.spl`, `samples/windows_security_sample.csv`, and `docs/lab-setup.md` are all in place, remove the unused `screenshots/` bullet from `Repository Structure` in `README.md` (since your screenshots are already embedded right inside `README.md`) so there are zero missing folders left.
