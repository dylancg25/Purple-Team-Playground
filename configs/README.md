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

### pfSense Host Aliases 

* **`MGMT_Workstations`** — `192.168.10.100` (Management Desktop), `192.168.10.101` (Management Laptop). `192.168.10.x` is communicating over VLAN 1 untagged while VLAN 10 is pending cutover
* **`Proxmox_Cluster_Nodes`** - `192.168.10.11`, `192.168.10.12`, `192.168.10.13` (3 node proxmox cluster interfaces)
* **`Unraid_VLAN20`** — `192.168.20.2`
* **`SecOps_Hosts`** — `192.168.30.2` (Security Onion), `192.168.30.3` (Splunk)
* **`IAM_VLAN40`** — `192.168.40.0/24` (FreeIPA / AD / VLAN 40 VMs)
* **`AI_VLAN50`** — `192.168.50.0/24` (workstation/AI subnet)
* **`RFC1918_Private`** — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `10.0.0.0/24`

### pfSense Port Aliases

Port aliases group common TCP/UDP ports into reusable objects for cleaner firewall rules.

#### Management & Hypervisor Aliases

* **`SecOnion_Mgmt_Ports` (TCP)**
  * `22` (SSH): Encrypted terminal access for OS administration and troubleshooting.
  * `443` (HTTPS): Encrypted web access to the Security Onion Console (SOC) and web interfaces.

* **`Splunk_Mgmt_Ports` (TCP)**
  * `22` (SSH): Encrypted terminal access for the Linux host running Splunk.
  * `8000` (Splunk Web): Browser interface for searching logs, viewing dashboards, and administering Splunk.
  * `8089` (Splunk Management / REST API): Daemon management port for REST API calls, CLI admin, and deployment server tasks.

* **`Hypervisor_Mgmt_Ports` (TCP)**
  * `22` (SSH): Terminal access to Proxmox VE nodes and Proxmox Datacenter Manager.
  * `8006` (Proxmox VE Web UI): HTTPS administrative web console for hypervisor and VM/CT management.

#### Storage, Ingestion, IAM & AI Aliases

* **`Storage_NAS_Ports` (TCP)**
  * `22` (SSH): Terminal administration for the Unraid NAS.
  * `80` (HTTP): Unencrypted Unraid web UI access (if enabled locally).
  * `443` (HTTPS): Encrypted Unraid web UI access.
  * `445` (SMB): File sharing for Windows/Linux clients, VM disks, and artifact/log shares.
  * `2049` (NFS): Shared storage mounts for Linux/hypervisor hosts and log archives.

* **`Log_Ingestion_Ports` (TCP)**
  * `9997` (Splunk Universal Forwarder): Receiver port on Splunk indexing hosts for forwarder log shipping.
  * `5514` (Syslog): Non-privileged TCP port for receiving syslog telemetry from firewalls and lab hosts.

* **`IAM_Directory_Ports` (TCP / UDP)**
  * `53` (DNS): Name resolution required for directory and realm operations.
  * `88` (Kerberos): Authentication and ticket-granting protocol.
  * `389` (LDAP): Directory queries and authentication over LDAP.
  * `636` (LDAPS): Encrypted LDAP queries over TLS.
  * `464` (Kerberos Password Change): Domain account password change and administrative operations.

* **`Local_LLM_API_Ports` (TCP)**
  * `11434` (Ollama API): REST API endpoint for local LLM inference.
  * `8000` (vLLM / OpenAI-Compatible API): HTTP endpoint for OpenAI-compatible local model serving and agent tooling.


### Firewall Rules

### 1. Baseline / Management Interface (`192.168.10.x/24` over VLAN 1 untagged)

*Tab:* `Firewall > Rules > LAN` *(or your baseline/management interface tab)*

