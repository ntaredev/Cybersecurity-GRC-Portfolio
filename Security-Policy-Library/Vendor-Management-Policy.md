# Bluebird Tech - Third Party Vendor Management Policy

## 1. Purpose
This policy establishes guidelines for identifying, assessing, and managing cybersecurity risks introduced by third-party vendors, suppliers, and SaaS providers who support Bluebird Tech operations.

---

## 2. Scope
This policy applies to all external vendors who store, process, or transmit Bluebird Tech data, or connect directly to corporate network subnets and cloud environments.

---

## 3. Policy Specifications

### Vendor Risk Classification
All vendors must be categorized into one of three risk tiers based on data sensitivity and operational criticality:
*   **High Risk**: Vendors that access or store Restricted data (e.g., biometrics, national IDs) or whose downtime halts core operations.
*   **Medium Risk**: Vendors that access Confidential data or support important but non-critical business processes.
*   **Low Risk**: Vendors that access only Public/Internal data and have no access to production networks.

### Pre-Onboarding Security Assessments
*   **Mandatory Reviews**: Before signing a contract, all High and Medium risk vendors must complete a **Third-Party Security Questionnaire** and provide evidence of active security controls.
*   **Audit Requirements**: High-risk vendors must provide an active SOC 2 Type II or ISO/IEC 27001 certificate.
*   **Sign-Off**: Pre-onboarding security assessments must be reviewed and approved by the Security Architect.

### Contractual Security Requirements
Contracts with High and Medium risk vendors must contain clauses enforcing:
*   **Data Protection**: Commitment to encrypt customer data at rest and in transit.
*   **Breach Notification**: Requirement to notify Bluebird Tech of any suspected or confirmed data breach within **24 hours** of discovery.
*   **Right to Audit**: Right for Bluebird Tech to review the vendor's security reports and certifications annually.

### Continuous Vendor Monitoring & Reviews
*   **Assessment Frequency**:
    *   *High Risk Vendors*: Re-assessed **annually**.
    *   *Medium Risk Vendors*: Re-assessed **every 18 months**.
    *   *Low Risk Vendors*: Re-assessed on an ad-hoc, as-needed basis.
*   **Vendor Risk Register**: The security team must maintain an up-to-date Vendor Risk Register containing vendor risk levels, assessment statuses, and remediation recommendations.
