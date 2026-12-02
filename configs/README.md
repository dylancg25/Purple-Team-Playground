# Configurations

Sanitized configuration templates, switch port mappings, and baseline service settings for the home lab.

## Contents

* **Switch & VLAN Mappings:** 802.1Q VLAN (`10`, `20`, `30`, `40`, `50`) and PVID assignments for the TP-Link TL-SG108E smart switch.
* **Service & Firewall Baselines:** Reference settings for pfSense routing/firewall rules, DNS, storage exports, and monitoring components.

## Guidelines

* Sanitize all secrets, keys, and environment-specific values before committing.
* Pair non-trivial configuration changes with an ADR in `docs/adrs/` or a procedure in `docs/runbooks/`.