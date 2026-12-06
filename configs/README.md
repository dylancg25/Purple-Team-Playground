# Configurations

## Contents

* **Switch & VLAN Mappings:** 802.1Q VLAN (`10 (temporarily 1)`, `20`, `30`, `40`, `50`) and PVID assignments for the TP-Link TL-SG108E smart switch.
* **Service & Firewall Baselines:** Reference settings for pfSense routing/firewall rules, DNS, storage exports, and monitoring components.

### VLAN Topology & Subnet Schema

| VLAN ID | Zone Name | Subnet | Primary Role & Access Scope |
| :---: | :--- | :--- | :--- |
| **10** (1 until infrastructure baseline is set-up) | **Management & IaC** | `192.168.10.0/24` | Proxmox management interfaces, Proxmox Datacenter Manager, Git repos, Terraform, and Ansible control nodes. |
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

## pfSense Firewall

## Recommended pfSense Aliases First

* **`MGMT_Workstation`** — Workstation IP on your management/baseline network (`192.168.10.x` over VLAN 1 untagged while VLAN 10 is pending cutover)
* **`Unraid_VLAN20`** — `192.168.20.2` (or `192.168.20.0/24`)
* **`SecOps_Hosts`** — `192.168.30.2` (Security Onion), `192.168.30.3` (Splunk)
* **`IAM_VLAN40`** — `192.168.40.0/24` (FreeIPA / AD / VLAN 40 VMs)
* **`AI_VLAN50`** — `192.168.50.0/24` (workstation/AI subnet)
* **`Unwanted_Privates`** — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `10.0.0.0/24`

### Baseline / Management (`LAN` -> `VLAN 10`) Firewall Rules

| Order | Action | Protocol | Source | Destination | Dest. Port | Purpose |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Pass | TCP/UDP | `MGMT_Workstation` | `This Firewall` | `443`, `22` | Admin access to pfSense UI and SSH |
| **2** | Pass | TCP | `MGMT_Workstation` | `SecOps_Hosts` | `443`, `8000`, `8089`, `9200`, `22` | Analytics UI, SIEM API/search, and SSH triage |
| **3** | Pass | TCP | `MGMT_Workstation` | `Unraid_VLAN20` | `443`, `80`, `22` | Unraid web UI and management |
| **4** | Pass | TCP/UDP | `MGMT_Workstation` | `IAM_VLAN40` | `443`, `22`, `389`, `636`, `88` | Admin access to IAM/cluster hosts |
| **5** | Pass | TCP | `MGMT_Workstation` | `AI_VLAN50` | `22`, `11434`, `8000` | Manage local AI runtime/APIs if routed |
| **6** | Pass | Any | `MGMT_Workstation` | `WAN net` | `*` | Outbound internet for updates and packages |
| **7** | Block | Any | `LAN net` | `RFC1918_Private` | `*` | Block unexpected lateral movement across private subnets |

### Storage (`VLAN 20`) Firewall Rules

| Order | Action | Protocol | Source | Destination | Dest. Port | Purpose |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Pass | TCP | `AI_VLAN50` | `Unraid_VLAN20` | `445`, `2049` | Scoped network share access for log parsing if routed |
| **2** | Block | Any | `VLAN20 net` | `RFC1918_Private` | `*` | Prevent storage hosts from initiating lateral connections |

### SecOps (`VLAN 30`) Firewall Rules

| Order | Action | Protocol | Source | Destination | Dest. Port | Purpose |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Pass | TCP/UDP | `VLAN30 net` | `192.168.30.1` | `53` | Local DNS resolution via pfSense VLAN 30 gateway |
| **2** | Pass | TCP/UDP | `IAM_VLAN40` | `SecOps_Hosts` | `514`, `1514`, `1515`, `9997`, `8088` | Log shipping and agent telemetry ingestion |
| **3** | Block | Any | `VLAN30 net` | `RFC1918_Private` | `*` | Block SecOps hosts from initiating access to other subnets |

### IAM & Cluster Workloads (`VLAN 40`) Firewall Rules

| Order | Action | Protocol | Source | Destination | Dest. Port | Purpose |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Pass | TCP/UDP | `VLAN40 net` | `192.168.40.1` | `53` | DNS resolution via pfSense VLAN 40 gateway |
| **2** | Pass | TCP | `VLAN40 net` | `SecOps_Hosts` | `514`, `1514`, `9997`, `8088` | Forward host and auth telemetry to SecOps |
| **3** | Pass | TCP | `VLAN40 net` | `Unraid_VLAN20` | `2049`, `445` | Optional routed share access when L2 mount is not used |
| **4** | Block | Any | `VLAN40 net` | `RFC1918_Private` | `*` | Block lateral movement into management or AI subnets |

### Local AI (`VLAN 50`) Firewall Rules

| Order | Action | Protocol | Source | Destination | Dest. Port | Purpose |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Pass | TCP/UDP | `VLAN50 net` | `192.168.50.1` | `53` | DNS resolution via pfSense VLAN 50 gateway |
| **2** | Pass | TCP | `VLAN50 net` | `SecOps_Hosts` | `8000`, `8089`, `9200` | Query SIEM/analytics APIs for security triage |
| **3** | Pass | TCP | `VLAN50 net` | `Unraid_VLAN20` | `445`, `2049` | Read/parse archived logs on Unraid shares |
| **4** | Block | Any | `VLAN50 net` | `RFC1918_Private` | `*` | Prevent AI workloads from scanning or reaching other subnets |

## pfSense DNS Host Overrides (`lab.local`)

| Hostname | Domain | IP Address | Zone / VLAN | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `fw` | `lab.local` | `192.168.10.1` | VLAN 1 (`192.168.10.x` baseline) | pfSense gateway & Unbound DNS |
| `switch` | `lab.local` | `192.168.10.2` | VLAN 1 (`192.168.10.x` baseline) | Smart switch management interface |
| `pdm` | `lab.local` | `192.168.10.15` | VLAN 1 (`192.168.10.x` baselinoe) | Proxmx Datacenter Manager |
| `pve-01` | `lab.local` | `192.168.10.11` | VLAN 1 (`192.168.10.x` baseline) | Proxmox cluster node 1 |
| `pve-02` | `lab.local` | `192.168.10.12` | VLAN 1 (`192.168.10.x` baseline) | Proxmox cluster node 2 |
| `pve-03` | `lab.local` | `192.168.10.13` | VLAN 1 (`192.168.10.x` baseline) | Proxmox cluster node 3 |
| `unraid` | `lab.local` | `192.168.20.2` | VLAN 20 (`192.168.20.x`) | Unraid NAS storage server |
| `seconion` | `lab.local` | `192.168.30.2` | VLAN 30 (`192.168.30.x`) | Security Onion |
| `splunk` | `lab.local` | `192.168.30.3` | VLAN 30 (`192.168.30.x`) | Splunk SIEM |
| `iam` | `lab.local` | `192.168.40.30` | VLAN 40 (`192.168.40.x`) | Enterprise identity & directory server (FreeIPA / AD) |
| `ai-workstation` | `lab.local` | `192.168.50.100` | VLAN 50 (`192.168.50.x`) | Local AI workstation |
