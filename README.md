\# Security Assessment \& Cybersecurity Audit Report



This project presents a structured cybersecurity audit conducted as part of a 7-month hands-on cybersecurity bootcamp.



It focuses on evaluating the security posture of a simulated enterprise environment by identifying vulnerabilities, analyzing risks, and proposing practical improvements aligned with industry standards and best practices.



The work reflects a hands-on approach to cybersecurity, combining technical analysis with risk-based thinking and security governance awareness.



\---



\## 🧠 Project Objective



The main objective of this audit was to simulate a real-world security assessment of an enterprise-like environment and evaluate:



\- How secure the network architecture is

\- Whether proper segmentation and access controls are in place

\- The level of visibility and monitoring available

\- The overall exposure to potential threats



This project emphasizes not only identifying technical issues but also understanding their \*\*security impact in a real operational context\*\*.



\---



\## 🔍 Scope of the Audit



The assessment covered the following domains:



\### 🔹 Network Security

\- Network architecture design

\- VLAN segmentation

\- Traffic flow between network zones



\### 🔹 Access Control

\- Authentication mechanisms

\- User access restrictions

\- Administrative access security



\### 🔹 System Security

\- Secure configuration practices

\- Use of secure vs insecure protocols

\- Device hardening status



\### 🔹 Monitoring \& Logging

\- Logging capabilities

\- Incident visibility

\- Detection readiness



\### 🔹 Governance \& Compliance

\- Alignment with ISO 27001 / ISO 27002 principles

\- Basic NIS2 considerations

\- Security policy and process maturity



\---



\## 🔍 Key Findings



The audit revealed several important security weaknesses:



\### ⚠️ 1. Weak Network Segmentation

Although VLANs were implemented, inter-VLAN communication was not sufficiently restricted, increasing the risk of lateral movement between network segments.



\### ⚠️ 2. Lack of Monitoring \& Logging

The environment lacked centralized logging and real-time monitoring mechanisms, reducing the ability to detect and respond to security incidents.



\### ⚠️ 3. No Patch Management Process

Systems were not subject to a structured patching or update strategy, leaving potential vulnerabilities unaddressed.



\### ⚠️ 4. Insecure Protocol Usage

Legacy protocols such as Telnet and FTP were identified, exposing sensitive data and credentials to potential interception.



\### ⚠️ 5. Missing Security Governance

There was no defined framework for change management, role separation, or security policy enforcement.



\### ⚠️ 6. Limited Configuration Baseline

Devices were not aligned with security hardening standards or baseline configurations (e.g., CIS benchmarks).



\---



\## 📊 Risk Assessment Summary



Overall, the environment presents a \*\*medium to high security risk exposure\*\*, primarily driven by:



\- Lack of visibility into security events

\- Weak enforcement of segmentation and access control

\- Absence of structured security processes



While the infrastructure is functional, it lacks several key controls required for a secure and resilient enterprise environment.



\---



\## 🛠️ Recommendations



Based on the findings, the following improvements are recommended:



\### 🔹 Network Security Improvements

\- Enforce strict VLAN isolation using ACLs or firewall rules

\- Restrict unnecessary inter-network communication



\### 🔹 Monitoring \& Detection

\- Implement centralized logging (SIEM solution)

\- Enable real-time alerting for suspicious activities



\### 🔹 System Hardening

\- Replace insecure protocols (Telnet → SSH, FTP → SFTP)

\- Apply secure configuration baselines across all devices



\### 🔹 Patch \& Vulnerability Management

\- Establish a structured patch management process

\- Regularly update firmware and system components



\### 🔹 Governance \& Policy

\- Define security roles and responsibilities

\- Implement change management procedures

\- Establish formal security policies



\---



\## 🏗️ Methodology



The audit was conducted using a structured approach:



1\. Environment analysis

2\. Identification of assets and network structure

3\. Security control evaluation

4\. Risk identification and classification

5\. Recommendation of improvements



The analysis was guided by best practices from:



\- ISO/IEC 27001 / 27002

\- NIS2 Directive principles

\- General cybersecurity frameworks



\---



\## 🚀 What This Project Demonstrates



This project demonstrates the ability to:



\- Analyze enterprise network security posture

\- Identify and prioritize cybersecurity risks

\- Understand the relationship between configuration and security exposure

\- Translate technical issues into business/security impact

\- Propose realistic and actionable security improvements



\---



\## 🧠 Key Learning Outcomes



\- Practical understanding of security auditing processes

\- Awareness of enterprise security architecture principles

\- Experience in identifying real-world security misconfigurations

\- Ability to think in terms of risk rather than just technical issues

\- Familiarity with compliance-driven security frameworks



\---



\## 📄 Full Report



The complete 46-page audit report is available in:



`/report/security\_audit\_report.pdf`



This document contains detailed analysis, configurations, and extended findings.



\---

