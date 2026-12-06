# Purple Team Playground
The purpose of this project is to give myself an environment to always continue learning and practice different technologies across multiple sectors of the industry. This is a long term project that will continuously be updated in regards to the technologies I'm using, infrastructures I'm building, and hands on Red-Team and Blue-Team exercise (hence "Purple Team Playground") that I go through, all while implementing local AI for engineering, analysis, offensive security, etc.

I made a note of the plan to use local AI for agentic purposes in my lab, but I would also like to drop a disclaimer that I also implement the use of AI assistants/chatbots to help me develop this project and most optimally document it for you. While AI is not a permanent solution that can replace critical thinking, it is a great way to keep this project going with the limited free time that I have, and ensure problem solving and brainstorming move smooth and efficiently.

## Repository Structure

| Directory | Purpose | Jump In |
| :--- | :--- | :--- |
| **`ai-agents/`** | Local LLM agent prompts, tools & cross-VLAN workflows | [Open Folder](./ai-agents/) |
| **`configs/`** | Switch, firewall & service baseline definitions | [Open Folder](./configs/) |
| **`diagrams/`** | Visual topology exports & diagrams | [Open Folder](./diagrams/) |
| **`docs/adrs/`** | Architecture decisions & rationale | [Open Folder](./docs/adrs/) |
| **`docs/runbooks/`** | Deployment, validation & recovery guides | [Open Folder](./docs/runbooks/) |
| **`iac/ansible/roles/`** | Host configuration & hardening roles | [Open Folder](./IaC/ansible/roles/) |
| **`iac/terraform/`** | Guest & lab infrastructure modules | [Open Folder](./IaC/terraform/) |
|**`milestones/`**| Tracks my phased lab progression (This is where I talk about a lot of the setup for the lab) | [Open Folder](./milestones/)|
| **`operations/`** | Sandbox builds, red/blue drills & active tool runs (This is where a lot of the meat and potatoes of actual lab-use will be) | [Open Folder](./operations/) |


## 🛠️ Core Operational Sectors

| Operational Sector | Strategic Focus |
| :--- | :--- |
| **Hypervisor Architecture & Fleet Management** | High-availability compute, node isolation, out-of-band management, and centralized multi-cluster oversight. |
| **Enterprise Networking & Security Segmentation** | Zero-trust isolation, least-privilege traffic flows, and perimeter control across 5 dedicated subnets/VLANs. |
| **SecOps, Telemetry & Security Analytics** | Unified log ingestion, network threat detection, continuous monitoring, and security information parsing. |
| **Identity, Access & Storage Infrastructure** | Centralized domain directory services paired with reliable network-attached storage and out-of-band access. |
| **Infrastructure-as-Code & Automation** | Declarative VM provisioning, idempotent host configuration, and repeatable lab builds. |
| **Local AI & Agentic SecOps** | Privacy-preserving local LLM inference, log triage, and human-in-the-loop security analysis. |

## 🏗️ Architecture Overview

### Logical Network Segmentation Breakdown
| VLAN ID | Segment Name | Primary Purpose & Scope | Key Hosts / Services |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | **Management & IaC** | Out-of-band/admin access, cluster oversight, and Infrastructure as Code orchestration. | Proxmox VE UI/API, Proxmox Datacenter Manager, Terraform, Ansible, Git workflows, pfSense gateways |
| **VLAN 20** | **Storage** | Centralized network storage, VM images/backups, and shared lab data over a dedicated storage path. | Unraid NAS |
| **VLAN 30** | **SecOps & Monitoring** | Security telemetry ingestion, packet/log analysis, intrusion detection, and threat hunting. | Security Onion, Splunk |
| **VLAN 40** | **Enterprise IAM Labs** | Isolated directory, authentication, and domain policy lab environment on the 3-node Proxmox cluster. | FreeIPA / Active Directory (AD) and test/domain VMs |
| **VLAN 50** | **AI Workstation** | Local LLM hosting and autonomous security agent execution (penetration testing, security engineering, analyst workflows). | Local Agentic AI Workstation / Engine |

