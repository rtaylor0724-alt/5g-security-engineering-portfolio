# 02 · Network defense and security operations

**November 2026 | Suricata · Wazuh · Greenbone · nftables · WireGuard**

## Objective

Exercise security controls across an isolated simulated RAN/core network and verify observable results instead of relying solely on configuration.

## Live validation

| Control | Test | Recorded outcome |
|---|---|---|
| Firewall segmentation | Baseline, temporary forwarding block, removal | 3/3 baseline pings; all three test requests dropped while blocked; connectivity restored |
| IDS and SIEM | Controlled lab traffic after sensor restart | Fresh ICMP alert visible in Wazuh after manually restoring the log stream |
| VPN | WireGuard handshake and traffic | Bidirectional tunnel connectivity |
| Endpoint integrity | Create, modify and delete harmless test files | All three events visible for manager and enrolled Kali endpoint |
| Vulnerability management | Greenbone baseline and retest | ICMP timestamp disclosure finding (Low, 2.1) absent on follow-up scan |
| Availability | Ordinary HTTP with temporary rate-limit control | 3/3 HTTP 200 responses with control active; above-limit behavior not tested |

## Vulnerability remediation: ICMP timestamp disclosure

An unauthenticated scan identified timestamp disclosure on a simulated Linux gNB. Applied a targeted nftables input control, validated startup configuration and rescanned. The finding was no longer reported. Two timestamp requests were counted as dropped while ordinary ICMP reachability remained functional. Reboot checks confirmed firewall loading; follow-up PDF export remains unverified.

## Detection and triage

Configured Wazuh real-time file integrity monitoring for a dedicated lab directory. Validated the configuration, enrolled a test endpoint, and checked dashboard events for creation, modification and deletion.

A harmless file triggered a file-added alert (level 5). A matching SHA-256 hash and known creation action supported an expected-lab-activity disposition; deletion produced a level 7 event. This verified file-event triage, not live malware detection.

## Synthetic incident analysis — separate from live tests

Practice scenarios included simulated credential-access telemetry, application-to-shell activity and suspicious DNS from an authenticated session. Exercises covered evidence correlation, proposed containment and follow-up verification. These were synthetic investigations, not production threat response or live malware execution.

## Engineering takeaway

Good security validation includes positive and negative tests, preserved evidence, retesting, and clear limits on what the results prove. No employer systems were used. Raw logs and sensitive configuration details are omitted.
