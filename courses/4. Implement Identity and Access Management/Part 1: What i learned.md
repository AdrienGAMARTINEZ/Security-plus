Part 1: What i learned

Authentication Core & Factors: Authentication validates user credentials against stored standards while balancing confidentiality, integrity, and availability. Authentication mechanisms rely on four primary factors: knowledge (passwords, PINs, passphrases), ownership (smart cards, OTP tokens, security keys), biometrics (fingerprints, facial scans), and location (IP address, physical network ports).

Modern Credential Management: Traditional password policies manage length, complexity, age, and reuse. However, NIST guidelines deprecate complexity rules and forced password aging in favor of passphrases and passwordless standards (such as FIDO2/WebAuthn with local attestation). Password managers help mitigate risk from reused corporate credentials on third-party sites.

Access Control Models: The sources define four distinct access control models: Discretionary Access Control (DAC) (owner-managed ACLs), Mandatory Access Control (MAC) (nondiscretionary clearance levels and object classification), Role-Based Access Control (RBAC) (permissions mapped to roles or security groups), and Attribute-Based Access Control (ABAC) (fine-grained decisions using subject, object, and context attributes).

Least Privilege & PAM: Enforcing least privilege limits user rights to the minimum required for job execution, preventing authorization creep through regular auditing. Privileged Access Management (PAM) secures administrative access via Secure Administrative Workstations (SAWs) and Zero Standing Privileges (ZSP) using Just-In-Time (JIT) temporary elevation, password vaulting, or ephemeral credentials.

Directory Services, SSO & Federation: Centralized directory services rely on LDAP or Active Directory. Single Sign-On (SSO) on internal networks is handled via Kerberos using a Key Distribution Center (KDC), Ticket Granting Tickets (TGT), and Service Tickets. Cloud and cross-organization access requires federated identity management using SAML (XML/SOAP) or OAuth 2.0 with JSON Web Tokens (JWT) for RESTful APIs.
