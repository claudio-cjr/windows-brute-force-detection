# Windows Brute Force Detection Lab



## Overview



This project demonstrates the detection and investigation of repeated Windows authentication failures using Wazuh SIEM.



A custom correlation rule was created and validated through a controlled authentication test in a local lab environment.



## Objectives



- Monitor Windows authentication events.

- Identify failed logon attempts using Windows Security Event ID `4625`.

- Correlate repeated authentication failures for the same account.

- Create and validate a custom Wazuh detection rule.

- Map the detection to MITRE ATT&CK.

- Document the investigation and preserve supporting evidence.



## Lab Environment



- Windows endpoint: `UAI-ARK358389`

- Ubuntu Server running Wazuh SIEM

- Wazuh Windows agent

- Windows Security Event Logs

- Sysmon



## Detection Logic



The custom Wazuh rule `100100` detects repeated authentication failures:



| Setting | Value |

|---|---|

| Rule ID | `100100` |

| Alert level | `10` |

| Frequency | 5 events |

| Time window | 120 seconds |

| Correlation field | Target username |

| Base rule | `60122` |

| Windows Event ID | `4625` |

| MITRE ATT&CK | `T1110 â€“ Brute Force` |



## Validation



A controlled test was performed using the local lab account `soc_lab`.



Five failed authentication attempts were generated within the configured time window. Wazuh successfully triggered the custom rule `100100`.



The resulting alert confirmed that the correlation rule was working as expected.



## Evidence



- `screenshots/03-brute-force-detection-alert.png`

- `docs/investigation-report.md`

- `rules/local_rules.xml`



## Conclusion



This lab demonstrates Windows authentication monitoring, event collection, custom rule development, event correlation, and brute force detection using Wazuh.



The detection was validated in a controlled environment and documented as a practical SOC / Blue Team exercise.



## Author



Claudio Junior



Blue Team | SOC | Cybersecurity


