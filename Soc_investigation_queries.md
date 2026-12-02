# SOC Authentication Investigation Queries

## 1. Baseline event table

```spl
source="soc_windows_auth.csv"
| table timestamp event_id user source_ip status logon_type destination context
```
<img width="1001" height="363" alt="Screenshot 2026-12-02 105812" src="https://github.com/user-attachments/assets/178da1c0-1012-4567-95fa-272bdbf3319f" />

## 2. High-failure candidates

```spl
source="soc_windows_auth.csv" event_id=4625
| stats count AS failed_logons BY user source_ip
| where failed_logons>=5
| sort - failed_logons
```
<img width="1001" height="363" alt="Screenshot 2026-12-02 105812" src="https://github.com/user-attachments/assets/ec78b565-7004-4c86-9c3b-4149030a2362" />


## 3. Backup-service timeline

```spl
source="soc_windows_auth.csv" source_ip="192.0.2.10" user="backup_svc" (event_id=4624 OR event_id=4625)
| sort 0 timestamp
| table timestamp event_id user source_ip status logon_type destination context
```

## 4. Suspicious-source timeline

```spl
source="soc_windows_auth.csv" source_ip="203.0.113.77" user="alex" (event_id=4624 OR event_id=4625)
| sort 0 timestamp
| table timestamp event_id user source_ip status logon_type destination context
```
<img width="1001" height="363" alt="Screenshot 2026-12-02 105812" src="https://github.com/user-attachments/assets/a2c0f8bb-dac7-43aa-94a6-de0db2d6c05e" />
<img width="988" height="497" alt="Screenshot 2026-12-02 111343" src="https://github.com/user-attachments/assets/fcadabad-cba9-4082-9988-8996bf718f74" />
