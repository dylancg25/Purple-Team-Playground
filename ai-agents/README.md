# AI Agents

Local LLM agent prompts, tool definitions, and scoped security workflows executed from the VLAN 50 workstation.

## Scope & Cross-VLAN Boundaries

Agents run against downstream lab zones using least-privilege access enforced by pfSense:

* **VLAN 10 (Mgmt / IaC):** Drafts and reviews Terraform modules and Ansible playbooks.
* **VLAN 20 (Storage):** Parses log archives and shares on Unraid.
* **VLAN 30 (Enterprise IAM):** Audits identity configurations and access policies.
* **VLAN 40 (SecOps):** Assists with telemetry analysis and alert triage.

## Guidelines

* Keep prompts, tool schemas, and workflows modular and version-controlled.
* Never store live credentials, tokens, or sensitive host IPs in this directory.