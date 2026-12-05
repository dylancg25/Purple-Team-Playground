# 5. Local Agentic AI (VLAN 50)

- **Checklist Items:** #11, #12
- **Last Updated:** 2026-12-04
- **Asset Folder:** `./artifacts/` and `./screenshots/`

---

## #11: Provision Local LLM Runtime (Ollama / vLLM) on VLAN 50 Workstation

- **Status:** Planned
- **Scope:** Verify GPU acceleration on RTX 4090 with Ryzen 9 9950X3D and 128 GB DDR5.

### Overall Configuration & Proof
- **Configuration:** Install GPU drivers, container/runtime dependencies, and Ollama or vLLM on the VLAN 50 workstation with models configured for local inference workloads.
- **How to Prove Functionality:** Confirm GPU visibility and utilization (`nvidia-smi` / runtime logs) during model load and inference, and send test API/CLI prompts to verify response latency and stability.
<!--- **Evidence:**
  - ![GPU Inference Runtime & Benchmark](./screenshots/rtx4090-inference-benchmark.png)
  - [AI Workstation GPU & Runtime Output](./artifacts/ai-workstation-gpu-runtime.txt)
-->
---

## #12: Connect Read-Only and Scoped Security Agents to VLANs 10, 20, 30, and 40

- **Status:** Planned
- **Scope:** Enforce least-privilege pfSense rules for SIEM triage, log share parsing, and IaC/policy drafting.

### Overall Configuration & Proof
- **Configuration:** Restrict agent traffic via pfSense firewall rules and service tokens/accounts to specific target ports, read-only SIEM queries, log archive shares, or draft workflows across VLANs 10–40.
- **How to Prove Functionality:** Verify allowed read-only/scoped calls succeed with least-privilege credentials, confirm out-of-scope or write/admin attempts are blocked by firewall/RBAC rules, and review audit logs.
<!--- **Evidence:**
  - [pfSense Agent ACL & Scoped Access Proof](./artifacts/pfsense-agent-acl-rules.txt)
  -->