# Milestones & Verification Proofs
## Purpose of the `milestones/` Directory

The `milestones/` directory holds implementation progress, verification summaries, command snippets, exported configurations, and screenshots for each home lab build step. Each section lives in its own folder with a `README.md`, `artifacts/`, and `screenshots/` in order to improve structure and cleanliness.

---

## Milestone Overview (#1–#14)

### 1. Network Fabric & Edge (VLANs 10–50)
- **#1 Configure 802.1Q VLANs (10, 20, 30, 40, 50) and port PVIDs on single smart switch** — [01-network-fabric-and-edge/README.md](./01-network-fabric-and-edge/README.md)  
  Defines tagged VLANs and port PVID assignments across the smart switch for pfSense, Proxmox hosts, Unraid, and the AI workstation.
- **#2 Deploy and baseline pfSense routing, DNS, and inter-VLAN firewall rules** — [01-network-fabric-and-edge/README.md](./01-network-fabric-and-edge/README.md)  
  Sets up segment gateways, DNS resolution, WAN isolation, and baseline inter-VLAN allow/block rules.
- **#3 Verify SecOps/pfSense Proxmox host networking and 1 TB NVMe storage layout** — [01-network-fabric-and-edge/README.md](./01-network-fabric-and-edge/README.md)  
  Confirms WAN, LAN/VLAN trunking, and host management separation across the host's NICs alongside local 1 TB NVMe datastore availability.

### 2. Storage & Hypervisor Fleet
- **#4 Stand up Unraid NAS on VLAN 20 with shares for VMs, backups, and log archives** — [02-storage-and-hypervisor-fleet/README.md](./02-storage-and-hypervisor-fleet/README.md)  
  Configures VLAN 20 storage networking, cache pool health, and NFS/SMB shares for VMs, backups, and log archives.
- **#5 Bring up the 3-node Proxmox VE cluster (500 GB NVMe each) and Proxmox Datacenter Manager** — [02-storage-and-hypervisor-fleet/README.md](./02-storage-and-hypervisor-fleet/README.md)  
  Joins the three Proxmox VE nodes into a quorum cluster with local NVMe storage pools and centralized Proxmox Datacenter Manager oversight.

### 3. IaC & Git Control Plane (VLAN 10)
- **#6 Initialize internal Git repository structure for IaC development** — [03-iac-and-git-control-plane/README.md](./03-iac-and-git-control-plane/README.md)  
  Sets up internal Git structure, `.gitignore` rules, and branch/commit practices for developing IaC code safely.
- **#7 Configure Terraform providers and base VM/template modules on VLAN 10** — [03-iac-and-git-control-plane/README.md](./03-iac-and-git-control-plane/README.md)  
  Builds reusable Terraform modules and validates repeatable guest provisioning and teardown.
- **#8 Build Ansible inventories and baseline hardening/service playbooks on VLAN 10** — [03-iac-and-git-control-plane/README.md](./03-iac-and-git-control-plane/README.md)  
  Creates role/VLAN inventories and idempotent playbooks for OS hardening, SSH/auth baselines, and log forwarders.

### 4. Enterprise IAM & SecOps (VLANs 30 & 40)
- **#9 Deploy Enterprise IAM lab (FreeIPA / Active Directory) on VLAN 30** — [04-enterprise-iam-and-secops/README.md](./04-enterprise-iam-and-secops/README.md)  
  Deploys directory identity, DNS integration, authentication policies, and joined test clients on VLAN 30.
- **#10 Deploy Security Onion and Splunk on VLAN 40 and verify telemetry ingestion** — [04-enterprise-iam-and-secops/README.md](./04-enterprise-iam-and-secops/README.md)  
  Sets up packet/IDS capture and log ingestion into Splunk and Security Onion with baseline dashboards.

### 5. Local Agentic AI (VLAN 50)
- **#11 Provision local LLM runtime (Ollama / vLLM) on VLAN 50 workstation** — [05-local-agentic-ai/README.md](./05-local-agentic-ai/README.md)  
  Configures local GPU-accelerated LLM serving on the Ryzen 9 9950X3D, RTX 4090, and 128 GB DDR5 workstation.
- **#12 Connect read-only and scoped security agents to VLANs 10, 20, 30, and 40** — [05-local-agentic-ai/README.md](./05-local-agentic-ai/README.md)  
  Applies least-privilege firewall rules and scoped access so agents can query telemetry, parse log shares, or assist with IaC/policy workflows safely.

### 6. Operations & Active Exercises (`operations/`)
- **#13 Create `operations/` `README.md` and structure `enterprise-sandbox`, `red-team`, and `blue-team` directories** — [06-operations-and-active-exercises/README.md](./06-operations-and-active-exercises/README.md)  
  Establishes exercise folders, logging conventions, MITRE ATT&CK mapping formats, and artifact retention rules.
- **#14 Document initial enterprise sandbox build and red/blue validation runbooks in `operations/`** — [06-operations-and-active-exercises/README.md](./06-operations-and-active-exercises/README.md)  
  Records sandbox deployment steps, simulated attack/defense runs, and observed detection telemetry.

---

## Proof & Sanitization Conventions

- Keep short verification notes and small command outputs inline inside each section's `README.md`.
- Place large exports, full command logs, and screenshots inside `./<section-folder>/artifacts/` and `./<section-folder>/screenshots/`.
- Strip passwords, tokens, keys, cookies, and sensitive identifiers before saving or sharing files.