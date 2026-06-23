# ISO 27001 Cybersecurity Risk Assessment

## Project Overview
This project presents an entry-level Information Security Risk Assessment and Treatment Plan aligned with the ISO 27001 and ISO 27005 frameworks. The assessment is conducted for **Bluebird Tech**, a fictional East African digital identity and document security provider that handles highly sensitive personal identifiable information (PII) and biometric data.

The goal of this project is to showcase risk identification, risk evaluation, and risk treatment planning.

---

## Methodology
The assessment follows the ISO 27005 risk management standard:
1. **Asset Identification & Classification**: Core operational assets supporting the biometric verification pipeline were identified, assigned owners, and classified based on confidentiality, integrity, and availability (CIA) requirements.
2. **Risk Identification**: Ten (10) critical security risks targeting these assets were identified, representing common modern threats such as API abuse, cloud misconfigurations, credential theft, and database compromise.
3. **Risk Analysis**: Risks were evaluated quantitatively using a standard 5x5 Likelihood (1 = Rare, 5 = Almost Certain) and Impact (1 = Insignificant, 5 = Critical) matrix.
4. **Risk Treatment**: A corresponding mitigation strategy and single-sentence action plan were defined for each risk, detailing the security controls and responsibilities required to reduce residual risk.

---

## Key Artifacts

This project folder contains the following files:

*   **[Asset Inventory](file:///c:/Users/rasii/Documents/antigravity/Cybersecurity%20GRC/ISO27001-Risk-Assessment/asset-inventory.xlsx)**: Inventory of Bluebird Tech's core assets (Customer Biometric Database, Identity Verification API, Digital Signature Platform, Employee Laptops, and Cloud Infrastructure) along with owners and classification levels.
*   **[Risk Register](file:///c:/Users/rasii/Documents/antigravity/Cybersecurity%20GRC/ISO27001-Risk-Assessment/risk-register.xlsx)**: 10 analyzed risks complete with calculated risk scores (Likelihood x Impact) and risk level formatting.
*   **[Risk Treatment Plan](file:///c:/Users/rasii/Documents/antigravity/Cybersecurity%20GRC/ISO27001-Risk-Assessment/risk-treatment-plan.xlsx)**: Clear, actionable mitigation actions (limited to one sentence each) assigned to specific control owners.
*   **[Risk Matrix (PNG Mockup)](file:///c:/Users/rasii/Documents/antigravity/Cybersecurity%20GRC/ISO27001-Risk-Assessment/risk-matrix.png)**: Visual 5x5 risk matrix color-coded (Low, Medium, High, Critical) with plotted risk IDs.

---

## Key Insights
*   **Top Critical Risks**: The highest-scored risks involved the compromise of the **Customer Biometric Database** (RSK-01) due to the severe privacy and legal impacts of biometric data exposure, and **Administrator Credential Theft** (RSK-03) which represents a highly likely threat vector with major privilege access.
*   **Proposed Controls**: Implementing FIDO2 hardware MFA keys for administrative access and deploying strict API rate limiting/web application firewalls (WAF) are identified as the most critical quick wins for Bluebird Tech's security posture.
