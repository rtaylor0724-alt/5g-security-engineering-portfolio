# 03 · Secure transport and resilience

**November–December 2026 | FRRouting · OSPF · eBGP · WireGuard · Linux**

## Objective

Maintain lab application connectivity through underlay faults, degraded paths and encrypted overlay failures while preserving return-path symmetry.

## Routing foundation

Validated segmentation, OSPF adjacency and learned routes, and eBGP path change during failover in a three-router GNS3 network. MPLS/LDP neighbors and forwarding entries were restored during later troubleshooting; complete end-to-end labeled forwarding and QoS acceptance remain open.

## Latency-aware steering

Injected a controlled 150 ms outbound delay on the primary link, then removed it. A median-of-five-probes policy used a 100 ms laboratory threshold, coordinating forward and return OSPF costs.

| Condition | Median primary-link RTT | Observed selected path |
|---|---:|---|
| Healthy | 5.059 ms | Primary |
| Brownout | 158.173 ms | Backup |
| Recovered | 5.824 ms | Primary |

Each automatic switch was followed by a 5/5 successful reachability check. A later separate retest recorded two missed ICMP probes during each transition. These single-lab measurements are not SLA claims.

## Encrypted overlay failover

Two WireGuard tunnels shared the routed underlay. A health-check script used interface-bound probes to switch the service route following primary tunnel failure, then returned it upon recovery. Persistent tunnel startup and initial routing were verified after reboot.

| Metric | One controlled primary-interface shutdown test |
|---|---|
| Automatic switch to backup | ~2 seconds |
| HTTP recovered | ~4 seconds |
| Failed HTTP requests during failover | 1 |
| Automatic return to primary | ~3 seconds |
| Failed HTTP probes during failback | 0 observed |

The measurement uses one-second console timestamp resolution. Both tunnels shared the underlay, so this does not prove independent physical redundancy. The health-check script and HTTP responder ran from temporary storage; their startup persistence was not verified.

## Lessons

- Validating both directions prevents false success from asymmetric routing.
- A healthy routing adjacency does not ensure a working forwarding plane.
- Bound probes and application checks provide stronger evidence than tunnel status alone.
- Confirm reboot persistence separately from runtime failover.

Private keys, tunnel configuration backups, raw logs and host identifiers are excluded.
