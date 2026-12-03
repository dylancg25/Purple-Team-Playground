# ADR-002: Implementation of Privacy-Preserving Local LLMs and Restricted Security Agents

* **Status:** Accepted
* **Date:** 2026-11-25
* **Author:** Lead System Administrator & SecOps Engineer
* **Tags:** Architecture, AI, SecOps, Privacy, Automation, Hardware

---

## 1. Context and Problem Statement

Integrating Artificial Intelligence (AI) and Large Language Models (LLMs) into security operations (SecOps) and system administration can dramatically accelerate log analysis, threat hunting, alert enrichment, and operational runbook generation. However, using commercial cloud-hosted AI APIs (e.g., OpenAI, Anthropic) introduces significant security risks:
1. **Data Exfiltration & Privacy Violations:** Sending internal system logs, network topologies, active directory structures, firewall configurations, and incident telemetry to third-party APIs exposes sensitive lab infrastructure parameters.
2. **Autonomous Execution Risks:** Unrestricted AI agents with write capabilities could execute unintended or destructive infrastructure changes (e.g., altering pfSense firewall rules, deleting VM state, or misconfiguring active directory nodes).

The lab requires an AI execution model that enables agentic triage and automated reasoning while enforcing absolute telemetry privacy and strict execution safety boundaries. (Obviously we're roleplaying here. But assuming we're doing some serious work this is the stance I would take 9 times out of 10)

---

## 2. Decision Drivers

* **Zero-Trust Telemetry Privacy:** Internal IP addresses, architecture documentation, configuration files, and Splunk/Security Onion logs must never leave the local network boundary.
* **High-Throughput Local Inference:** Local hardware must comfortably handle quantized open-weight models (7B to 32B parameters) with low latencies for real-time log ingestion and interactive triage.
* **Human-in-the-Loop (HITL) Guardrails:** AI agents must be strictly constrained from executing state-changing infrastructure commands without explicit administrator approval.
* **Network Isolation:** The inference engine and AI workspace must be segmented onto a dedicated VLAN with restricted access rules.

---

## 3. Considered Options

* **Option A:** Use cloud-hosted LLM APIs via sanitized log-redaction proxy scripts.
* **Option B (Decided):** Deploy a dedicated, high-performance local AI workstation running open-weight models (via Ollama / vLLM) on an AMD Ryzen 9 9950X3D CPU, NVIDIA RTX 4090 GPU, and 128 GB DDR5 RAM, bound by read-only API scopes and network isolation.

---

## 4. Decision Outcome

**Chosen Option:** **Option B** — Local LLM inference on high-spec workstation hardware with read-only security agent scopes.

By utilizing the 24 GB VRAM of the RTX 4090 alongside the multi-core performance and cache bandwidth of the Ryzen 9 9950X3D and 128 GB DDR5 RAM, open-weight models (e.g., Llama 3, Qwen, Mistral) are hosted entirely on-premises. Agents are restricted to read-only REST API tokens for querying Splunk and Security Onion.

---

## 5. Architectural Implementation & Safety Boundaries

```text
  [ Splunk SIEM / SecOps Host (VLAN 40) ]
                     │  (Read-Only REST API)
                     ▼
  [ Local AI Agents (VLAN 50) ] ──▶ [ Ollama / vLLM Engine ]
                     │                (RTX 4090 + 9950X3D)
                     ▼
  [ Human Administrator Approval ] ──▶ [ Ansible / Terraform Execution ]