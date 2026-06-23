# Bluebird Tech - Password & Authentication Policy

## 1. Purpose
This policy establishes minimum complexity, rotation, and authentication requirements for corporate user identities and administrative accounts. Strong authentication is the primary barrier preventing unauthorized access to Bluebird Tech's biometric platform.

---

## 2. Scope
This policy applies to all accounts created on Bluebird Tech domain directories, single sign-on (SSO) portals, cloud provider consoles, database servers, and third-party SaaS services used for business operations.

---

## 3. Policy Specifications

### Password Complexity & Length
*   **Minimum Length**: All user and system passwords must be at least **14 characters** in length.
*   **Complexity Requirements**: Passwords must contain a combination of characters from at least three of the following categories:
    *   Uppercase letters (A-Z)
    *   Lowercase letters (a-z)
    *   Numbers (0-9)
    *   Special characters (e.g., !, @, #, $, %, ^, *, etc.)
*   **Prohibition of Predictability**: Passwords must not contain names, usernames, dictionary words, or sequential numbers.

### Account Lockout & Security
*   **Lockout Threshold**: User accounts will lock out after **5 consecutive failed login attempts**.
*   **Lockout Duration**: Accounts will remain locked for **30 minutes** or until manually unlocked by an authorized IT Support Administrator.
*   **Session Timeouts**: Inactive system sessions must automatically terminate or lock after **15 minutes** of inactivity.

### Password Reuse & Rotation
*   **Password History**: Users cannot reuse any of their last **10 passwords**.
*   **Administrative Account Rotation**: Administrative and privileged domain accounts must rotate passwords every **90 days**.
*   **Service Accounts**: System-to-system service account credentials must be rotated annually and managed securely within vault environments (e.g., AWS Secrets Manager).

### Multi-Factor Authentication (MFA)
*   **Mandatory Enforcement**: MFA is mandatory for all user accounts accessing Bluebird Tech infrastructure, SaaS applications, and developer consoles.
*   **Approved MFA Methods**: 
    *   *Standard Users*: Single Sign-On (SSO) app-based push notifications or TOTP codes.
    *   *Privileged Administrators*: Hardware-based FIDO2 security keys (SMS-based MFA is strictly prohibited for privileged access).
