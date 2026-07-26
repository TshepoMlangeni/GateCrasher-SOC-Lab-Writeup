# GateCrasher: SOC Analyst Challenge Lab

## 🛡️ Objective
As a SOC Analyst for the Hacksmarter SOC, I investigated an incident involving an exposed FortiGate appliance. The objective was to triage incoming alerts, pivot through evidence logs to confirm malicious activity, escalate the confirmed threat, and draft a comprehensive incident report.

## 📖 Scenario Overview
An exposed FortiGate appliance was targeted by an AI-augmented brute-force tool. The attacker successfully obtained valid administrator credentials, originating from a TOR exit IP. Following initial access, the threat actor interacted with the configuration API, exfiltrated the complete system configuration, and established persistence by creating a rogue admin account.

## 🔍 Attack Chain Analyzed
*   **Initial Access:** AI-augmented brute-force attack against the appliance.
*   **Execution & Credential Access:** Successful admin login originating from a known TOR exit IP.
*   **Discovery & Collection:** Threat actor read the configuration API and exfiltrated the full system configuration.
*   **Persistence:** Creation of a persistent, unauthorized administrator account.

## 🛠️ Steps Taken (Incident Response Lifecycle)
### 1. Alert Triage
*   *Detail how you initially identified the brute-force alerts and the TOR exit IP.*
### 2. Log Analysis & Pivoting
*   *Explain how you navigated the evidence logs to trace the attacker's actions from the initial login to the API interaction.*
### 3. Escalation & Eradication Strategy
*   *Describe the steps taken to confirm the malicious nature of the activity and how the threat was escalated for remediation (e.g., disabling the rogue account, blocking the TOR IP, resetting credentials).*
### 4. Reporting
*   *Summarize the final incident report findings.*

## 🧠 Key Learnings
*   Experience in tracing an attack from initial access to persistence within a simulated SOC environment.
*   Practical application of log pivoting and alert triage.
*   Identifying indicators of compromise (IOCs) such as TOR exit nodes and unauthorized API queries.

## 📁 Repository Contents
*   `Incident_Report.pdf`: (Upload the final incident report you completed for the lab).
*   *(Optional: Add folders for any scripts, sanitized log snippets, or screenshots you took during the investigation).*
