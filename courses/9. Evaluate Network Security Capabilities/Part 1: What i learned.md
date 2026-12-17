Part 1: What i learned

Secure Baselines & Hardening: Standardized secure baselines (such as CIS Benchmarks and DISA STIGs) establish minimum security configurations for operating systems, networks, and applications. Hardening mitigates risk by changing default credentials, disabling unneeded services and ports, enforcing least privilege, and using secure management protocols like SSH and HTTPS.

Wireless Security & Encryption: Proper WAP placement, site surveys, and heat maps optimize coverage while reducing vulnerability to rogue access points. Modern wireless networks rely on WPA3, which utilizes AES-GCM encryption, Simultaneous Authentication of Equals (SAE) via the Dragonfly handshake to prevent offline dictionary attacks, and Wi-Fi Easy Connect (DPP) to securely onboard devices without vulnerable WPS PINs.

Enterprise Authentication: Corporate Wi-Fi relies on 802.1X port-based access control with RADIUS authentication servers and EAP protocols (e.g., EAP-TLS, PEAP) to enforce unique user credentials and dynamic session keys.

Network Access Control (NAC): NAC evaluates endpoint compliance (patch level, OS version, antivirus status) before granting network entry. It dynamically assigns non-compliant or guest endpoints to isolated quarantine VLANs using persistent/nonpersistent software agents or agentless scanners.

Perimeter Security & Screened Subnets: Network firewalls process access control list (ACL) rules top-to-bottom with a default implicit deny rule. Screened subnets (DMZs) isolate public-facing servers (web, mail, DNS) between two firewalls to prevent external compromises from reaching sensitive internal systems.

Intrusion Detection & Prevention Systems (IDS/IPS): IDS platforms (e.g., Snort, OSSEC) inspect traffic passively to generate alerts, while IPS engines (e.g., Suricata) actively block malicious packets. Detection methodologies combine signature-based matching with behavioral/anomaly analytics (UEBA and NTA).

Web Filtering: Web filters (agent-based or centralized proxy servers) block access to harmful or inappropriate websites using URL scanning, content categorization, and reputation-based scoring.
