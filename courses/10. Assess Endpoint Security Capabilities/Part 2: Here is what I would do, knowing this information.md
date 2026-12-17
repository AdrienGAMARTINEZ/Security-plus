Part 2: Here is what I would do, knowing this information

Audit and phase out plaintext protocols across the infrastructure, disabling HTTP, Telnet, unencrypted LDAP, and legacy SNMP versions.

Deploy CA-signed digital certificates across web, email, and file servers to enforce HTTPS, TLS 1.3, and encrypted directory access.

Restrict network access to directory and management services using firewalls and Access Control Lists (ACLs) limited to trusted administrative IPs.

Enforce secure file transfer protocols by deploying SFTP or explicit TLS (FTPES) and eliminating rogue, unauthorized FTP instances.

Publish email security records in DNS, including SPF TXT records listing authorized senders, DKIM public keys, and DMARC enforcement policies.

Implement an Email Gateway with DLP to scan incoming and outgoing emails for sensitive data (e.g., PII, credit cards), automating blocking or encryption.

Configure DNS filtering and DNSSEC on internal resolvers to block access to known malicious domains and validate DNS response signatures.

Establish secure coding baselines mandating server-side input validation, structured exception handling (SEH), and secure session cookie flags.

Integrate Static Application Security Testing (SAST) tools (e.g., SonarQube, Fortify) and digital code signing into the automated software development pipeline.

Utilize isolated malware sandboxes (such as Cuckoo Sandbox or Joe Sandbox) to safely detonate and analyze suspicious files and executables.
