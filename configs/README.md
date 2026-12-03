# Configurations

### VLAN Topology & Subnet Schema

| VLAN ID | Zone Name | Subnet | Primary Role & Access Scope |
| :---: | :--- | :--- | :--- |
| **10** | **Management & IaC** | `192.168.10.0/24` | Proxmox management interfaces, Proxmox Datacenter Manager, Git repos, Terraform, and Ansible control nodes. |
| **20** | **Storage & Logs** | `192.168.20.0/24` | Unraid NAS (1 TB SSD cache pool), Proxmox VM storage shares (NFS/SMB), and log archives parsed by AI agents and SecOps. |
| **30** | **Enterprise IAM** | `192.168.30.0/24` | FreeIPA / Active Directory identity services, Kerberos/LDAP authentication, and domain policy auditing. |
| **40** | **SecOps & Monitoring** | `192.168.40.0/24` | Security Onion, Splunk SIEM, packet capture/IDS telemetry, and cross-VLAN SIEM analysis. |
| **50** | **AI Engine & Workstation** | `192.168.50.0/24` | Ryzen 9 9950X3D / RTX 4090 / 128 GB DDR5 workstation running local LLM runtimes and scoped security agents. |

### TP-Link TL-SG108E Hardware Port Map

| Port | Assigned Role | PVID | VLAN 1 (`192.168.10.0/24` Temp MGMT / Native) | VLAN 20 (`192.168.20.0/24` Storage) | VLAN 30 (`192.168.30.0/24` SecOps) | VLAN 40 (`192.168.40.0/24` IAM) | VLAN 50 (`192.168.50.0/24` AI) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | Spare / Test Port | `1` | **Untagged** | — | — | — | — |
| **2** | SecOps / pfSense Host | `1` | **Untagged** | **Tagged** | **Tagged** | **Tagged** | **Tagged** |
| **3** | Unraid NAS | `1` | **Untagged** | **Tagged** | — | — | — |
| **4** | Cluster Node 1 | `1` | **Untagged** | **Tagged** | — | **Tagged** | — |
| **5** | Cluster Node 2 | `1` | **Untagged** | **Tagged** | — | **Tagged** | — |
| **6** | Cluster Node 3 | `1` | **Untagged** | **Tagged** | — | **Tagged** | — |
| **7** | AI / MGMT Workstation | `1` | **Untagged** | — | — | — | **Tagged** |
| **8** | Uplink to Netgear Switch (General Home Subnet) | `1` | **Untagged** | — | — | — | — |

## Contents

* **Switch & VLAN Mappings:** 802.1Q VLAN (`10 (temporarily 1)`, `20`, `30`, `40`, `50`) and PVID assignments for the TP-Link TL-SG108E smart switch.
* **Service & Firewall Baselines:** Reference settings for pfSense routing/firewall rules, DNS, storage exports, and monitoring components.

## Guidelines

* Sanitize all secrets, keys, and environment-specific values before committing.
* Pair non-trivial configuration changes with an ADR in `docs/adrs/` or a procedure in `docs/runbooks/`.