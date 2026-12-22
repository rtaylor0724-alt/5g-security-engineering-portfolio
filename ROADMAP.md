# Four-phase engineering roadmap

Updated December 2026. Status reflects recorded lab evidence, not production deployment.

| Phase | Demonstrated | Remaining or planned |
|---|---|---|
| 1 · Advanced networking | Segmentation, OSPF, eBGP failover, LDP adjacency | Full labeled forwarding acceptance; QoS verification |
| 2 · Network & 5G security | WireGuard, filtering, Suricata-to-Wazuh alert flow, Greenbone remediation, file integrity monitoring, synthetic incident triage | Above-limit HTTP testing; automatic alert forwarding after restart; deeper 5G-specific security validation |
| 3 · Cloud & telecom infrastructure | SD-WAN underlay/overlay resilience, 5G SA user-plane verification, Kubernetes edge service and manual UPF recovery | Automated UPF failback, repeatable outage metrics, LTE EPC integration |
| 4 · Automation & AI | Planned | Python/Ansible workflows, telemetry, NetDevOps, NOC/SOC use cases |

## Next milestone

Build a repeatable edge UPF availability test that distinguishes service restart, PFCP reassociation, UE session selection, user-plane restoration and application availability.

## Publication standard

Only publish sanitized, independently reproducible lab examples, reviewed diagrams and results. Keep private keys, subscriber authentication material, host identifiers, raw captures, personal commit metadata and any proprietary work information outside the public repository.
