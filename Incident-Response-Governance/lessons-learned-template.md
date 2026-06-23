# Incident Post-Mortem & Lessons Learned Report

## 1. Incident Metadata
*   **Incident ID**: INC-YYYY-XXXX
*   **Incident Title**: [Insert Incident Title]
*   **Incident Severity Level**: Low | Medium | High | Critical
*   **Date & Time of Detection**: YYYY-MM-DD HH:MM UTC
*   **Date & Time of Closure**: YYYY-MM-DD HH:MM UTC
*   **Incident Coordinator**: [Name / Role]
*   **Post-Mortem Review Date**: YYYY-MM-DD

---

## 2. Executive Summary
Provide a high-level summary of the incident, including what happened, the systems affected, and the business or data privacy impact:
> *[Insert Summary Here]*

---

## 3. Timeline of Events
Record the chronological sequence of events from initial detection to final resolution:
*   **YYYY-MM-DD HH:MM**: Alert triggered or anomaly detected.
*   **YYYY-MM-DD HH:MM**: Incident coordinator assigned; triage initiated.
*   **YYYY-MM-DD HH:MM**: Containment actions executed (e.g., host isolated, credentials revoked).
*   **YYYY-MM-DD HH:MM**: Threat eradicated and vulnerability patched.
*   **YYYY-MM-DD HH:MM**: Systems restored and verified; incident closed.

---

## 4. Root Cause Analysis (RCA)
Describe the technical or process vulnerability that allowed the incident to occur (use the 5-Whys methodology if applicable):
> *[Insert Technical Root Cause Here]*

---

## 5. Evaluation of Response Effectiveness
Analyze the performance of the Incident Response Team and the utility of the Incident Response Plan:
### What Went Well?
*   *Example: Rapid triage by the Security Analyst within the SLA window.*
*   *Example: Backup restore verified successfully within 1 hour.*

### What Went Wrong / Areas for Improvement?
*   *Example: Communication delay in notifying the Legal Advisor of potential PII exposure.*
*   *Example: Lack of automated containment scripts forced manual intervention.*

---

## 6. Action Items & Remediation Plan
List the specific tasks required to prevent recurrence and improve future response capabilities:

| Action Item ID | Description | Priority (H/M/L) | Assigned Owner | Target Completion Date | Status (Open/Closed) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ACT-01 | [e.g., Update firewall rules to throttle API queries] | High | IT Manager | YYYY-MM-DD | Open |
| ACT-02 | [e.g., Roll out FIDO2 hardware tokens to administrative team] | High | IT Support | YYYY-MM-DD | Open |
| ACT-03 | [e.g., Schedule tabletop exercise simulating database breach] | Medium | Security Analyst | YYYY-MM-DD | Open |
