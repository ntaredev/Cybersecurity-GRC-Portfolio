# NIST CSF Gap Assessment Report - Bluebird Tech

## 1. Executive Summary
This report summarizes the cybersecurity posture and maturity gaps identified at **Bluebird Tech** against the NIST Cybersecurity Framework (CSF) 2.0 core functions. Bluebird Tech operates a high-stakes biometric identity verification platform, making the security of its infrastructure, code, and customer data paramount.

The assessment evaluated 15 key controls across the six CSF functions: **Govern, Identify, Protect, Detect, Respond, and Recover**. 

### Maturity Status Summary
*   **Fully Implemented**: 5 controls
*   **Partially Implemented**: 8 controls
*   **Not Implemented**: 2 controls

---

## 2. Key Findings & Security Gaps

### Govern (GV) & Identify (ID)
*   **GV.RM-01 (Risk Management Policy)**: The overall risk policy framework is drafted but remains unapproved. GRC processes are operated on a de-facto basis without formal executive mandate.
*   **ID.AM-01 (Asset Inventory Management)**: While cloud instances and physical employee laptops are tracked, database nodes and server volumes containing sensitive biometric data are not dynamically cataloged, leading to potential tracking gaps.

### Protect (PR)
*   **PR.AA-01 (Administrative Access Control)**: Bluebird Tech uses standard app-based MFA for administrative accounts. However, this is vulnerable to sophisticated session-hijacking and phishing attacks. Administrative access to the cloud environment requires hardware-based keys (e.g. FIDO2) to meet current industry standards.
*   **PR.AT-01 (Security Training)**: Security training is completed only during employee onboarding. No regular simulated phishing campaigns or recurrent refresher modules are administered.

### Detect (DE)
*   **DE.CM-01 (Central Security Monitoring)**: This is the most critical gap. There is no security information and event management (SIEM) system or central logging platform. System logs are scattered across local systems and cloud services, preventing active threat detection.
*   **DE.CM-02 (API Endpoint Monitoring)**: The identity verification API lacks automated, rule-based web application firewall (WAF) rate limits. It is vulnerable to automated credential-stuffing or volumetric scraping.

### Respond (RS) & Recover (RC)
*   **RS.RP-01 (Incident Response Testing)**: The Incident Response plan is drafted, but has never been tested in a simulated tabletop environment, creating risk of operational confusion during an active breach.
*   **RS.CO-01 (Breach Communication Plan)**: Roles and procedures for reporting data breaches to East African regulatory authorities (such as local data protection offices) are not codified.
*   **RC.CO-01 (Lessons Learned)**: Post-incident reviews are performed on an ad-hoc basis, lacking standard lessons-learned templates or systematic feedback into security policies.

---

## 3. Prioritized Remediation Roadmap (90-Day Plan)

To transition from a reactive to an active security posture, Bluebird Tech will execute the following remediation actions:

### Phase 1: Days 1–30 (High Priority)
*   **API Security**: Deploy cloud WAF rate limits and bot-protection rules (DE.CM-02).
*   **Access Control**: Procure and distribute FIDO2 keys for all cloud system administrators (PR.AA-01).
*   **Governance**: Obtain formal approval and distribution of the GRC Risk Management policy (GV.RM-01).

### Phase 2: Days 31–60 (Medium Priority)
*   **Log Centralization**: Aggregate critical cloud and application logs into basic centralized monitoring dashboards (DE.CM-01).
*   **Incident Response Tabletop**: Run a tabletop exercise simulating a biometric database compromise to test response readiness (RS.RP-01).
*   **Asset Discovery**: Enable automated asset tracking tools within the cloud environment (ID.AM-01).

### Phase 3: Days 61–90 (Low/Ongoing Priority)
*   **Phishing Simulations**: Deploy a simulated phishing program and roll out annual refresher training (PR.AT-01).
*   **Regulator Notification**: Establish formal communication workflows for external data protection regulatory notifications (RS.CO-01).
*   **Lessons Learned**: Adopt a standard post-incident review template and integrate it into the ticketing workflow (RC.CO-01).
