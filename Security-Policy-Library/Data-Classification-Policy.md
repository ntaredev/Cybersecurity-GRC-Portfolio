# Bluebird Tech - Data Classification Policy

## 1. Purpose
This policy establishes a data classification framework to ensure that information assets receive security protections commensurate with their sensitivity and regulatory significance.

---

## 2. Scope
This policy applies to all data stored, processed, or transmitted by Bluebird Tech's production systems, cloud databases, email servers, and physical end-user devices.

---

## 3. Data Classification Levels

Bluebird Tech classifies data into four categories:

### Restricted
*   **Definition**: Highly sensitive data that, if disclosed, would cause severe financial, legal, regulatory, or brand damage to Bluebird Tech and its customers.
*   **Examples**: Encrypted biometric templates, national identification numbers, passport scans, cryptographic private keys, digital signatures.
*   **Protection Requirements**:
    *   Mandatory AES-256 rest encryption and TLS 1.3 transit encryption.
    *   Row-level database access limits and MFA.
    *   No storage on end-user laptops.

### Confidential
*   **Definition**: Sensitive internal data that must be restricted from public view but carries a lower impact than Restricted data.
*   **Examples**: Employee payroll data, internal audit reports, GRC assessments, vendor findings, corporate network maps.
*   **Protection Requirements**:
    *   Access restricted to specific teams via RBAC.
    *   Encryption required at rest on employee laptops.
    *   Audit logs maintained for all read/write activities.

### Internal
*   **Definition**: General business operations data intended for internal staff.
*   **Examples**: Security policy library documents, general memos, onboarding guides, internal phone directories.
*   **Protection Requirements**:
    *   Accessible to all authenticated staff members.
    *   Must not be published publicly.

### Public
*   **Definition**: Information approved for public distribution.
*   **Examples**: Marketing materials, press releases, API integration documentation, public website pages.
*   **Protection Requirements**:
    *   No encryption or access restrictions required.
    *   Requires administrative review before public posting to prevent accidental leakage of internal data.

---

## 4. Retention & Safe Disposal
*   **Restricted Data Retention**: Biometric records must only be retained for the duration contractually required for verification, and deleted securely thereafter.
*   **Safe Disposal**: Storage media containing Restricted or Confidential data must be digitally shredded or physically degaussed/destroyed using approved IT vendor protocols.
