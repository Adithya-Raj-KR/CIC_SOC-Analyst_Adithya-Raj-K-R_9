# Day 9 – Real Incident Case Study (Brute Force Attack)

## Overview
This project focuses on analyzing a real-world style brute force attack using log data and applying SOC investigation techniques.

---

## Scenario
Multiple failed login attempts were detected from a single IP address, followed by a successful login, indicating a possible account compromise.

---

## Key Analysis
- Repeated failed login attempts from the same IP  
- Successful login after multiple failures  
- Attack identified as a brute force attack  
- Result: Unauthorized access to user account  

---

## SOC Workflow
- L1: Detects alert and identifies suspicious activity  
- L2: Investigates logs, confirms attack, and responds  
- L3: Improves detection rules and prevention mechanisms  

---

## Response Actions
- Block suspicious IP address  
- Reset compromised account password  
- Monitor system activity  

---

## Prevention
- Enable account lockout policy  
- Use multi-factor authentication (MFA)  
- Enforce strong password policies  
- Continuous monitoring using SIEM  

---

## Conclusion
This case study demonstrates how log analysis helps detect attacks, assess impact, and respond effectively in real-world SOC environments.

---

## Author
Adithya Raj K R  
