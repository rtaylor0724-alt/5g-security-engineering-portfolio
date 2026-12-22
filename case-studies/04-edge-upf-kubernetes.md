# 04 · 5G edge UPF and Kubernetes resilience

**December 2026 | Open5GS · UERANSIM · K3s · NGINX**

## Challenge

Extend a 5G SA lab to a Kubernetes edge workload and recover subscriber application access when the preferred edge UPF is interrupted.

## Architecture and implementation

- Open5GS central AMF/SMF and central UPF retained.
- A second Open5GS UPF deployed on the edge host alongside K3s.
- NGINX workload with two ready replicas observed.
- SMF-to-UPF connectivity checked using PFCP; UE traffic verified through N3 GTP-U.
- Configured persistent Linux routes and policy rules, including the Kubernetes pod return path.

```mermaid
flowchart LR
    GNB["Simulated gNB"] -->|N3| UPF1["Central UPF"]
    GNB -->|N3| UPF2["Edge UPF"]
    SMF["SMF"] <-->|N4| UPF1
    SMF <-->|N4| UPF2
    UPF2 --> SERVICE["Kubernetes Service"]
    SERVICE --> N1["NGINX pod"]
    SERVICE --> N2["NGINX pod"]
```

## Troubleshooting

During earlier tests, a more-specific static route overrode the connected UE tunnel route. Policy-based return routing corrected the gateway and Kubernetes pod paths. A fresh UE session reached the native ClusterIP service after full lab shutdown and restart, returning HTTP 200 without manual temporary host routes.

On December 18, persistent return routing was restored and checked after reboot. Following an edge restart, the UE established a session but the edge HTTP request timed out. Packet and PFCP observations were consistent with the session using the central UPF while edge was unavailable. When PFCP reassociation was confirmed, restarting only the simulated UE restored the edge path without restarting the core or Kubernetes.

## Evidence summary

| Validation | Result |
|---|---|
| Central and edge route persistence | Pass |
| Open5GS / Kubernetes recovery | Pass |
| Fresh UE PDU session | Pass |
| Native Kubernetes Service after cold boot (earlier test) | HTTP 200 |
| Edge UPF HTTP after controlled UE recovery | HTTP 200 |
| Final UE gateway packet loss | 0% in the recorded probe |
| Final gateway average RTT | 4.053 ms in that run |
| Automated edge UPF failback | Not yet demonstrated |

Gateway RTT is not application latency. The December 18 original terminal photo showed the saved ten-packet capture listing; the binary capture was not uploaded. Recovery timing and UPF selection algorithm were not fully measured.

## Next

Instrument continuous application probes and test reproducible UPF failover/failback without manual UE intervention. Compare local breakout and central paths under equivalent workload and fault conditions.
