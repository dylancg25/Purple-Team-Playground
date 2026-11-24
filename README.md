# Purple-Team-Playground
This is documentation for my homelab configuration along with red team and blue team hands on demonstrations. It allows me to constantly learn tools and skills in the industry while also providing tangible evidence of competency.

The goal of this project at the base line is to always be learning, and to do so in a manner where I actually practice the skills which cements the learning and builds operational proficiency.
# Enterprise Hybrid Home Lab & SecOps Telemetry Pipeline

A modular, enterprise-focused home lab engineered to practice **System Administration**, **Identity & Access Management (IAM)**, **Infrastructure-as-Code (IaC)**, and **Security Operations (SecOps)**.

This repository documents the dual-host hypervisor architecture, network segmentation, centralized logging pipelines, and Ansible/Terraform automation playbooks.

---

## 🏗️ Architecture Overview

The infrastructure is split into two primary operational zones:
1. **Network, DNS & SecOps Host (Standalone Proxmox VE):** Hosts core network perimeter routing (pfSense), centralized DNS (Unbound), threat detection (Security Onion), SIEM log analytics (Splunk), and multi-cluster visibility via Proxmox Datacenter Manager (PDM).
2. **Enterprise Compute Cluster (3-Node Proxmox VE):** A dedicated 3-laptop high-availability cluster utilizing Corosync quorum and shared storage (UnRAID NFS) for active directory services, automation control nodes, and test workloads.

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

    subgraph Storage["Shared Storage"]
        UNRAID["UnRAID NAS\n(NFS / Shared VM Storage)"]
    end

    FW <-->|"VLAN Routing & DNS"| LabCluster
    FW <-->|"VLAN Routing & DNS"| UNRAID
    FW <-->|"Internal VLANs & Traffic"| SO
    FW <-->|"Internal Routing"| SPLUNK

    LabCluster <-->|"Shared VM Storage (NFS)"| UNRAID
    LabCluster -->|"Syslog / Forwarder Logs"| SPLUNK
    LabCluster -.->|"Mirrored / Routed Traffic"| SO

    PDM -.->|"API Monitoring & Control"| LabCluster
    PDM -.->|"API Monitoring & Control"| EdgeAndSecOps

    L1 <-->|"Corosync"| L2
    L2 <-->|"Corosync"| L3
    L1 <-->|"Corosync"| L3
    IAM --- L1
