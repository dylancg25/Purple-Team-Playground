# Infrastructure as Code (IaC) Control Plane

This page documents how I use Infrastructure as Code in my home lab and highlights key reference files in this repository. Rather than hosting every live, day-to-day lab repository or raw working tree here, I use this public GitHub space to document my design choices, workflow, and selected reference artifacts while keeping active tinkering inside an internal Git repository.

I took a phased approach to automation: I manually stood up and validated my core network fabric, hypervisors, and storage baseline first. Now, I focus IaC primarily on my **Enterprise Sandbox**—provisioning target guests, wiring telemetry into SecOps on **VLAN 30**, and running local AI agents from **VLAN 50** across red team and blue team workflows—before expanding automation across the rest of the lab.

---

## Tooling & How I Split Provisioning vs. Configuration

* **Terraform (Sandbox Target Provisioning):** Used in my lab to define and provision virtual machines, cloud-init templates, and network attachments in the Enterprise Sandbox so I can spin up or tear down target environments cleanly.
* **Ansible (Host Configuration & SecOps Forwarding):** Used over SSH to apply OS baselines, hardening rules, and telemetry forwarders (such as Splunk Universal Forwarders and Security Onion agents) that send data to SecOps on **VLAN 30** and support AI agent analysis on **VLAN 50**.

---

## Phased Approach in the Lab

1. **Core Hypervisor & Edge Baseline (Manual):** Built pfSense routing, Proxmox nodes, and Unraid NAS shares manually first so the foundation was solid and easy to troubleshoot.
2. **Enterprise Sandbox & SecOps Integration (Current Focus):** Using Terraform and Ansible in the lab to build, modify, and tear down enterprise sandbox targets connected to SecOps on **VLAN 30** and local AI workflows on **VLAN 50**.
3. **Broader Lab Automation (Future):** Once my patterns, modules, and playbooks are proven in the sandbox, I plan to gradually bring more core lab infrastructure under IaC.

---

## Local AI Agent Workflows & Lab Scope

I run local AI agents from my **VLAN 50** workstation across offensive and defensive sectors, breaking each sector down into distinct roles with clear boundaries:

### Red Team

* **Pentester / Offensive Operator:** Generates target-specific enumeration checklists, service probing ideas, and attack-path hypotheses for authorized Enterprise Sandbox guests.
* **Adversary Simulation & Validation:** Helps translate test scenarios into repeatable simulation steps or validation routines so I can observe how **VLAN 30** monitoring (Splunk and Security Onion) detects lateral movement, privilege escalation, or suspicious authentication activity.

### Blue Team

* **Security Analyst:** Runs read-only queries or parses exported/shared logs from **VLAN 30** (and log archives where permitted) to correlate alerts, timelines, and host/network events, assisting with alert triage, MITRE ATT&CK mapping, incident notes, and candidate detection queries.
* **Security Administrator:** Drafts OS hardening adjustments, firewall/segmentation rule proposals, service configuration fixes, and Ansible remediation tasks based on findings or baseline gaps, staging proposals for dry-run validation (`ansible-playbook --check`, `terraform plan`) and human approval before live application.

---

## Public Repo vs. Internal Lab Git Workflow

* **Public GitHub (Documentation & Selected Files):** Holds readable documentation, architecture context, and curated/sanitized reference files so anyone viewing the project can see how the pieces fit together without exposing raw lab state or unvetted experiments.
* **Internal Git (Active Tinkering & Iteration):** Where I actually write, branch, and test live Terraform and Ansible code day to day—using branches (`main`, `feat/*`, `fix/*`) and scoped commit messages (like `feat(terraform): ...` or `fix(ansible): ...`) to iterate safely.

---

## Guardrails I Follow

* **Keep secrets and state out of version control:** API tokens, private keys, vault secrets, and `.tfstate` files stay out of Git via `.gitignore` and local environment/secret handling.
* **Scope agent access and require human approval:** Separate credentials and network permissions by role, keep offensive testing inside the Enterprise Sandbox, and review/approve any state-changing actions or policy updates.
* **Aim for idempotency and dry-run checks:** I write playbooks to be safe to re-run and check changes (`terraform plan`, `ansible-playbook --check`) before applying them to live hosts.
* **Sanitize before publishing:** Any snippets or reference files shared publicly are scrubbed of internal secrets, sensitive details, and accidental noise.