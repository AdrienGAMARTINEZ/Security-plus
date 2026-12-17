Part 1: What i learned

Cloud Deployment & Service Models: Cloud infrastructure is categorized into deployment models (public, private, hybrid, community) and service models ranging from Infrastructure as a Service (IaaS) and Platform as a Service (PaaS) to Software as a Service (SaaS) and Function as a Service (FaaS/serverless).

Shared Responsibility Matrix: Security is a shared responsibility where the Cloud Service Provider (CSP) secures the physical infrastructure and foundational hardware, while the customer remains responsible for securing data, identity and access management (IAM), operating systems, and application configurations.

Resilience & High Availability: High uptime relies on elasticity, load balancing, auto-scaling, and multi-datacenter replication strategies (local, regional, and geo-redundant storage) to ensure service availability.

Deperimeterization & Zero Trust Architecture (ZTA): Modern network security eliminates traditional perimeter trust ("never trust, always verify") through continuous authentication, adaptive identity verification, and threat scope reduction for every connection.

Control Plane vs. Data Plane Segregation: Zero Trust isolates policy evaluation (Policy Engine and Policy Administrator in the control plane) from session execution (Policy Enforcement Points in the data plane) to minimize implicit trust zones to transient, granular connections.

Automation & Software-Defined Networking: Declarative Infrastructure as Code (IaC using YAML, JSON, HCL) automates consistent provisioning, while Software-Defined Networking (SDN) and SASE centralize network policy control and data plane encryption across distributed edges.

Containerization vs. Virtualization: Containers package software and all dependencies into portable units running on a shared engine (e.g., Docker) to eliminate library conflicts, whereas virtual machines run full guest operating systems managed by hypervisors.

Operational Technology & IoT Security: Industrial Control Systems (ICS/SCADA), Real-Time Operating Systems (RTOS), and IoT networks prioritize system availability and physical safety over confidentiality (the AIC triad), facing distinct risks from hardware constraints and unpatched embedded software.
