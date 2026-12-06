# 1. Network Fabric & Edge (VLANs 10–50)

> **Note:** VLAN 10 is **not configured yet**. `192.168.10.x/24` is currently running over **VLAN 1 (untagged)** until VLAN 10 is cut over cleanly.

- **Checklist Items:** #1, #2, #3
- **Last Updated:** 12-06-2026
- **Asset Folder:** `./artifacts/` and `./screenshots/`

---

## #1: Configure 802.1Q VLANs (10, 20, 30, 40, 50) and Port PVIDs on Single Smart Switch

- **Status:** Complete
- **Scope:** Assign access/trunk ports for pfSense uplink, Proxmox cluster, Unraid NAS, and AI workstation.

### Overall Configuration & Proof
- **Configuration:** Define 802.1Q [VLAN memberships and port PVIDs](../../configs/README.md#tp-link-tl-sg108e-hardware-port-map) across switch ports so trunk links carry tagged VLANs cleanly and access ports match expected host subnets.
- **How to Prove Functionality:** Inspect the switch's 802.1Q VLAN table and PVID settings, confirm active link states, and verify port counters increment without drop/error spikes during test traffic.
- **Evidence:**
  - ![802.1Q VLAN Table](./screenshots/tp-link_switch_vlan_mapping.PNG)<br>
  VLAN table for the tp-link switch.<br><br>
  - ![802.1Q PVID Table](./screenshots/tp-link_switch_PVID_mapping.PNG)<br>
  PVID table for the tp-link switch. For not PVID is set to 1 for all ports until we do the cutover for VLAN 10.<br><br>
  - ![Traffic Statistics](./screenshots/tp-link_traffic_stats.PNG)<br>
  With only 2 bad "RxBadPkt" and no "TxBadPkt" there is an acceptable margin of error.

---

## #2: Deploy and Baseline pfSense Routing, DNS, and Inter-VLAN Firewall Rules

- **Status:** In Progress
- **Scope:** Set gateways for VLANs 10–50, isolate WAN uplink, and create break-glass admin access.

### Overall Configuration & Proof
- **Configuration:** Configure [VLAN interfaces/gateways](../../configs/README.md#vlan-topology--subnet-schema), isolate WAN from internal lab traffic, set up [DNS resolution](../../configs/README.md#pfsense-dns-host-overrides-lablocal), and establish baseline [allow/block/logging rules](../../configs/README.md#baseline--management-lan---vlan-10-firewall-rules) between segments.
- **How to Prove Functionality:** Verify gateway reachability and ARP/neighbor resolution from each segment, confirm DNS resolution and firewall rule hits/blocks in logs, and test allowed vs. restricted inter-VLAN paths.
- **Evidence:**
  #### DNS
  ---
  - [pfSense unbound host_entries file](./artifacts/pfSense_host_entries_conf.txt)<br><br>
  - ![pfSense dns entries](./screenshots/dns_host_entries.PNG)<br>
  List of the host override entries on pfSense (A Records)<br><br>
  - ![fw resolution test](./screenshots/fw_dns_test.PNG)<br>
  Pinging "fw.lab.local" through pfSense "Diagnostics > Ping" tool<br><br>
  - ![pdm resolution test](./screenshots/pdm_dns_test.PNG)<br>
  Pinging "pdm.lab.local" through pfSense "Diagnostics > Ping" tool<br><br>
  - ![unraid resolution test](./screenshots/unraid_dns_test.PNG)<br>
  Pinging "unraid.lab.local" through pfSense "Diagnostics > Ping" tool

  #### Firewall Rules
  ---


---

## #3: Verify SecOps/pfSense Proxmox Host Networking and 1 TB NVMe Storage Layout

- **Status:** Planned
- **Scope:** Confirm dual-NIC separation and VLAN routing into the LAN interface.

### Overall Configuration & Proof
- **Configuration:** Separate management/WAN/LAN NIC paths as designed, enable VLAN-aware bridge/vNIC tag passthrough where required, and organize local storage pools across the 1 TB NVMe drive.
- **How to Prove Functionality:** Check Proxmox network bridge/vNIC settings and guest packet capture to confirm tags are not stripped or misrouted, and verify storage pool capacity, health, and mount/datastore availability.
- **Evidence:**
  - ![SecOps Proxmox Bridge & 1 TB NVMe Storage](./screenshots/secops-proxmox-network-storage.png)
  - [SecOps Proxmox Network & Storage Output](./artifacts/secops-proxmox-net-storage.txt)