| Order | Action | Protocol | Source | Src Port | Destination | Dest Port | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pass | TCP | `MGMT_Workstation` | `*` | `192.168.10.1` | `443` | Allow management workstation HTTPS access to the pfSense web GUI (`192.168.10.1`). |
| 2 | Pass | TCP | `MGMT_Workstation` | `*` | `SecOps_Hosts` | `SecOnion_Mgmt_Ports` | Allow management workstation SSH (`22`) and Security Onion web console (`443`) access. |
| 3 | Pass | TCP | `MGMT_Workstation` | `*` | `SecOps_Hosts` | `Splunk_Mgmt_Ports` | Allow management workstation SSH (`22`), Splunk Web (`8000`), and REST API (`8089`) access. |
| 4 | Pass | TCP | `MGMT_Workstation` | `*` | `Unraid_VLAN20` | `Storage_NAS_Ports` | Allow management workstation admin access to Unraid (SSH, HTTP/HTTPS, SMB `445`, NFS `2049`). |
| 5 | Pass | TCP | `MGMT_Workstation` | `*` | `IAM_VLAN40` | `22` | Allow management workstation SSH access to VLAN 40 identity and sandbox hosts. |
| 6 | Pass | TCP | `MGMT_Workstation` | `*` | `AI_VLAN50` | `22` | Allow management workstation SSH access to the VLAN 50 AI workstation. |
| 7 | Pass | Any | `192.168.10.0/24` | `*` | `192.168.10.1` | `53` | Allow baseline hosts to send DNS queries to pfSense Unbound (`192.168.10.1`). |
| 8 | Block | Any | `192.168.10.0/24` | `*` | `RFC1918_Private` | `*` | Block unapproved traffic from `192.168.10.x/24` to other private subnets. |
| 9 | Pass | Any | `192.168.10.0/24` | `*` | `!RFC1918_Private` | `*` | Allow outbound WAN internet access for baseline/management hosts. |

---

### 2. Storage Interface (`VLAN 20` — `192.168.20.x/24`)

*Tab:* `Firewall > Rules > VLAN20`

| Order | Action | Protocol | Source | Src Port | Destination | Dest Port | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pass | Any | `Unraid_VLAN20` | `*` | `192.168.20.1` | `53` | Allow Unraid on VLAN 20 to resolve names via pfSense Unbound (`192.168.20.1`). |
| 2 | Block | Any | `Unraid_VLAN20` | `*` | `RFC1918_Private` | `*` | Prevent Unraid from initiating connections to other private subnets. |
| 3 | Pass | Any | `Unraid_VLAN20` | `*` | `!RFC1918_Private` | `*` | Allow Unraid to reach the internet for OS updates and container pulls. |

---

### 3. SecOps Interface (`VLAN 30` — `192.168.30.x/24`)

*Tab:* `Firewall > Rules > VLAN30`

| Order | Action | Protocol | Source | Src Port | Destination | Dest Port | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pass | Any | `SecOps_Hosts` | `*` | `192.168.30.1` | `53` | Allow SecOps hosts on VLAN 30 to query pfSense Unbound (`192.168.30.1`). |
| 2 | Pass | TCP | `SecOps_Hosts` | `*` | `Unraid_VLAN20` | `2049` | Allow Security Onion and Splunk hosts to mount/write log archives on Unraid NFS (`2049`). |
| 3 | Block | Any | `SecOps_Hosts` | `*` | `RFC1918_Private` | `*` | Isolate SecOps hosts from initiating connections to other private subnets. |
| 4 | Pass | Any | `SecOps_Hosts` | `*` | `!RFC1918_Private` | `*` | Allow SecOps hosts to download IDS rulesets, threat feeds, and updates from WAN. |

---

### 4. Enterprise IAM & Sandbox Interface (`VLAN 40` — `192.168.40.x/24`)

*Tab:* `Firewall > Rules > VLAN40`

| Order | Action | Protocol | Source | Src Port | Destination | Dest Port | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pass | Any | `IAM_VLAN40` | `*` | `192.168.40.1` | `53` | Allow VLAN 40 identity and sandbox hosts to query Unbound DNS (`192.168.40.1`). |
| 2 | Pass | TCP | `IAM_VLAN40` | `*` | `SecOps_Hosts` | `Log_Ingestion_Ports` | Allow VLAN 40 hosts to forward logs to SecOps (`9997` Splunk forwarder, `5514` syslog). |
| 4 | Block | Any | `IAM_VLAN40` | `*` | `RFC1918_Private` | `*` | Prevent VLAN 40 sandbox/IAM hosts from probing or pivoting to other private subnets. |
| 5 | Pass | Any | `IAM_VLAN40` | `*` | `!RFC1918_Private` | `*` | Allow VLAN 40 hosts to access the internet for OS updates and package installs. |

