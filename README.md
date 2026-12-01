# Purple Team Playground
The purpose of this project is to give myself an environment to always continue learning and practice different technologies across multiple sectors of the industry. This is a long term project that will continuously be updated in regards to the technologies I'm using, infrastructures I'm building, and hands on Red-Team and Blue-Team exercise (hence "Purple Team Playground") that I go through, all while implementing local AI for engineering, analysis, offensive security, etc.

I made a note of the plan to use local AI for agentic purposes in my lab, but I would also like to drop a disclaimer that I also implement the use of AI assistants/chatbots to help me develop this project and most optimally document it for you. While AI is not a permanent solution that can replace critical thinking, it is a great way to keep this project going with the limited free time that I have, and ensure problem solving and brainstorming move smooth and efficiently.

## 🛠️ Core Operational Sectors & Implemented Tools

| Operational Sector | Strategic Focus | Implemented Tools & Stack |
| :--- | :--- | :--- |
| **Hypervisor Architecture & Fleet Management** | High-availability compute, node isolation, out-of-band management, and centralized multi-cluster oversight. | • **Proxmox VE (3-Node Laptop Cluster):** Corosync quorum compute cluster.<br>• **Proxmox VE (SecOps/Edge Host):** Dedicated hypervisor for routing and SecOps.<br>• **Proxmox Datacenter Manager (PDM):** Cross-cluster visibility and management. |
| **Enterprise Networking & Security Segmentation** | Zero-trust isolation, least-privilege traffic flows, and perimeter control across 5 dedicated subnets/VLANs. | • **pfSense:** Core perimeter firewall and router.<br>• **Unbound DNS:** Centralized local DNS resolution and host overrides.<br>• **Network VLANs:** Management (VLAN 10), Storage (VLAN 20), Enterprise IAM (VLAN 30), SecOps (VLAN 40), AI Engine (VLAN 50). |
| **SecOps, Telemetry & Security Analytics** | Unified log ingestion, network threat detection, continuous monitoring, and security information parsing. | • **Splunk & Universal Forwarders:** SIEM log indexing, parsing, and audit analytics.<br>• **Security Onion:** Network Intrusion Detection (IDS), sensor monitoring, and traffic analysis.<br>
| **Identity, Access & Storage Infrastructure** | Centralized domain directory services paired with reliable network-attached storage and out-of-band access. | • **FreeIPA / Active Directory (AD):** LDAP/Kerberos central domain authentication.<br>• **UnRAID NAS:** NFS datastores for shared VM images, backups, and model weights.<br>• **Break-Glass Auth:** Out-of-band local admin accounts on pfSense/Proxmox to avoid lockout loops. |
| **Infrastructure-as-Code & Automation** | Declarative VM provisioning, idempotent host configuration, and repeatable lab builds. | • **Terraform:** Declarative Proxmox guest and template provisioning.<br>• **Ansible:** Idempotent OS bootstrapping, hardening, and role-based configuration.<br>• **Git & ADRs:** Versioned architecture records, runbooks, and sanitized lab configs. |
| **Local AI & Agentic SecOps** | Privacy-preserving local LLM inference, log triage, and human-in-the-loop security analysis. | • **Ryzen 9 9950X3D + RTX 4090 + 128 GB DDR5:** Bare-metal local inference and agent workstation.<br>• **Ollama / vLLM:** Local open-weight model serving without external telemetry leaks.<br>• **Read-Only Security Agents:** Alert enrichment, log querying, and draft playbook generation. |



## 🏗️ Architecture Overview

The infrastructure is organized into four operational zones (see [full architecture details](docs/architecture.md) for VLAN IDs, IP subnets, firewall segmentation policies, hardware specifications, and telemetry/AI data flows):

1. **Network, DNS & SecOps Host (Standalone Proxmox VE):** Handles perimeter routing (pfSense), centralized DNS (Unbound), network threat detection (Security Onion), SIEM log analytics (Splunk), and out-of-band fleet visibility via Proxmox Datacenter Manager (PDM).
2. **Management & Compute Cluster (3-Node Proxmox VE):** A 3-laptop high-availability cluster using Corosync quorum and shared NFS storage (UnRAID), hosting **Terraform and Ansible** on the **Management** zone (`VLAN 10`) alongside identity services (FreeIPA / Active Directory) and test workloads on isolated VLANs.
3. **AI & SecOps Workstation (Bare-Metal Workstation):** Equipped with an **AMD Ryzen 9 9950X3D** (16 cores / 32 threads), **NVIDIA RTX 4090 (24 GB VRAM)**, and **128 GB DDR5 RAM**, running local LLMs (Ollama / vLLM) and read-only security agents for log triage, threat hunting, and draft playbook generation with human-in-the-loop approval.
4. **Shared Storage (UnRAID NAS):** Centralized NFS/SMB storage for VM templates, shared disk images, backups, Terraform/Ansible state backups, and local AI model weights.

