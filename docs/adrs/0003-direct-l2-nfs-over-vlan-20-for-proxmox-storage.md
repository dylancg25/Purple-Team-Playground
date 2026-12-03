# ADR-003: Direct Layer 2 NFS Mounting Over VLAN 20 for Proxmox Storage Instead of Routing Through pfSense

* **Status:** Accepted
* **Date:** 2026-12-03
* **Context:** Home Lab 802.1Q VLAN Architecture (VLANs 10–50), Proxmox VE Hosts, and Unraid NAS on VLAN 20

## Context and Problem Statement

Virtual machines running on the Proxmox nodes need access to shared storage (such as VM disks, backups, or datasets) hosted on the Unraid NAS on **VLAN 20** (`192.168.20.0/24`). Because inter-VLAN traffic between subnets is handled by the virtualized **pfSense** firewall, storage traffic could either be routed at Layer 3 through pfSense or mounted directly at Layer 2 over **VLAN 20** on the Proxmox hosts.

Routing bulk NFS storage traffic through pfSense introduces additional virtual NIC/routing/firewall processing overhead on the firewall VM, lowers effective storage throughput, and ties storage availability to pfSense uptime and rule state.

## Decision

Mount NFS shares from the Unraid NAS on **VLAN 20** directly onto Proxmox hosts over Layer 2 using VLAN-aware bridges (`vmbr0`) and dedicated VLAN 20 host sub-interfaces (`vmbr0.20` with a static IP in `192.168.20.0/24` and no default gateway), while tagging **VLAN 20** on the switch ports for Unraid and the Proxmox nodes that mount the share directly.

Inter-VLAN routing through pfSense remains available for routed guest-to-NAS access where Layer 3 policy enforcement is desired, rather than carrying bulk host NFS storage traffic.

## Consequences

### Positive

* **Higher throughput and lower latency:** Storage I/O travels directly across the switch at Layer 2 without traversing pfSense routing or stateful firewall inspection.
* **Reduced pfSense CPU and state load:** Heavy NFS reads/writes and backup transfers will not contend with pfSense routing, DNS, or security telemetry/control traffic.
* **Improved storage resilience:** Direct Layer 2 NFS mounts remain reachable across pfSense reboots or firewall rule changes as long as the switch and Unraid NAS are online.

### Negative / Trade-Offs

* **No Layer 3 firewall inspection on direct NFS traffic:** Traffic between a Proxmox node's `vmbr0.20` interface and Unraid stays within VLAN 20 and is not filtered or logged by pfSense; access control relies on VLAN segmentation, Unraid NFS export rules, and host permissions.
* **Additional host network configuration:** Each Proxmox node mounting VLAN 20 NFS directly must enable VLAN awareness on its bridge, configure a `vmbr0.20` address without a duplicate default gateway, and have VLAN 20 tagged on its switch port.