---

### 5. AI Workstation Interface (`VLAN 50` — `192.168.50.x/24`)

*Tab:* `Firewall > Rules > VLAN50`

| Order | Action | Protocol | Source | Src Port | Destination | Dest Port | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pass | Any | `AI_VLAN50` | `*` | `192.168.50.1` | `53` | Allow the AI workstation on VLAN 50 to resolve names via Unbound (`192.168.50.1`). |
| 2 | Pass | TCP | `AI_VLAN50` | `*` | `SecOps_Hosts` | `SecOnion_Mgmt_Ports` | Allow scoped security agents/workflows on the AI host to reach Security Onion ports (`22`, `443`). |
| 3 | Pass | TCP | `AI_VLAN50` | `*` | `SecOps_Hosts` | `Splunk_Mgmt_Ports` | Allow AI agents to reach Splunk management/REST API (`8089`), Splunk Web (`8000`), and SSH (`22`). |
| 4 | Pass | TCP | `AI_VLAN50` | `*` | `Unraid_VLAN20` | `445` | Allow AI workflows to read log dumps or artifacts on Unraid SMB shares (`445`). |
| 5 | Block | Any | `AI_VLAN50` | `*` | `RFC1918_Private` | `*` | Block the AI workstation from scanning or reaching other private subnets outside explicit rules. |
| 6 | Pass | Any | `AI_VLAN50` | `*` | `!RFC1918_Private` | `*` | Allow the AI workstation to download models, containers, and updates from WAN. |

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

## Unraid File Shares & Access Rules (`VLAN 20` — `192.168.20.x`)

| Share | Protocol | Authorized Sources | Access Scope & Notes |
| :--- | :--- | :--- | :--- |
| `proxmox-vm-disks` | **NFS** (`2049`) | Proxmox Cluster Nodes, `MGMT_Workstations` | **Read/Write** for Proxmox VM/container disks; isolated from general guests, SecOps, and AI workloads. |
| `proxmox-backups` | **NFS** (`2049`) | Proxmox Cluster Nodes, `MGMT_Workstations` | **Read/Write** for Proxmox backup jobs (`vzdump`) and backup administration. |
| `proxmox-isos` | **NFS** (`2049`) / **SMB** (`445`) | Proxmox Cluster Nodes (NFS), `MGMT_Workstations` (SMB/NFS) | **Read** for Proxmox nodes (OS ISOs/templates); **Read/Write** for `MGMT_Workstations` when staging images. |
| `proxmox-snippets` | **NFS** (`2049`) | Proxmox Cluster Nodes, `MGMT_Workstations` | **Read/Write** for Proxmox snippets/hook scripts and management edits; keep restricted to trusted admin/cluster hosts. |
| `secops-archives` | **NFS** (`2049`) | `SecOps_Hosts` (`VLAN 30`), `MGMT_Workstations` | **Read/Write** for Security Onion/Splunk log archives; **Read/Admin** for management workstation; isolated from `VLAN 50`. |
| `ai-artifacts` | **SMB** (`445`) | `AI_VLAN50` (`VLAN 50`), `MGMT_Workstations` | **Read-only** (`Private` SMB share with scoped credentials) for AI log dumps/datasets; **Read/Write** for management workstation. |

### Share & Storage Guidelines

* **SMB vs. NFS Separation:** Keep `ai-artifacts` on SMB (`445`) separate from `secops-archives` on NFS (`2049`) so raw/retained SIEM archives stay isolated from AI agent staging/read paths.
* **Access Mode:** Use `Private` SMB shares with dedicated credentials and restrict NFS exports to explicit host/subnet entries rather than open network exports.
* **Cache Pool (`2x 512 GB` SATA SSDs):** Align share cache/primary/secondary storage settings with your write-churn and capacity plan.