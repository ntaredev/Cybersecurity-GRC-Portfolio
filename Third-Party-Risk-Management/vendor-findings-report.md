# Third Party Risk Findings Report - Bluebird Tech

## 1. Executive Summary
This report summarizes the findings of security reviews conducted on three critical vendors supporting **Bluebird Tech’s** identity verification operations:
1.  **Apex Cloud Services** (Cloud Service Provider)
2.  **National Registry Systems** (Identity Database Provider)
3.  **OmniMail Tech** (Email Service Provider)

The reviews evaluated vendor compliance, technical controls (encryption, networking), access management, and incident response readiness.

---

## 2. Vendor Security Findings & Gaps

### Vendor 1: Apex Cloud Services
*   **Service Provided**: Cloud hosting infrastructure, database clusters, and server backups.
*   **Criticality**: High (Hosts the core customer database and API code).
*   **Assigned Risk Score**: **High**
*   **Security Assessment Findings**:
    *   Holds current ISO/IEC 27001:2022 and SOC 2 Type II (dated within the last 12 months) certifications.
    *   Enforces strong access controls, MFA, and AES-256 KMS key encryption at rest.
*   **Identified Gaps**:
    *   Infrastructure event log retention is configured for 90 days, which is insufficient for regulatory compliance audits requiring 365-day retention.
*   **Remediation Recommendation**:
    *   Configure cloud logging groups to retain infrastructure logs for a minimum of 365 days.

### Vendor 2: National Registry Systems
*   **Service Provided**: Government-linked identity and biometric database query access.
*   **Criticality**: High (Critical path for digital identity verification queries).
*   **Assigned Risk Score**: **Medium**
*   **Security Assessment Findings**:
    *   Integrates via site-to-site IPSec VPN tunnels with strict IP-whitelisting.
    *   No formal SOC 2 audit is available, but the system is bound by national data protection commissioner regulations.
*   **Identified Gaps**:
    *   Query APIs do not record the individual Bluebird Tech operator ID submitting the query, limiting user accountability and audit tracking.
*   **Remediation Recommendation**:
    *   Modify API payload schemas to include unique operator identifiers in query headers, enabling complete transactional auditing.

### Vendor 3: OmniMail Tech
*   **Service Provided**: Automated email templates, system notifications, and mailing lists.
*   **Criticality**: Low (Processes basic contact details; does not handle biometric data).
*   **Assigned Risk Score**: **Low**
*   **Security Assessment Findings**:
    *   Full support for email security standards (SPF, DKIM, DMARC) with a "reject" policy.
    *   Basic security policies are documented.
*   **Identified Gaps**:
    *   Email address logs and delivery histories are retained indefinitely on the vendor's platform.
*   **Remediation Recommendation**:
    *   Implement an automated data retention rule to purge customer email logs from the provider's platform after 90 days.