### Key Tools and Services
| Tool / Service | Role & Functionality | Primary Lab VLAN |
| :--- | :--- | :--- |
| ![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white) **Proxmox VE** | Bare-metal hypervisor powering virtualization across the SecOps/pfSense host and the 3-node cluster, overseen with Proxmox Datacenter Manager. | **VLAN 10** (Management) |
| ![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat-square&logo=pfsense&logoColor=white) **pfSense** | Virtualized firewall and Layer 3 router managing inter-VLAN routing, stateful filtering, and gateways across VLANs 10–50 plus the ISP WAN uplink. | **VLAN 10** (Gateways for 10–50) |
| ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) **Git / GitHub** | Version control system tracking changes across Ansible playbooks/inventories and Terraform configurations, alongside ADRs, topology diagrams, and documentation. | **VLAN 10** (IaC Control Plane) |
| ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) **Terraform** | Declarative Infrastructure as Code (IaC) tool managing automated VM lifecycle provisioning and lab infrastructure from the management/IaC zone. | **VLAN 10** (Management / IaC) |
| ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) **Ansible** | Agentless configuration management engine automating host configuration, package setup, and repeatable lab orchestration from the management/IaC zone. | **VLAN 10** (Management / IaC) |
| ![Unraid](https://img.shields.io/badge/Unraid-FF8C2F?style=flat-square&logo=linux&logoColor=white) **Unraid** | Centralized network-attached storage (NAS) hosting shared lab storage, VM/backup targets, and cached storage pools over the dedicated storage VLAN. | **VLAN 20** (Storage) |
| ![Security Onion](https://img.shields.io/badge/Security_Onion-1E88E5?style=flat-square&logo=linux&logoColor=white) **Security Onion** | Security monitoring suite delivering network security monitoring, full packet capture, intrusion detection, and threat-hunting workflows. | **VLAN 30** (SecOps & Monitoring) |
| ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white) **Splunk** | SIEM engine ingesting, indexing, and searching security logs, telemetry, and system events for log analysis and incident response. | **VLAN 30** (SecOps & Monitoring) |
| ![FreeIPA](https://img.shields.io/badge/FreeIPA_/_Active_Directory-FF6600?style=flat-square&logo=redhat&logoColor=white) **FreeIPA / Active Directory** | Enterprise directory and identity services managing centralized authentication, Kerberos/LDAP policies, and domain testing on the 3-node cluster. | **VLAN 40** (Enterprise IAM Labs) |
| ![Ollama](https://img.shields.io/badge/Local_Agentic_AI-000000?style=flat-square&logo=ollama&logoColor=white) **Local Agentic AI** | On-premise LLMs and autonomous agents running on the AI Workstation for penetration testing, security engineering, and security analyst workflows. | **VLAN 50** (AI Workstation) |

### Basic Network and Infrastructure Diagram

```mermaid
flowchart TB
    WAN(["ISP WAN Uplink"])

    subgraph SECOPS_HOST["SecOps & pfSense Host (1TB NVMe)"]
        PF{{"pfSense Firewall / Router<br/>VLANs 10, 20, 30, 40, 50"}}
        VSW["Proxmox Virtual Switch<br/>VLAN-Aware Bridge"]
        SECOPS_SVC["Security Onion, Splunk & PDM<br/>VLAN 30 SecOps / VLAN 10 Mgmt"]
    end

    subgraph SW_HOST["TP-Link TL-SG108E Switch"]
        TPLINK["8-Port Smart Switch<br/>802.1Q VLANs & PVIDs"]
    end

    subgraph CLUSTER_HOSTS["3-Node Proxmox Cluster (3x Laptops, 500GB NVMe Each)"]
        N1(["Node 1"])
        N2(["Node 2"])
        N3(["Node 3"])
        IAM["Enterprise IAM Labs (FreeIPA / AD)<br/>VLAN 40"]
    end

    subgraph AI_HOST["AI Workstation (Ryzen 9 9950X3D, RTX 4090, 128GB DDR5)"]
        AI["Local LLM & Security Agents<br/>VLAN 50"]
    end

    subgraph NAS_HOST["Unraid NAS Host"]
        NAS[("Unraid Shares, VMs & Logs<br/>VLAN 20")]
    end

    WAN <-->|"WAN Uplink"| PF
    PF <-->|"Virtual Bridge"| VSW
    VSW <-->|"VLANs 30 & 10"| SECOPS_SVC
    VSW <-->|"802.1Q Trunk (Port 1)"| TPLINK

    TPLINK <-->|"Port 2 (VLAN 10/40)"| N1
    TPLINK <-->|"Port 3 (VLAN 10/40)"| N2
    TPLINK <-->|"Port 4 (VLAN 10/40)"| N3
    TPLINK <-->|"Port 6 (VLAN 50)"| AI
    TPLINK <-->|"Port 5 (VLAN 20)"| NAS

    N1 --- IAM
    N2 --- IAM
    N3 --- IAM

    classDef edge fill:#eef4ff,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef host fill:#eff6ff,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    classDef vsw fill:#ecfeff,stroke:#0891b2,stroke-width:1.5px,color:#0f172a
    classDef sw fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px,color:#0f172a
    classDef cluster fill:#faf5ff,stroke:#9333ea,stroke-width:1.5px,color:#0f172a
    classDef iam fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef endp fill:#fdf2f8,stroke:#db2777,stroke-width:1.5px,color:#0f172a
    classDef stor fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a

    class WAN edge
    class PF,SECOPS_SVC host
    class VSW vsw
    class TPLINK sw
    class N1,N2,N3 cluster
    class IAM iam
    class AI endp
    class NAS stor
```
## Hardware & Node Inventory

* **SecOps & pfSense Host (SFF PC — 1 TB Local NVMe):** Serves as the primary edge router and network gateway running pfSense. Manages all 5 inter-VLAN routing interfaces, Unbound DNS, and a Proxmox virtual switch trunk bridge. Also hosts the core SecOps monitoring stack (Security Onion, Splunk) on VLAN 40 and management services on VLAN 10.
* **Physical Network Switch (TP-Link TL-SG108E — 8-Port Smart Switch):** Acts as the central 802.1Q hardware switching layer. Port 1 receives the tagged VLAN trunk from the pfSense host, while Ports 2–8 deliver targeted tagged/untagged traffic and PVIDs to the Proxmox cluster nodes, Unraid NAS, AI Workstation, and dedicated management drops.
* **3-Node Proxmox VE Cluster (3x Laptops — 500 GB Local NVMe Each):** A high-availability compute fleet configured for practicing enterprise integration, cluster orchestration, and identity management. Hosts the VLAN 30 environment (FreeIPA / Active Directory) alongside centralized management via Proxmox Datacenter Manager.
* **AI Workstation (AMD Ryzen 9 9950X3D / NVIDIA RTX 4090 / 128 GB DDR5):** Bare-metal desktop host on VLAN 50 running local LLM runtimes (vLLM / Ollama). Operates autonomous, least-privilege security agents that execute cross-VLAN tasks: parsing log shares on VLAN 20, auditing IAM policies on VLAN 30, analyzing SIEM telemetry on VLAN 40, and generating IaC playbooks on VLAN 10.
* **Unraid NAS Host (512 GB SSD Cache Pool (2 sata SSDs in raid 1)):** Centralized storage node residing on VLAN 20. Provides high-throughput NFS/SMB shares for Proxmox cluster VM storage, automated backup targets, and persistent log archives consumed by local AI agents and SecOps tooling.
## Local Agentic AI & Autonomous Security Operations
 (Implementation is pending general infrastructure completion)

To maintain strict data privacy, zero external API latency, and complete off-grid autonomy, the lab leverages local LLM models and specialized agentic frameworks hosted on my local workstation (**VLAN 50**). My setup for my local llm work is powered by an **AMD Ryzen 9 9950X3D CPU**, **NVIDIA RTX 4090 GPU (24GB VRAM)**, and **128 GB of DDR5 RAM**.

Operating under least-privilege pfSense firewall rules, these autonomous agents interact with lab infrastructure across **VLAN 10** (IaC/Management control planes), **VLAN 40** (Enterprise IAM & domain targets), and **VLAN 30** (SecOps/Monitoring telemetry)—as well as **VLAN 20** (Storage) for automated log parsing on shared Unraid network stores to execute domain-specific security workflows. Access to specific VLANs is determined and configured based of off each agents intended role/responsibility.

---

### Specialized Security Agent Roles

#### 🔴 Penetration Testing & Red Teaming Agents
* **Automated Reconnaissance & Attack Surface Mapping:** Coordinates network sweeps, enumerates target service banners, and maps entry points across lab VLANs without requiring manual command syntax construction.
* **Exploit Payload Crafting & Verification:** Generates customized proof-of-concept (PoC) scripts and payload variants tailored to detected vulnerabilities inside isolated lab targets.
* **Post-Exploitation & Privilege Escalation Analysis:** Parses local configuration dumps, system logs, and directory structures across VLAN 40 to highlight potential escalation paths and misconfigured permissions.

#### 🛡️ Security Engineering & Infrastructure Agents
* **Automated Hardening & Playbook Generation:** Converts security baseline audit findings into ready-to-test Ansible playbooks and Terraform updates for rapid deployment across Proxmox nodes on VLAN 10.
* **Firewall & ACL Policy Auditing:** Evaluates complex pfSense rulesets, routing tables, and 802.1Q VLAN boundary definitions to flag unintended inter-VLAN exposure or gateway leaks.
* **Detection Rule Engineering:** Synthesizes threat intelligence and vulnerability details into actionable Sigma, Snort, and YARA rules for immediate ingestion by monitoring sensors.

#### 🔵 Security Analyst & Threat Hunting Agents
* **SIEM Alert Triage & Context Aggregation:** Ingests raw security telemetry from Splunk and Security Onion on VLAN 30 to synthesize high-confidence incident summaries and reconstruct attack timelines.
* **PCAP & Traffic Anomaly Parsing:** Analyzes full packet captures to detect hidden command-and-control (C2) beaconing patterns, unauthorized DNS tunneling, or unexpected protocol deviations.
* **Automated Network Share & Log Store Auditing:** Queries network storage shares on VLAN 20 (Unraid NAS) to extract, structure, and parse archived log stores for long-term threat-hunting correlations.
* **Automated Incident Response (IR) Playbooks:** Generates step-by-step mitigation workflows, containment instructions, and remediation checklists tailored to specific detection alerts.

<!--  
- ✅
- ⬜
-->
## Implementation & Milestone Checklist
This is a brief checklist for the key milestone that need to be reach for the infrastructure to be at a good point where it can be considered "operational". Although half of the fun for me is building the infrastructure and getting all of these moving parts to communicate with each other in a secure and organized fashion, the point of this project is to also get hands on operational experience using different tools.

To get a more in depth understanding of where I'm at on the project and what I'm working on, check out the [milestones](./milestones/) directory.

### 1. [Network Fabric & Edge (VLANs 10–50)](./milestones/01-network-fabric-and-edge/)
- ⬜ Configure 802.1Q VLANs (10, 20, 30, 40, 50) and trunk/access ports on switches (verify inter-switch trunking and port PVIDs across TP-Link and Netgear switches)
- ⬜ Deploy and baseline pfSense routing, DNS, and inter-VLAN firewall rules (set gateways for VLANs 10–50, isolate WAN uplink, and create break-glass admin access)
- ⬜ Verify SecOps/pfSense Proxmox host networking and 1 TB NVMe storage layout (confirm dual-NIC separation and VLAN routing into the LAN interface)

### 2. [Storage & Hypervisor Fleet](./milestones/02-storage-and-hypervisor-fleet/)
- ⬜ Stand up Unraid NAS on VLAN 20 with shares for VMs, backups, and log archives (verify cache pool health and NFS/SMB exports for lab nodes and log parsing)
- ⬜ Bring up the 3-node Proxmox VE cluster (500 GB NVMe each) and Proxmox Datacenter Manager (confirm cluster quorum, storage pools, and centralized PDM fleet visibility)

### 3. [IaC & Git Control Plane (VLAN 10)](./milestones/03-iac-and-git-control-plane/)
- ⬜ Initialize internal Git repository structure for IaC development (sanitize secrets/IPs and establish branch/commit conventions for lab changes)
- ⬜ Configure Terraform providers and base VM/template modules on VLAN 10 (test repeatable provisioning and teardown of lab guests)
- ⬜ Build Ansible inventories and baseline hardening/service playbooks on VLAN 10 (automate OS bootstrapping, SSH/auth baselines, and log forwarder setup)

### 4. [Enterprise IAM & SecOps (VLANs 40 & 30)](./milestones/04-enterprise-iam-and-secops/)
- ⬜ Deploy Enterprise IAM lab (FreeIPA / Active Directory) on VLAN 40 (validate LDAP/Kerberos authentication, DNS integration, and domain test clients)
- ⬜ Deploy Security Onion and Splunk on VLAN 30 and verify telemetry ingestion (confirm IDS/PCAP capture, forwarder log shipping, and baseline dashboards)

### 5. [Local Agentic AI (VLAN 50)](./milestones/05-local-agentic-ai/)
- ⬜ Provision local LLM runtime (Ollama / vLLM) on VLAN 50 workstation (verify GPU acceleration on RTX 4090 with Ryzen 9 9950X3D and 128 GB DDR5)
- ⬜ Connect read-only and scoped security agents to VLANs 10, 20, 30, and 40 (enforce least-privilege pfSense rules for SIEM triage, log share parsing, and IaC/policy drafting)
