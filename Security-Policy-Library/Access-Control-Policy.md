# Bluebird Tech - Access Control Policy

## 1. Purpose
This policy establishes access management guidelines based on the principles of "least privilege" and "need-to-know." It ensures that only authorized personnel have access to specific Bluebird Tech data systems, databases, and application code.

---

## 2. Scope
This policy covers logical access controls to all Bluebird Tech operating directories, databases, source code repositories, and production cloud infrastructure.

---

## 3. Policy Specifications

### Principle of Least Privilege
*   **Default Deny**: All network subnets and administrative resources must enforce a "default deny" rule. Access is granted only when explicitly requested and approved.
*   **Need-to-Know**: Users are granted the minimum level of access required to perform their specific job functions.

### Access Provisioning & De-provisioning
*   **Onboarding**: Access must be requested by the employee's direct manager and approved by the owner of the target asset. Accounts must be registered to unique individual users.
*   **Offboarding**: Upon employee or contractor termination, all logical access must be revoked within **24 hours** of the employee's separation date. The IT Support team is responsible for account suspension.
*   **Emergency Access**: Temporary privileged access (e.g., break-glass accounts) must be approved by the IT Manager, logged, and revoked immediately after the emergency task is completed.

### Role-Based Access Control (RBAC)
*   **Structure**: Access rights must be assigned to pre-defined user roles (e.g., "Developer," "Support Agent," "Database Administrator") rather than custom individual configurations.
*   **Segregation of Duties**: Key administrative actions must be split to prevent single-point compromises. For example, developers must not have write access to production database instances.

### Access Reviews
*   **Frequency**: Access lists, directory memberships, and administrative role assignments must be reviewed **quarterly** by the IT Manager.
*   **Recertification**: Any account exhibiting obsolete access permissions or inactive for over 90 days must be disabled.
