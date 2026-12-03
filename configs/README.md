# Configurations

### VLAN Topology & Subnet Schema

| VLAN ID | Zone Name | Subnet | Primary Role & Access Scope |
| :---: | :--- | :--- | :--- |
| **10** | **Management & IaC** | `10.10.10.0/24` | Proxmox management interfaces, Proxmox Datacenter Manager, Git repos, Terraform, and Ansible control nodes. |
| **20** | **Storage & Logs** | `10.10.20.0/24` | Unraid NAS (1 TB SSD cache pool), Proxmox VM storage shares (NFS/SMB), and log archives parsed by AI agents and SecOps. |
| **30** | **Enterprise IAM** | `10.10.30.0/24` | FreeIPA / Active Directory identity services, Kerberos/LDAP authentication, and domain policy auditing. |
| **40** | **SecOps & Monitoring** | `10.10.40.0/24` | Security Onion, Splunk SIEM, packet capture/IDS telemetry, and cross-VLAN SIEM analysis. |
| **50** | **AI Engine & Workstation** | `10.10.50.0/24` | Ryzen 9 9950X3D / RTX 4090 / 128 GB DDR5 workstation running local LLM runtimes and scoped security agents. |

### TP-Link TL-SG108E Hardware Port Map
Due to the use of VLANs, adding 

| Port | Connected Host / Segment | Mode | Tagged VLANs | PVID |
| :---: | :--- | :--- | :---: | :---: |
| **1** | pfSense Gateway Router (SFF PC) | 802.1Q Trunk | `10, 20, 30, 40, 50` | `10` |
| **2** | Proxmox Cluster Node 1 (Laptop) | 802.1Q Trunk | `10, 30` | `10` |
| **3** | Proxmox Cluster Node 2 (Laptop) | 802.1Q Trunk | `10, 30` | `10` |
| **4** | Proxmox Cluster Node 3 (Laptop) | 802.1Q Trunk | `10, 30` | `10` |
| **5** | Unraid NAS Host | Access | None (Untagged) | `20` |
| **6** | AI Workstation (Ryzen 9 / RTX 4090) | Access | None (Untagged) | `50` |
| **7** | SecOps Stack Drop (SFF Host) | Access | None (Untagged) | `40` |
| **8** | Management / Break-Glass Laptop | Access | None (Untagged) | `10` |

## Contents

* **Switch & VLAN Mappings:** 802.1Q VLAN (`10`, `20`, `30`, `40`, `50`) and PVID assignments for the TP-Link TL-SG108E smart switch.
* **Service & Firewall Baselines:** Reference settings for pfSense routing/firewall rules, DNS, storage exports, and monitoring components.

## Guidelines

* Sanitize all secrets, keys, and environment-specific values before committing.
* Pair non-trivial configuration changes with an ADR in `docs/adrs/` or a procedure in `docs/runbooks/`.