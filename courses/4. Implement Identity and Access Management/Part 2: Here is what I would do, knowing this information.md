Part 2: Here is what I would do, knowing this information

Assess Authentication Design Requirements: Evaluate existing authentication systems across network boundaries, VPN gateways, and applications to ensure compliance with confidentiality, integrity, and availability objectives.

Deploy Multifactor (MFA) & Passwordless Solutions: Transition accounts from single-factor password logins to MFA incorporating hardware keys, authenticator apps, or biometrics, while implementing FIDO2/WebAuthn for passwordless authentication.

Establish Access Control Models & Account Restrictions: Group user accounts into RBAC security groups or configure ABAC rules. Apply conditional access policies using location restrictions, time-of-day limits, and impossible travel detection.

Enforce Least Privilege & Audit Authorization Creep: Review access control lists (ACLs) and group memberships regularly to revoke outdated permissions and eliminate unnecessary administrative rights.

Implement Privileged Access Management (PAM): Secure administrative workflows by deploying SAWs, enforcing password vaulting with M-of-N approval controls, and granting JIT temporary privilege elevation.

Standardize Provisioning & Deprovisioning Procedures: Build standardized workflows for identity proofing, asset assignment, policy training, and prompt account deprovisioning when personnel depart.

Enable Federated SSO for Cloud Infrastructure: Integrate SAML and OAuth 2.0 identity providers (IdPs) with cloud service providers (SPs) to maintain unified access control across hybrid environments.
