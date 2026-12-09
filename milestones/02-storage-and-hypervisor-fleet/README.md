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
- **Evidence:**
  - ![Unraid network connectivity and firewall rule test](./screenshots/unraid_network_connectivity_and_firewall_test.PNG)<br>
  Figure 4.1 - Screenshot of pings originating from unraid to verify network connectivity. All of the firewall rules are denying access and blocking the pings to the gateways for the other vlans, but the default gateway for the Storage VLAN 20 is accessible through the vNIC and an external IP (8.8.8.8) is accessible through the WAN interface. Recall in the firewall rules we established (rules table accessible in the [configs](../../configs/README.md#firewall-rules) directory), default deny rules are preventing access to the interfaces of other VLANs, but there is rule on the VLAN 20 interface to allow traffic to external networks through the wan interface.<br><br>

---

## #5: Bring up the 3-Node Proxmox VE Cluster (500 GB NVMe each) and Proxmox Datacenter Manager

- **Status:** In Progress
- **Scope:** Confirm cluster quorum, storage pools, and centralized PDM fleet visibility.

### Overall Configuration & Proof
- **Configuration:** Join the three Proxmox VE nodes (500 GB NVMe each) into a healthy cluster with shared/local storage pools defined, and enroll nodes into Proxmox Datacenter Manager.
- **How to Prove Functionality:** Verify cluster membership and quorum status across all three nodes, and confirm PDM displays node health, and resources.
- **Evidence:**
  - ![Proxmox Cluster Setup Confirmation](./screenshots/Proxmox_Cluster_Confirmation.PNG)<br>
  Figure 5.1 - Proxmox VE view from a cluster node showing connectivity of all three nodes<br><br>
  - ![Proxmox Datacenter Manager Dashboard ](./screenshots/Proxmox_Datacenter_Manager_Dashboard.PNG)<br>
  Figure 5.2 - Proxmox Datacenter Manger dashboard that displays SecOps Node connection and the 3 Laptop Cluster connection along with resource consumption and status of running VMs.
 