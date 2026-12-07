\# Investigation Report – Windows Brute Force Detection



\## 1. Incident Overview



\*\*Incident:\*\* Possible Windows Brute Force Attack  

\*\*Severity:\*\* High (Wazuh Level 10)  

\*\*Target Account:\*\* `soc\_lab`  

\*\*Endpoint:\*\* `UAI-ARK358389`  

\*\*Detection Date:\*\* December 7, 2026  

\*\*Status:\*\* Successfully detected in a controlled lab environment.



\## 2. Objective



Validate the detection of multiple failed Windows authentication attempts using Wazuh SIEM and a custom correlation rule.



\## 3. Evidence Collected



Windows Security Event ID `4625` was collected through the Wazuh Windows agent.



Observed event details:



\- Event ID: `4625`

\- Target username: `soc\_lab`

\- Logon type: `2` (Interactive)

\- Failure status: `0xc000006d`

\- Failure substatus: `0xc000006a`

\- Source address: `::1` (localhost)

\- Decoder: `windows\_eventchannel`



\## 4. Detection Logic



A custom Wazuh rule was created:



\- Rule ID: `100100`

\- Severity level: `10`

\- Frequency: `5`

\- Timeframe: `120 seconds`

\- Correlation: Same target username

\- MITRE ATT\&CK: `T1110 – Brute Force`



The rule correlates five failed authentication events for the same account within 120 seconds.



\## 5. Detection Result



The controlled test successfully generated five failed authentication events for the `soc\_lab` account.



Wazuh triggered custom rule `100100`, confirming that the correlation logic worked as expected.



\## 6. Conclusion



The lab successfully demonstrated Windows authentication monitoring, event collection, custom rule creation, event correlation, and brute force detection using Wazuh.



\*\*Final result:\*\* Successful detection of a controlled brute force simulation.



\## 7. Evidence Files



\- `screenshots/03-brute-force-detection-alert.png`



\## 8. MITRE ATT\&CK Mapping



\- Tactic: Credential Access

\- Technique: T1110 – Brute Force

