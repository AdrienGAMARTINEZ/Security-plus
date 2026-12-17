Part 1: What i learned

Insecure clear-text protocols (like HTTP, Telnet, and basic LDAP) expose sensitive data to eavesdropping, requiring secure alternatives like HTTPS, SSH, and LDAPS.

Transport Layer Security (TLS 1.3) establishes encrypted sessions using digital certificates signed by trusted CAs, preventing downgrade attacks with simplified cipher suites.

Directory services rely on LDAP over port 389 in plaintext, which should be upgraded using SASL/STARTTLS or LDAPS (port 636) to enforce encryption and secure binding.

Simple Network Management Protocol (SNMP) requires SNMPv3 to ensure message integrity, user-based authentication, and encryption instead of plaintext community names.

File transfer services transition from insecure FTP to SSH File Transfer Protocol (SFTP on port 22) or FTPS/FTPES to encrypt control and data channels.

Email protocols use TLS-encrypted variants like SMTPS, POP3S (port 995), and IMAPS (port 993), along with body-level encryption via S/MIME.

Email authentication frameworks combine SPF (IP verification), DKIM (digital signatures), and DMARC (policy rules & reporting) to stop email spoofing and phishing.

Domain Name System (DNS) protections involve DNS filtering (e.g., Pi-hole or OpenDNS) to block malicious domain resolution, and DNSSEC to cryptographically sign DNS records.

Secure coding techniques mitigate injection attacks through server-side input validation (allowlisting, regex, encoding), secure cookie flags (Secure, HttpOnly, SameSite), and static analysis.

Application sandboxing and DLP isolate runtime processes (e.g., web browser tabs, containers) and scan email contents to prevent unauthorized data loss.
