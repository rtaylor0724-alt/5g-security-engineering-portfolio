# 01 · 5G standalone control and user-plane validation

**December 13, 2026 | Open5GS · UERANSIM · FRRouting · Wireshark**

## Challenge

Restore a simulated gNB-to-core connection and prove subscriber application traffic traverses the 5G user plane rather than bypassing it on an ordinary host network.

## Method

1. Checked AMF readiness and gNB NGAP connectivity. Route checks and unanswered ARP requests revealed a missing RAN-side gateway; restoring it recovered reachability.
2. Verified SCTP association and NG Setup on N2.
3. Investigated an initial N3 failure. The gNB GTP-U bind address was incorrectly set to loopback. Corrected it to the lab transport interface and restarted the simulators.
4. Established a new PDU session and bound ICMP and HTTP probes to the UE tunnel.
5. Reviewed the transport capture for inner application traffic encapsulated in GTP-U.

```mermaid
flowchart LR
    UE["Simulated UE"] --> GNB["UERANSIM gNB"]
    GNB -->|N2 / SCTP| AMF["AMF"]
    GNB -->|N3 / GTP-U| UPF["Open5GS UPF"]
    UPF --> APP["HTTP test endpoint"]
```

## Evidence summary

| Check | Recorded result |
|---|---|
| gNB gateway and core reachability | 3/3 replies for each check |
| N2 | SCTP association and NG Setup succeeded |
| UE | Fresh PDU session established |
| UE tunnel ping | 3/3 replies |
| Interface-bound HTTP | HTTP 200 OK |
| Packet capture | TCP handshake, HTTP request and response observed within N3 GTP-U |

Representative diagnostic commands (replace placeholders with values in an isolated lab):

```bash
ip route
ss -lun
ping -I uesimtun0 -c 3 <lab-ue-gateway>
curl --interface uesimtun0 --max-time 10 -i http://<lab-test-endpoint>/
```

Wireshark display filter: `gtp && tcp`.

## Security and engineering takeaway

Control-plane registration alone does not establish user-plane availability. Validate the transport path, the encapsulation and the intended subscriber interface separately. This exercise demonstrates integration and troubleshooting, not encrypted N3 transport or a comprehensive RAN vulnerability assessment.

Raw capture and environment metadata omitted from this public version.
