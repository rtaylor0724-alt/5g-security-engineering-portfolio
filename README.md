# 5G Network & Cybersecurity Engineering Portfolio

**Richard Taylor · CompTIA Security+ · U.S. Navy veteran**

Telecommunications engineering team lead with 10+ years of wireless network experience. This independent, isolated lab demonstrates my transition toward RAN security, private 5G security, secure network integration and infrastructure resilience.

## Highlights

| Engineering area | Verified lab outcome | Case study |
|---|---|---|
| 5G standalone | Simulated UE registration, PDU session and HTTP 200 over N3 GTP-U | [5G SA user plane](case-studies/01-5g-standalone.md) |
| Network defense | RAN/core filtering, Suricata-to-Wazuh alerts, file integrity monitoring and vulnerability remediation | [Security operations](case-studies/02-security-operations.md) |
| Resilient transport | OSPF/eBGP failover, latency-aware route steering, automatic WireGuard tunnel failover/failback | [Transport resilience](case-studies/03-transport-resilience.md) |
| Edge infrastructure | Subscriber access to an NGINX Kubernetes service, persistent return routing and manual UPF recovery | [5G edge & Kubernetes](case-studies/04-edge-upf-kubernetes.md) |
| 5G service resilience | Automatic PDU session recovery on central UPF, PFCP restoration, stable session anchoring and edge reselection | [Dual-UPF resilience](case-studies/05-dual-upf-resilience.md) |

## Architecture

The diagram is a logical overview of the lab's verified workstreams, not a physical cabling diagram. The central and edge user-plane paths were tested in multiple configurations, including a controlled dual-UPF service outage and recovery.

```mermaid
flowchart LR
    UE["Simulated UE"] --> GNB["Simulated gNB<br/>UERANSIM"]
    GNB -->|N2 / NGAP| AMF["Open5GS AMF"]
    AMF --> SMF["Open5GS SMF"]
    GNB -->|N3 / GTP-U| CORE["Central UPF"]
    GNB -->|N3 / GTP-U| EDGE["Edge UPF"]
    SMF <-->|N4 / PFCP| CORE
    SMF <-->|N4 / PFCP| EDGE
    CORE -->|N6| DATA["Test data network"]
    EDGE -->|N6 / local breakout| APP["K3s / NGINX workload"]
    subgraph NET["Transport and defensive controls"]
      FRR["GNS3 / FRRouting<br/>OSPF · eBGP · MPLS"]
      WG["WireGuard tunnels"]
      IDS["Suricata IDS"] --> SIEM["Wazuh SIEM"]
      FW["nftables"]
    end
    GNB -. "routed lab underlay" .-> FRR
    FRR -. "separate resilience exercises" .-> WG
    FRR -. "security test segment" .-> IDS
    FRR -. "filtering exercises" .-> FW
```

## Technology stack

- **Mobile:** Open5GS, UERANSIM, simulated gNB and UE, AMF/SMF/UPF, NGAP, PFCP, GTP-U.
- **Security:** Suricata, Wazuh, Greenbone, nftables, WireGuard, Nmap.
- **Infrastructure:** GNS3, VirtualBox, Linux, FRRouting, K3s/Kubernetes, NGINX.
- **Verification:** Wireshark, tcpdump, routing and service checks, interface-bound ICMP/HTTP probes.

## Project status

See the [four-phase roadmap](ROADMAP.md) for completed validations, limitations and next milestones. Phase 4 is planned; not all Phase 1–3 objectives have been completed.

## Scope and evidence

This is a personal learning project built in an isolated, simulated environment, not a production 5G deployment or formal security assessment. Results reflect documented lab exercises, including guided learning, and are not vendor benchmarks. Synthetic incident exercises are distinguished from live tests. Sensitive configurations, credentials, raw captures, personal identifiers and original terminal photographs have been excluded. The original working repository is kept private.