```mermaid
flowchart TB
    subgraph EDGE["WAN Uplink"]
        WAN(["ISP WAN Uplink"])
    end

    subgraph SECOPS_PF_HOST["SecOps & pfSense Proxmox Host"]
        PF{{"pfSense Router / Firewall<br/>VLAN Gateways: 10, 20, 30, 40, 50"}}
        VSW["Proxmox Virtual Switch<br/>VLAN-Aware Bridge & Trunking"]
        SECOPS_SVC["SecOps & Mgmt Services<br/>VLAN 40 SecOps / VLAN 10 Mgmt"]
    end

    subgraph SWITCH_FABRIC["Physical Switching Layer"]
        TPLINK["TP-Link 8-Port Switch<br/>802.1Q VLANs & PVIDs"]
        NETGEAR["Netgear 8-Port Switch<br/>Cluster Access & Uplink"]
    end

    subgraph CLUSTER_ZONE["3-Node Proxmox Cluster"]
        N1(["Cluster Node 1"])
        N2(["Cluster Node 2"])
        N3(["Cluster Node 3"])
        IAM["Enterprise IAM Labs<br/>VLAN 30"]
    end

    subgraph ENDPOINTS["Endpoints"]
        AI["AI Workstation / Engine<br/>VLAN 50"]
    end

    subgraph STORAGE["Storage"]
        NAS[("Unraid NAS<br/>VLAN 20")]
    end

    WAN <-->|"WAN Uplink"| PF
    PF <-->|"Virtual Switch"| VSW
    VSW <-->|"VLAN 40 & VLAN 10"| SECOPS_SVC
    VSW <-->|"802.1Q Trunk"| TPLINK

    TPLINK <-->|"Inter-Switch VLAN Link"| NETGEAR
    NETGEAR <-->|"Cluster, VLAN 10 & VLAN 30"| N1
    NETGEAR <-->|"Cluster, VLAN 10 & VLAN 30"| N2
    NETGEAR <-->|"Cluster, VLAN 10 & VLAN 30"| N3

    IAM --- N1
    IAM --- N2
    IAM --- N3

    TPLINK <-->|"VLAN 50"| AI
    TPLINK <-->|"VLAN 20"| NAS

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
    class TPLINK,NETGEAR sw
    class N1,N2,N3 cluster
    class IAM iam
    class AI endp
    class NAS stor
```

## Implementation Milestones

#### Phase 1: Perimeter Network & Storage Baseline
- ✅ Configure pfSense router and establish core VLAN boundaries (Management, Storage, Compute, SecOps, AI).
- ⬜ Configure Unbound DNS for centralized local resolution and internal zone overrides.
- ✅ Provision UnRAID NAS with dedicated NFS datastore shares for hypervisor backing and backup archives.

#### Phase 2: Edge SecOps & Fleet Management Host
- ✅ Provision standalone Proxmox VE hypervisor dedicated to core routing and security services.
- ✅ Deploy Splunk SIEM Indexer and Security Onion sensor stack.
- ✅ Install Proxmox Datacenter Manager (PDM) for out-of-band fleet visibility across all hypervisors.

#### Phase 3: High-Availability Compute Cluster
- ✅ Install Proxmox VE across 3 laptop hardware nodes.
- ✅ Configure Corosync cluster state to establish reliable 3-node quorum.
- ⬜ Attach UnRAID shared storage over dedicated VLAN 20 for central VM disk image storage.

#### Phase 4: Enterprise Identity & IaC Automation
- ⬜ Deploy directory services (FreeIPA / Active Directory) for centralized LDAP/Kerberos domain authentication.
- ⬜ Establish out-of-band "break-glass" administrative accounts on hypervisors and firewalls to prevent lockout loops.
- ⬜ Standardize node deployment workflows using idempotent Ansible playbooks and Terraform manifests.

#### Phase 5: Security Telemetry & Log Pipeline Ingestion
- ⬜ Install Splunk Universal Forwarders and configure `rsyslog` daemons across compute nodes.
- ✅ Establish SPAN/TAP port mirroring from pfSense to Security Onion for network intrusion detection (IDS).
- ⬜ Build custom SIEM parsing rules and audit logging dashboards.

#### Phase 6: Local AI & Agentic SecOps Integration
- ⬜ Deploy Ollama/vLLM inference engines on bare-metal hardware (Ryzen 9 9950X3D / RTX 4090 / 128 GB DDR5).
- ⬜ Integrate local security agents with Splunk REST APIs using read-only service account tokens.
- ⬜ Implement human-in-the-loop (HITL) approval workflows for AI-generated operational runbooks and proposed fixes.
