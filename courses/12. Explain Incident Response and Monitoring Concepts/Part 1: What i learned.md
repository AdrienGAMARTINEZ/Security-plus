Part 1. What i learned

The provided documents establish that incident response (IR) and digital forensics are structured, policy-driven disciplines designed to defend assets and handle security breaches effectively. Key concepts synthesized from the material include:

The Incident Response Lifecycle: IR follows a seven-phase cyclical framework consisting of Preparation, Detection, Analysis, Containment, Eradication, Recovery, and Lessons Learned.

Preparation & Governance: Effective IR requires establishing an Incident Response Plan (IRP), building a multidisciplinary Computer Incident Response Team (CIRT) supported by legal, HR, and PR experts, and maintaining secure out-of-band communications.

Detection & Analysis Triage: Indicators of compromise are gathered from system logs, threat hunting, and automated alerts. Analysts correlate indicators to eliminate false positives, prioritize incidents by assessing data integrity and business downtime, and contextualize adversary tactics using frameworks like the Cyber Kill Chain and standardized playbooks.

Containment & Remediation: Threats are contained through isolation (disconnecting hosts, disabling compromised accounts) or segmentation (VLAN sinkholes, firewall ACLs). Systems are eradicated of malicious artifacts and recovered via clean baseline restorations and control re-audits.

Digital Forensics & Evidence Preservation: Forensic investigations enforce due process and strict adherence to the order of volatility (CPU/RAM first, followed by mass storage and network logs). Devices are acquired using write blockers, validated through cryptographic hashing (MD5/SHA) for non-repudiation, and tracked via chain of custody documentation.

Telemetry, SIEM & Monitoring: Diverse log data (host OS, endpoint EDR, NetFlow 5-tuples, packet captures) are aggregated using Security Information and Event Management (SIEM) tools, utilizing alert tuning to mitigate false positives and alert fatigue.
