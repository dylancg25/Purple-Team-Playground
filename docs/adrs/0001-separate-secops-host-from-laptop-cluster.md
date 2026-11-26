# ADR-001: Separation of Perimeter & SecOps Services from the 3-Node Laptop Compute Cluster

* **Status:** Accepted
* **Date:** 2026-11-25
* **Author:** Lead System Administrator & SecOps Engineer
* **Tags:** Architecture, Proxmox, Security, High Availability, Fault Isolation

---

## 1. Context and Problem Statement

The home lab environment requires two distinct operational paradigms:
1. **Perimeter Routing & Security Observability:** Continuous availability for firewall operations (pfSense), internal DNS (Unbound), SIEM log ingestion (Splunk), network intrusion detection (Security Onion), and fleet visibility (Proxmox Datacenter Manager).
2. **Ephemeral Compute & Lab Testing:** A 3-node laptop Proxmox VE cluster designed for active experimentation, testing automation playbooks (Ansible/Terraform), and running directory services (Active Directory / FreeIPA).

Because laptop nodes are subject to physical maintenance, power toggles, cluster re-configurations, and Corosync quorum re-elections, running perimeter routing and SIEM logging on the laptop cluster creates severe cyclic dependencies and lockout risks. If the laptop cluster goes offline or breaks during a test, access to network routing, local DNS, and security logging is severed, crippling the ability to troubleshoot.

---

## 2. Decision Drivers

* **Fault Isolation:** Core network routing (pfSense) and monitoring (Splunk/Security Onion) must remain operational even if all three laptop nodes are powered off or corrupted.
* **Elimination of Cyclic Dependencies:** Infrastructure services necessary for node boot and management (such as DNS, default gateway routing, and log reception) must not rely on the virtual machines running inside the compute cluster.
* **Troubleshooting Availability:** Security telemetry and log collection must continue uninterrupted during lab maintenance windows and cluster reboots.
* **Multi-Cluster Oversight:** Proxmox Datacenter Manager (PDM) requires an out-of-band host to monitor both the compute cluster and perimeter hypervisors independently.

---

## 3. Considered Options

* **Option A:** Host all workloads (pfSense, Splunk, Security Onion, and lab VMs) inside a single unified 3-node laptop Proxmox cluster using HA storage and VM auto-failover.
* **Option B (Decided):** Decouple the architecture into two distinct hypervisor roles:
  * **Dedicated Edge/SecOps Host:** Standalone Proxmox VE node hosting pfSense, Unbound DNS, Security Onion, Splunk, and Proxmox Datacenter Manager.
  * **3-Node Laptop Compute Cluster:** Dedicated Proxmox VE cluster (with Corosync quorum and UnRAID NFS datastores) for lab VMs, directory services, and automation tests.

---

## 4. Decision Outcome

**Chosen Option:** **Option B** — Separate the SecOps host from the 3-node laptop compute cluster.

By hosting pfSense, Unbound DNS, Splunk, Security Onion, and PDM on a dedicated standalone Proxmox node, the core edge network and monitoring pipeline remain online regardless of the state of the 3-node laptop cluster.

---

## 5. Consequences & Trade-Offs

### Positive Consequences (Pros)
* **High Operational Resiliency:** The 3-laptop cluster can be wiped, rebuilt, or powered down without disrupting home/lab internet connectivity or baseline network routing.
* **Zero Dependency Lockout:** Access to pfSense routing, DNS resolution, and Splunk log searches remains fully accessible during compute cluster failure.
* **Uninterrupted Telemetry:** Network traffic mirrored to Security Onion and syslogs forwarded to Splunk continue to capture events during compute node reboots or cluster quorum splits.
* **Out-of-Band Management:** PDM running on the SecOps host provides a single pane of glass to monitor and manage the laptop cluster externally.

### Negative Consequences (Cons / Accepted Risks)
* **Single Point of Failure (SPOF) on SecOps Host:** If the standalone SecOps hardware fails, perimeter routing and SIEM logging pause until the node recovers. *(Mitigation: Maintain local pfSense XML configuration backups and cold-standby recovery images on UnRAID).*
* **Increased Hardware Overhead:** Requires dedicated hardware resources (RAM, CPU, storage) specifically reserved for the SecOps hypervisor rather than pooling all compute together.

---

## 6. Verification & Validation

1. **Cluster Power-Down Test:** Power off all three nodes in the laptop cluster simultaneously. 
   * *Expected Result:* pfSense firewall routing, Unbound DNS resolution, and the Splunk Web UI on the SecOps host remain 100% accessible.
