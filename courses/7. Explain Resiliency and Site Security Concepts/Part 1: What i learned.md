Part 1: What i learned

Asset Management & Tracking: Enterprise asset management involves identifying, classifying, and inventorying hardware, software, data, and personnel assets. Organizations track assets through manual inventory, network scanners (Nmap, OpenVAS), asset management software (Lansweeper, ManageEngine), Configuration Management Databases (CMDBs), and RFID or barcode tags.

Configuration Management & Baselines: Utilizing standard naming conventions across DNS, hostnames, and Active Directory ensures environment consistency. Implementing ITIL-based configuration management establishes security baselines and formal change control to prevent unapproved configuration drift.

Enterprise Backup Strategies: Advanced data backup protection relies on storage optimization techniques such as block- or byte-level deduplication and compression. Maintaining a mix of fast-access on-site backups and off-site, physically air-gapped backups prevents ransomware from encrypting recovery repositories.

Advanced Data Protection & Journaling: Snapshot technologies operate across virtual machines (Hyper-V, vSphere), filesystems (ZFS, Btrfs), and SAN volumes to capture point-in-time states. Database mirroring and filesystem journaling (NTFS, JFS) preserve transactional data integrity and enable precise restoration following crashes.

Secure Data Sanitization & Disposal: Overwriting HDDs with single- or multi-pass pseudorandom patterns cleans magnetic media. SSDs require specific commands such as ATA Secure Erase due to wear leveling. Complete decommissioning involves degaussing, physical destruction (shredding, incineration), and obtaining formal third-party certificates of destruction.

Continuity of Operations (COOP) & Capacity Planning: COOP plans outline immediate procedures to maintain essential business functions during disruptions. Capacity planning uses trend analysis, computer simulation modeling, and benchmarking to balance people, technology, and infrastructure requirements while avoiding under- or over-provisioning risks.

High Availability (HA) & Clustering: High availability measures system uptime in "nines" (from 99% up to 99.9999% availability). Fault tolerance is maintained through active/passive and active/active server clustering, virtual IPs using protocols like CARP, and load balancing across N+1 or N+M redundant configurations.

Power & Site Resiliency: Infrastructure protection requires dual power supply units (PSUs), managed Power Distribution Units (PDUs), uninterruptible power supplies (UPSs), and fuel-powered backup generators. Facility disaster recovery relies on alternate processing sites categorized as hot, warm, or cold.

Defense in Depth & Deception Technologies: Security posture is reinforced through platform diversity, multi-vendor ecosystems, and multi-cloud architectures to eliminate single points of failure. Active defense strategies deploy deception tools—such as honeypots, honeyfiles, honeytokens, and DNS sinkholes—to detect scan activity and distract attackers.

Physical Security & Environmental Design: Physical controls implement layered security zones (Demilitarized Zone design) using barriers like bollards, transparent fencing, and security lighting. Access is restricted via locks (cipher, biometric), access control vestibules (mantraps), smart access badges (PACS), AI-assisted CCTV (gait recognition, object detection), and multi-sensor alarm systems.
