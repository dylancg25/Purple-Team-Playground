# 3. IaC & Git Control Plane (VLAN 10)

> **Note:** VLAN 10 is **not configured yet**. `192.168.10.x/24` is currently running over **VLAN 1 (untagged)** until VLAN 10 is cut over cleanly. Git in this section is used internally for developing IaC rather than serving as the documentation publishing pipeline for GitHub.

- **Checklist Items:** #6, #7, #8
- **Last Updated:** 2026-12-04
- **Asset Folder:** `./artifacts/` and `./screenshots/`

---

## #6: Initialize Internal Git Repository Structure for IaC Development

- **Status:** Planned
- **Scope:** Track internal Terraform/Ansible code changes, version modules, and isolate IaC state/secrets safely.

### Overall Configuration & Proof
- **Configuration:** Set up the internal Git repository for IaC code development (Terraform modules, Ansible inventories/playbooks, and internal testing notes), keeping documentation workflows for GitHub separate and enforcing `.gitignore` rules so secrets, credentials, and environment state stay out of commits.
- **How to Prove Functionality:** Verify the internal Git repository structure, branches, and `.gitignore` rules, commit a sample IaC change, and check `git status` and `git log` to confirm clean tracking without ignored/sensitive files.
<!--- **Evidence:**
  - ![Internal IaC Git Repository Structure](./screenshots/git-repo-structure.png)
  - [Internal IaC Git & Ignore Verification](./artifacts/repo-tree-and-adrs.txt)
-->
---

## #7: Configure Terraform Providers and Base VM/Template Modules on VLAN 10

- **Status:** Planned
- **Scope:** Test repeatable provisioning and teardown of lab guests.

### Overall Configuration & Proof
- **Configuration:** Define provider configuration, variables, and reusable VM/template modules targeting the hypervisor and lab network segment inside the internal Git workflow.
- **How to Prove Functionality:** Run `terraform validate`, `terraform plan`, and a controlled `terraform apply` + `terraform destroy` cycle on a test guest to confirm repeatable creation, networking, and clean teardown.
<!--- **Evidence:**
  - [Terraform Plan & Apply Output](./artifacts/terraform-plan-apply.txt)
-->
---

## #8: Build Ansible Inventories and Baseline Hardening/Service Playbooks on VLAN 10

- **Status:** Planned
- **Scope:** Automate OS bootstrapping, SSH/auth baselines, and log forwarder setup.

### Overall Configuration & Proof
- **Configuration:** Maintain Ansible inventories grouped by role/VLAN alongside idempotent playbooks for OS updates, SSH/auth hardening, users, and telemetry forwarders in internal Git.
- **How to Prove Functionality:** Run `ansible-inventory --list` (or graph) and execute playbooks with `--check` and full runs against target hosts, confirming zero unintended drift on repeat runs.
<!--- **Evidence:**
  - [Ansible Playbook Execution Log](./artifacts/ansible-playbook-run.txt)
-->