2. **Out-of-Band Log Ingestion Test:** Reboot a laptop node while tailing logs in Splunk.
   * *Expected Result:* The SecOps host captures Corosync cluster state changes and node disconnect events in real time without dropping log data.# ADR-001: Separation of Perimeter & SecOps Services from the 3-Node Laptop Compute Cluster

* **Status:** Accepted
* **Date:** 2026-11-25
* **Author:** Lead System Administrator & SecOps Engineer
* **Tags:** Architecture, Proxmox, Security, High Availability, Fault Isolation

---

## 1. Context and Problem Statement

The home lab environment requires two distinct operational paradigms:
1. **Perimeter Routing & Security Observability:** Continuous availability for firewall operations (pfSense), internal DNS (Unbound), SIEM log ingestion (Splunk), network intrusion detection (Security Onion), and fleet visibility (Proxmox Datacenter Manager).
2. **Ephemeral Compute & Lab Testing:** A 3-node laptop Proxmox VE cluster designed for active experimentation, testing automation playbooks (Ansible/Terraform), and running directory services (Active Directory / FreeIPA).

Because laptop nodes are subject to physical maintenance, power toggles, cluster re-configurations, and Corosync quorum re-elections, running perimeter routing and SIEM logging on the laptop cluster creates severe cyclic dependencies and lockout risks. If the laptop cluster goes offline or breaks during a test, access to network routing, local DNS, and security logging is severed, crippling the ability to troubleshoot.

---

## 2. Decision Drivers

* **Fault Isolation:** Core network routing (pfSense) and monitoring (Splunk/Security Onion) must remain operational even if all three laptop nodes are powered off or corrupted.
* **Elimination of Cyclic Dependencies:** Infrastructure services necessary for node boot and management (such as DNS, default gateway routing, and log reception) must not rely on the virtual machines running inside the compute cluster.
* **Troubleshooting Availability:** Security telemetry and log collection must continue uninterrupted during lab maintenance windows and cluster reboots.
* **Multi-Cluster Oversight:** Proxmox Datacenter Manager (PDM) requires an out-of-band host to monitor both the compute cluster and perimeter hypervisors independently.

---

## 3. Considered Options

* **Option A:** Host all workloads (pfSense, Splunk, Security Onion, and lab VMs) inside a single unified 3-node laptop Proxmox cluster using HA storage and VM auto-failover.
* **Option B (Decided):** Decouple the architecture into two distinct hypervisor roles:
  * **Dedicated Edge/SecOps Host:** Standalone Proxmox VE node hosting pfSense, Unbound DNS, Security Onion, Splunk, and Proxmox Datacenter Manager.
  * **3-Node Laptop Compute Cluster:** Dedicated Proxmox VE cluster (with Corosync quorum and UnRAID NFS datastores) for lab VMs, directory services, and automation tests.

---

## 4. Decision Outcome

**Chosen Option:** **Option B** — Separate the SecOps host from the 3-node laptop compute cluster.

By hosting pfSense, Unbound DNS, Splunk, Security Onion, and PDM on a dedicated standalone Proxmox node, the core edge network and monitoring pipeline remain online regardless of the state of the 3-node laptop cluster.

---

## 5. Consequences & Trade-Offs

### Positive Consequences (Pros)
* **High Operational Resiliency:** The 3-laptop cluster can be wiped, rebuilt, or powered down without disrupting home/lab internet connectivity or baseline network routing.
* **Zero Dependency Lockout:** Access to pfSense routing, DNS resolution, and Splunk log searches remains fully accessible during compute cluster failure.
* **Uninterrupted Telemetry:** Network traffic mirrored to Security Onion and syslogs forwarded to Splunk continue to capture events during compute node reboots or cluster quorum splits.
* **Out-of-Band Management:** PDM running on the SecOps host provides a single pane of glass to monitor and manage the laptop cluster externally.

### Negative Consequences (Cons / Accepted Risks)
* **Single Point of Failure (SPOF) on SecOps Host:** If the standalone SecOps hardware fails, perimeter routing and SIEM logging pause until the node recovers. *(Mitigation: Maintain local pfSense XML configuration backups and cold-standby recovery images on UnRAID).*
* **Increased Hardware Overhead:** Requires dedicated hardware resources (RAM, CPU, storage) specifically reserved for the SecOps hypervisor rather than pooling all compute together.

---

## 6. Verification & Validation

1. **Cluster Power-Down Test:** Power off all three nodes in the laptop cluster simultaneously. 
   * *Expected Result:* pfSense firewall routing, Unbound DNS resolution, and the Splunk Web UI on the SecOps host remain 100% accessible.
2. **Out-of-Band Log Ingestion Test:** Reboot a laptop node while tailing logs in Splunk.
   * *Expected Result:* The SecOps host captures Corosync cluster state changes and node disconnect events in real time without dropping log data.