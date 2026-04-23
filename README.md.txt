# Mini SOC Lab – Splunk Security Monitoring Project

## Overview

This project simulates a real-world Security Operations Center (SOC) environment using Splunk to monitor, detect, and analyze brute-force SSH login attacks from Linux authentication logs.

The lab demonstrates core SOC analyst responsibilities including log ingestion, threat detection, investigation, and alerting.

---

## Tools & Technologies

* Splunk Enterprise 10.2.1
* Simulated Linux authentication logs
* Regex (for field extraction)
* Basic Python (attack simulation)

---

## Project Workflow

1. Log generation (simulated SSH authentication logs)
2. Log ingestion into Splunk
3. Field extraction using regex
4. Brute-force attack detection
5. Investigation of attacker behavior
6. Dashboard creation for monitoring
7. Alert configuration for incident response

---

## Detection Logic

### Brute Force Detection

Identifies repeated failed login attempts from the same IP address.

```
index=main "Failed password"
| rex "from (?<ip>\d+\.\d+\.\d+\.\d+)"
| stats count by ip
| where count > 3
```

---

### Attack Timeline Analysis

Tracks failed login attempts over time.

```
index=main "Failed password"
| rex "from (?<ip>\d+\.\d+\.\d+\.\d+)"
| timechart count by ip
```

---

### Top Attacker Identification

Highlights the most active attacking IP addresses.

```
index=main "Failed password"
| rex "from (?<ip>\d+\.\d+\.\d+\.\d+)"
| stats count by ip
| sort -count
```

---

### Possible Account Compromise Detection

Detects scenarios where multiple failed login attempts are followed by a successful login.

```
index=main ("Failed password" OR "Accepted password")
| rex "from (?<ip>\d+\.\d+\.\d+\.\d+)"
| transaction ip maxspan=10m
```

---

## Dashboard

A SOC-style dashboard was created to monitor:

* Top attacking IP addresses
* Failed login attempts over time
* Overall attack activity

---

## Alerting

An alert was configured in Splunk to detect brute-force attacks:

* Trigger condition: More than 3 failed login attempts from a single IP
* Type: Scheduled alert
* Frequency: Every 5 minutes

---

## Screenshots

### Data Ingestion

![Data Ingestion](screenshots/01_data_ingestion.png)

---

### IP Extraction

![IP Extraction](screenshots/02_ip_extraction.png)

---

### Brute Force Detection

![Brute Force Detection](screenshots/03_bruteforce_detection.png)

---

### Dashboard View

![Dashboard](screenshots/05_dashboard_view.png)

---

### Alert Setup

![Alert Setup](screenshots/06_alert_setup.png)

---

## Investigation & Analysis

### Top Attacking IP Addresses

This analysis identifies the most aggressive source IPs responsible for repeated failed login attempts.

![Top Attacking IPs](screenshots/07_top_attacking_ips.png)

---

### Possible Account Compromise Detection

This analysis highlights a sequence where multiple failed login attempts are followed by a successful login, indicating a potential brute-force compromise.

![Possible Compromise](screenshots/08_possible_compromise.png)

---

## Skills Demonstrated

* SIEM log analysis using Splunk
* Threat detection and monitoring
* Brute-force attack identification
* Log parsing using regex
* Security alert configuration
* Basic incident investigation

---

## Key Takeaway

This project demonstrates the practical workflow of a SOC analyst — from ingesting logs and detecting threats to investigating attacker behavior and setting up monitoring systems.

---

## Future Improvements

* MITRE ATT&CK framework mapping
* Integration with Wazuh SIEM
* Real-time email alerting
* Expanded attack simulations (multiple attack types)

