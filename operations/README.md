# Operations

## Overview

The `operations/` directory serves as a living execution record for active lab operations, enterprise sandbox builds, red-team exercises, and blue-team security analytics. It captures real-time outputs, execution notes, tool runs, and exercise artifacts generated during live lab sessions. While `iac/` stores declarative automation code and `docs/runbooks/` provides step-by-step procedures, this directory records the practical application, active security testing, and telemetry produced across the infrastructure.

---

## Directory Structure

```text
operations/
├── enterprise-sandbox/  # IaC guest provisioning, IAM builds & sandbox baselines
├── red-team/            # Offensive tests, adversary emulation & attack paths
└── blue-team/           # SIEM queries, PCAP/log analysis & detection rules