# Four-phase engineering roadmap

Updated December 2026. Status reflects recorded lab evidence, not production deployment.

| Phase | Demonstrated | Remaining or planned |
|---|---|---|
| 1 · Advanced networking | Segmentation, OSPF, eBGP failover, LDP adjacency | Full labeled forwarding acceptance; QoS verification |
| 2 · Network & 5G security | WireGuard, filtering, Suricata-to-Wazuh alert flow, Greenbone remediation, file integrity monitoring, synthetic incident triage | Above-limit HTTP testing; automatic alert forwarding after restart; deeper 5G-specific security validation |
| 3 · Cloud & telecom infrastructure | SD-WAN underlay/overlay resilience, 5G SA user-plane verification, Kubernetes edge service, automatic PDU session recovery on central UPF, PFCP restoration and new-session edge reselection | Repeatable outage metrics, application continuity, automatic existing-session failback (not observed), LTE EPC integration |
| 4 · Automation & AI | Planned | Python/Ansible workflows, telemetry, NetDevOps, NOC/SOC use cases |

## Next milestone

Extend the [dual-UPF resilience test](case-studies/05-dual-upf-resilience.md) with repeatable session-aware outage timing and application continuity checks; proceed with LTE EPC integration.

## Publication standard

Only publish sanitized, independently reproducible lab examples, reviewed diagrams and results. Keep private keys, subscriber authentication material, host identifiers, raw captures, personal commit metadata and any proprietary work information outside the public repository.
