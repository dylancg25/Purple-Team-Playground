# Enterprise Hybrid Home Lab, SecOps & AI Engineering Pipeline

A modular, enterprise-focused home lab engineered to practice **System Administration**, **Identity & Access Management (IAM)**, **Infrastructure-as-Code (IaC)**, **Security Operations (SecOps)**, and **Local AI/LLM Security Automation**.

This repository documents the multi-host hypervisor architecture, network segmentation, centralized logging pipelines, local AI agent integration, and Ansible/Terraform automation playbooks.

---

## 🏗️ Architecture Overview

The infrastructure is logically organized into four operational zones:
1. **Network, DNS & SecOps Host (Standalone Proxmox VE):** Handles perimeter routing (pfSense), centralized DNS (Unbound), threat detection (Security Onion), SIEM log analytics (Splunk), and fleet management via Proxmox Datacenter Manager (PDM).
2. **Enterprise Compute Cluster (3-Node Proxmox VE):** A dedicated 3-laptop high-availability cluster utilizing Corosync quorum and shared storage (UnRAID NFS) for active directory services, automation control nodes, and test workloads.
3. **AI & SecOps Workstation (Bare-Metal Workstation):** High-performance workstation equipped with an **AMD Ryzen 9 9950X3D** (16 cores / 32 threads, Zen 5 with 3D V-Cache), **NVIDIA RTX 4090 (24 GB VRAM)**, and **128 GB DDR5 RAM**, dedicated to running local, privacy-preserving LLMs (via Ollama/vLLM) and autonomous security agents for log analysis, threat hunting, and automated playbook generation.
4. **Shared Storage (UnRAID NAS):** Centralized NFS/SMB storage for VM templates, shared disk images, backup retention, and local AI model weights.

```mermaid
flowchart TB
    subgraph EdgeAndSecOps["Network, DNS & SecOps Host (Proxmox VE)"]
        FW["pfSense Firewall & Router\n(VLANs + Unbound DNS)"]
        PDM["Proxmox Datacenter Manager\n(Unified Web UI)"]
        SO["Security Onion\n(Network Monitoring / IDS)"]
        SPLUNK["Splunk\n(SIEM & Log Indexing)"]
    end

    subgraph LabCluster["3-Laptop Proxmox Cluster (Corosync Quorum)"]
        L1["Laptop Node 1\n(Proxmox VE)"]
        L2["Laptop Node 2\n(Proxmox VE)"]
        L3["Laptop Node 3\n(Proxmox VE)"]
        IAM["Identity & Automation VMs\n(FreeIPA / AD + Ansible)"]
    end

    subgraph AIWorkstation["AI & SecOps Workstation (Bare-Metal)"]
        CPU_GPU["Ryzen 9 9950X3D (16C/32T) + RTX 4090 (24GB)\n+ 128GB DDR5"]
        OLLAMA["Local LLM Inference Engine\n(Ollama / vLLM)"]
        AGENTS["Security & Automation Agents\n(Threat Hunting & Triage)"]
    end

    subgraph Storage["Shared Storage"]
        UNRAID["UnRAID NAS\n(NFS / Shared VM Storage & Model Backing)"]
    end

    FW <-->|"VLAN Routing & DNS"| LabCluster
    FW <-->|"VLAN Routing & DNS"| UNRAID
    FW <-->|"VLAN Routing & API Access"| AIWorkstation
    FW <-->|"Internal VLANs & Traffic"| SO
    FW <-->|"Internal Routing"| SPLUNK

    LabCluster <-->|"Shared VM Storage (NFS)"| UNRAID
    LabCluster -->|"Syslog / Forwarder Logs"| SPLUNK
    LabCluster -.->|"Mirrored / Routed Traffic"| SO

    AGENTS -.->|"Read-Only Log Queries (API)"| SPLUNK
    AGENTS -.->|"Local Model Ingestion"| OLLAMA
    CPU_GPU --- OLLAMA

    PDM -.->|"API Monitoring & Control"| LabCluster
    PDM -.->|"API Monitoring & Control"| EdgeAndSecOps

    L1 <-->|"Corosync"| L2
    L2 <-->|"Corosync"| L3
    L1 <-->|"Corosync"| L3
    IAM --- L1
