# 05 · Dual-UPF resilience and service recovery

**December 23, 2026 | Open5GS · UERANSIM · GNS3 · Linux · PFCP · GTP-U**

## Objective

Demonstrate how a private 5G standalone network can recover user-plane service when an edge User Plane Function (UPF) becomes unavailable, then evaluate session behavior when the preferred edge UPF is restored.

## Implementation

- Validated routed transport, AMF/SMF availability, and gNB registration on N2.
- Confirmed two UPFs configured in the SMF, with a DNN-specific edge selection rule.
- Verified N4 PFCP associations and bidirectional N3 GTP-U traffic.
- Established a baseline PDU session and generated interface-bound UE ICMP traffic.
- Injected a controlled service failure by stopping only the edge UPF.
- Correlated SMF session and PFCP logs with packet-level observations to verify recovery.

```mermaid
flowchart TD
    UE["Simulated UE"] --> GNB["UERANSIM gNB"]
    SMF["Open5GS SMF"] <-->|N4 / PFCP| CORE["Central UPF"]
    SMF <-->|N4 / PFCP| EDGE["Edge UPF"]
    GNB <-->|N3 / GTP-U · fallback| CORE
    GNB <-->|N3 / GTP-U · edge path| EDGE
```

## Observed lifecycle

| Stage | Observed outcome |
|---|---|
| Normal operation | UE traffic served by edge UPF |
| Edge UPF failure | Packet delivery interrupted; SMF detected PFCP communication failure |
| Automatic session recovery | New PDU session established with a different UE IP; central UPF carried traffic without a manual UE or SMF restart |
| Edge UPF restored | PFCP association re-established; existing recovered session remained anchored to central UPF |
| New PDU session | Restarting only the simulated UE resulted in edge UPF reselection |

Bidirectional GTP-U packet observations confirmed the serving UPF before failure, after recovery, after restoration, and after new-session reselection.

## Measured results

| Test stage | Mean UE gateway RTT | ICMP replies |
|---|---:|---:|
| Edge baseline | 4.694 ms | 10/10 |
| Central UPF after recovery | 17.326 ms | 10/10 |
| Central UPF after edge restoration | 18.857 ms | 10/10 |
| Edge UPF after reselection | 4.597 ms | 10/10 |

The final edge sample had **73.5% lower average gateway RTT** than the central recovery sample. The comparison is based on short ICMP samples from the isolated lab, not application response times or production performance benchmarks.

## Engineering significance

This exercise demonstrates fault isolation across the transport, signaling and user planes; controlled failure injection; PFCP-based failure diagnosis; and verified 5G service recovery. It also demonstrates why UPF service availability does not imply seamless session continuity or automatic failback: the recovered UE address changed, existing traffic was interrupted, and the restored edge was selected only after a new session.

## Limitations and next work

- Recovery was not zero-downtime, and its exact duration was not measured.
- Automatic migration of the existing PDU session back to edge was not observed.
- Repeated trials and application-level continuity remain to be validated.
- The evidence consists of sanitized summaries of observed console and packet-capture output; no raw capture, terminal screenshots, subscriber credentials or host identifiers are published.

This guided, independent lab exercise was conducted in an isolated simulated environment. It is not a production availability guarantee or a formal assessment.

**Related:** [5G edge UPF and Kubernetes resilience](04-edge-upf-kubernetes.md) · [Transport resilience](03-transport-resilience.md)
