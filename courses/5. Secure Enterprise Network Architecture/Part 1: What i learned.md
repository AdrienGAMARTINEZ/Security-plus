Part 1: What i learned

Enterprise Network Segmentation & Hierarchies: Network architecture coordinates physical media, hardware appliances, and protocol stacks to support business workflows. Implementing hierarchical designs with subnets and Virtual LANs (VLANs) breaks flat networks into isolated broadcast domains and security zones.

Security Zones & Access Policies: Analyzing data assets establishes distinct security zones based on required privilege levels—ranging from low privilege (printers) and medium privilege (workstations) to high privilege (databases) and untrusted zones (guest networks, Internet). Traffic between zones is governed by the principle of least privilege.

Multi-Layer Perimeter & Appliance Defense: Security controls operate across all OSI layers. Firewalls function in routed (Layer 3), bridged (Layer 2), or inline (Layer 1) modes. Layer 4 stateful firewalls track TCP session states, while Layer 7 Next-Generation Firewalls (NGFW), Web Application Firewalls (WAF), and proxies perform deep packet inspection, TLS decryption, and protocol verification.

Port Security & Network Access Control: Physical switch ports are secured in locked hardware cabinets. Port security is enforced via MAC filtering/limiting and IEEE 802.1X Port-based Access Control using the EAP framework and RADIUS authentication servers.

Secure Remote Access & Management: Off-site connectivity relies on client-to-site and site-to-site VPNs using TLS or IPsec (with AH and ESP in transport or tunnel modes managed by IKE key exchanges). Administrative channels are isolated out-of-band or routed through Jump Servers in screened subnets.
