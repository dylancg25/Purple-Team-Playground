# 4. Enterprise IAM & SecOps (VLANs 30 & 40)

- **Checklist Items:** #9, #10
- **Last Updated:** 2026-12-04
- **Asset Folder:** `./artifacts/` and `./screenshots/`

---

## #9: Deploy Enterprise IAM Lab (FreeIPA / Active Directory) on VLAN 30

- **Status:** Planned
- **Scope:** Validate LDAP/Kerberos authentication, DNS integration, and domain test clients.

### Overall Configuration & Proof
- **Configuration:** Deploy directory/identity services on VLAN 40 with integrated DNS, authentication policies/groups, and join test client hosts to the domain.
- **How to Prove Functionality:** Query LDAP/Kerberos and directory DNS records from a test client, verify user/group authentication and group policy/RBAC enforcement, and check service health status.
<!--- **Evidence:**
  - ![IAM Domain & Joined Clients](./screenshots/iam-domain-clients.png)
  - [IAM Authentication & DNS Checks](./artifacts/iam-vlan30-auth-dns.txt)
-->
---

## #10: Deploy Security Onion and Splunk on VLAN 40 and Verify Telemetry Ingestion

- **Status:** Planned
- **Scope:** Confirm IDS/PCAP capture, forwarder log shipping, and baseline dashboards.

### Overall Configuration & Proof
- **Configuration:** Deploy Security Onion and Splunk on VLAN 30, configure log forwarders and packet/sensor capture on lab hosts/interfaces, and set up baseline indexes and dashboards.
- **How to Prove Functionality:** Generate test events/traffic from lab hosts, confirm events arrive in Splunk indexes and Security Onion alerts/captures populate, and verify baseline dashboards return expected results.
<!--- **Evidence:**
  - ![Splunk & Security Onion Dashboards](./screenshots/splunk-seconion-dashboards.png)
  - [Telemetry Ingestion Verification](./artifacts/seconion-splunk-vlan40-ingest.txt)
-->