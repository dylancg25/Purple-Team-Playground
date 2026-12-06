# 2. Storage & Hypervisor Fleet

- **Checklist Items:** #4, #5
- **Last Updated:** 12-04-2026
- **Asset Folder:** `./artifacts/` and `./screenshots/`

---

## #4: Stand up Unraid NAS on VLAN 20 with Shares for VMs, Backups, and Log Archives

- **Status:** In Progress
- **Scope:** Verify cache pool health and NFS/SMB exports for lab nodes and log parsing.

### Overall Configuration & Proof
- **Configuration:** Attach Unraid storage networking on VLAN 20, configure cache/array health, and publish dedicated shares/exports for VMs, backups, and log archives with appropriate access permissions.
- **How to Prove Functionality:** Confirm interface link/IP status on VLAN 20, verify cache/pool health and active NFS/SMB exports, and mount test shares from an authorized client to read/write files cleanly.
<!--- **Evidence:**
  - ![Unraid VLAN 20 Shares & Storage](./screenshots/unraid-vlan20-shares.png)
  - [Unraid VLAN 20 Exports & Status](./artifacts/unraid-vlan20-exports.txt)
-->
---

## #5: Bring up the 3-Node Proxmox VE Cluster (500 GB NVMe each) and Proxmox Datacenter Manager

- **Status:** In Progress
- **Scope:** Confirm cluster quorum, storage pools, and centralized PDM fleet visibility.

### Overall Configuration & Proof
- **Configuration:** Join the three Proxmox VE nodes (500 GB NVMe each) into a healthy cluster with shared/local storage pools defined, and enroll nodes into Proxmox Datacenter Manager.
- **How to Prove Functionality:** Verify cluster membership and quorum status across all three nodes, test VM/CT lifecycle or migration behavior, and confirm PDM displays node health, resources, and task status.
<!--- **Evidence:**
  - ![Proxmox Cluster & PDM Dashboard](./screenshots/proxmox-cluster-pdm-dashboard.png)
  - [Proxmox Cluster & PDM Status](./artifacts/proxmox-cluster-pdm-status.txt)
  -->