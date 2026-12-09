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
  Figure 1.1 - VLAN table for the tp-link switch.<br><br>
  - ![802.1Q PVID Table](./screenshots/tp-link_switch_PVID_mapping.PNG)<br>
  Figure 1.2 - PVID table for the tp-link switch. For not PVID is set to 1 for all ports until we do the cutover for VLAN 10.<br><br>
  - ![Traffic Statistics](./screenshots/tp-link_traffic_stats.PNG)<br>
  Figure 1.3 - With only 2 bad "RxBadPkt" and no "TxBadPkt" there is an acceptable margin of error.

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
  Figure 2.1 - List of the host override entries on pfSense (A Records)<br><br>
  - ![fw resolution test](./screenshots/fw_dns_test.PNG)<br>
  Figure 2.2 - Pinging "fw.lab.local" through pfSense "Diagnostics > Ping" tool<br><br>
  - ![pdm resolution test](./screenshots/pdm_dns_test.PNG)<br>
  Figure 2.3 - Pinging "pdm.lab.local" through pfSense "Diagnostics > Ping" tool<br><br>
  - ![unraid resolution test](./screenshots/unraid_dns_test.PNG)<br>
  Figure 2.4 - Pinging "unraid.lab.local" through pfSense "Diagnostics > Ping" tool

  #### Firewall Rules
  ---
  - ![Management VLAN Rules](./screenshots/Management_VLAN1-10_Firewall_Rules.PNG)<br>
  Figure 2.5 - pfSense firewall rules for [Management VLAN](../../configs/README.md#1-baseline--management-interface-19216810x24-over-vlan-1-untagged)<br><br>
  - ![Storage VLAN Rules](./screenshots/Storage_VLAN20_Firewall_Rules.PNG)<br>
  Figure 2.6 - pfSense firewall rules for [Storage VLAN](../../configs/README.md#2-storage-interface-vlan-20--19216820x24)<br><br>
  - ![SecOps VLAN Rules](./screenshots/SecOps_VLAN30_Firewall_Rules.PNG)<br>
  Figure 2.7 - pfSense firewall rules for [SecOps VLAN](../../configs/README.md#3-secops-interface-vlan-30--19216830x24)<br><br>
  - ![Enterprise Sandbox VLAN Rules](./screenshots/Enterprise_Sandbox_VLAN40_Firewall_Rules.PNG)<br>
  Figure 2.8 - pfSense firewall rules for [Enterprise Sandbox](../../configs/README.md#4-enterprise-iam--sandbox-interface-vlan-40--19216840x24)<br><br>
  - ![AI VLAN Rules](./screenshots/AI_Workstation_VLAN50_Firewall_Rules.PNG)<br>
  Figure 2.9 - pfSense firewall rules for [AI Workstation](../../configs/README.md#5-ai-workstation-interface-vlan-50--19216850x24)<br><br>


---

## #3: Verify SecOps/pfSense Proxmox Host Networking and 1 TB NVMe Storage Layout

- **Status:** Planned
- **Scope:** Confirm dual-NIC separation and VLAN routing into the LAN interface.

### Overall Configuration & Proof
- **Configuration:** Separate management/WAN/LAN NIC paths as designed, enable VLAN-aware bridge/vNIC tag passthrough where required, and organize local storage pools across the 1 TB NVMe drive.
- **How to Prove Functionality:** Check Proxmox network bridge/vNIC settings and guest packet capture to confirm tags are not stripped or misrouted, and verify storage pool capacity, health, and mount/datastore availability.
- **Evidence:**
  - ![SecOps Proxmox node network config](./screenshots/SecOps_Proxmox_Hardware_Config.PNG)<br>
  Figure 3.1 - List of the configure network devices and linux bridges on the SecOps proxmox host. <br>
    -enp2s0: <br>
              &emsp;&emsp;&emsp;&emsp;-Physical NIC which is used by the linux bridge "vmbr1"<br>
      -vmbr1: <br>
              &emsp;&emsp;&emsp;&emsp;-VLAN aware<br>
              &emsp;&emsp;&emsp;&emsp;-Proxmox management interface<br>
              &emsp;&emsp;&emsp;&emsp;-used for Security Onion, Splunk, and Proxmox Datacenter Manager<br>
    -nic0: <br>
              &emsp;&emsp;&emsp;&emsp;-Physical NIC which is used by the linux bridge "vmbr0"<br>
              &emsp;&emsp;&emsp;&emsp;-Used as the WAN uplink for the pfSense firewall<br>
    -vmbr2: <br>
            &emsp;&emsp;&emsp;&emsp;-Virtual interface which acts as a port mirror of vmbr1, which is used by Security Onion to capture network traffic.
  - [SecOps Proxmox Network & Storage Output](./artifacts/secops-proxmox-net-storage.txt)
