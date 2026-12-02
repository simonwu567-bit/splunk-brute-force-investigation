# splunk-brute-force-investigation
Overview
This project demonstrates a security investigation using Splunk Cloud Platform to analyze synthetic Windows authentication events and identify potential account compromise.

I investigated failed and successful Windows authentication activity, correlated Event ID 4625 (failed logon) with Event ID 4624 (successful logon), and evaluated suspicious account activity to distinguish a likely compromise from a false positive.

The investigation resulted in a high-severity, likely compromise finding involving the account alex, while identifying backup_svc as a false positive.

##Objectives
Build a searchable SIEM dataset from Windows authentication logs.
Identify suspicious patterns of failed authentication attempts.
Correlate failed and successful login events.
Investigate potentially compromised accounts.
Distinguish malicious activity from legitimate service-account behavior.
Create a Splunk investigation dashboard.[Uploading incident_report.md…]()

