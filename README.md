<div align="center">

# Suricata Network Defence Labs

### Five hands-on labs. One isolated network. Evidence over claims.

**ELARVION — Exploring technology. Understanding systems. Building with purpose.**

`SURICATA` · `KALI LINUX` · `NMAP` · `IPTABLES` · `RSYSLOG` · `LAB-ONLY`

</div>

---

This repository presents five connected network-defence labs built and tested in a private VMware environment. The series starts with a default intrusion detection sensor, exposes a real blind spot, fixes it with custom rules, tests segmentation and evasion, and finishes with local SOC-style log collection, triage and handover.

> **Honest position:** I am a cybersecurity learner. This is lab work, not a production SOC, IPS deployment or professional certification. Implementation was evidenced; unaided knowledge re-checks remain partial, so this repository does not claim viva readiness.

## The five labs

| # | Lab | Question answered | Verified result |
|---|---|---|---|
| 1 | [IDS First Look](01-ids-first-look.md) | What does a default Suricata sensor see — and miss? | Internal SYN scan: 0 alerts; aggressive scan: 141 alerts across 11 signatures; noise tuning verified |
| 2 | [Write Your Own Rules](02-write-your-own-rules.md) | Can custom rules close the blind spot? | SIDs 9000001–9000003 each fired once in live tests |
| 3 | [Network Segmentation](03-network-segmentation.md) | Can allowed and blocked services be proved with counters? | HTTP/ICMP allowed; FTP, SSH, MySQL and SMB timed out |
| 4 | [Evasion vs Detection](04-evasion-vs-detection.md) | Do fragmentation and slow timing beat the rules? | Fragmentation detected; slow scan evaded, then SID 9000004 caught the tested rate |
| 5 | [SOC in a Box](05-soc-in-a-box.md) | Can alerts become triage records and a handover? | Local rsyslog collection, SOC-001/SOC-002 triage and SHA-256 handover |

## Lab environment

- Kali Linux sensor/client: `192.168.88.140` on `eth0`
- Intentionally vulnerable lab target: `192.168.88.142`
- Isolated lab network: `192.168.88.0/24`; Suricata `HOME_NET` set to that subnet
- Suricata 8.0.8 in Lab 1, AF-Packet capture, Emerging Threats Open rules plus local rules
- A second private segment was used in Lab 3: `172.28.128.0/24`

All scans were directed only at the authorised lab target. Do not run these tests against systems you do not own or have clear permission to test.

## Skills demonstrated

Sensor deployment and config testing · packet-capture diagnosis · alert counting and interpretation · custom Suricata signatures and thresholds · rule-load troubleshooting by bisection · iptables policy proof with counters · controlled evasion testing · detection tuning · rsyslog `imfile` collection · incident triage · hashed evidence handover.

## How to read this repository

Start with Lab 1 and follow the numbers: each lab uses a finding from the previous one. The safe custom rule text is in [`local.rules`](local.rules). Status words are deliberate: **configured** is not **executed**, **tested** is not **verified**. Evidence and ethics notes are in [`evidence-and-ethics.md`](evidence-and-ethics.md). Submission reports, screenshots, archives and personal details are intentionally excluded.

## Honest limitations

- Kali was attacker, sensor and collector together, so traffic between other virtual machines was not seen and separate-collector forwarding was not proved.
- An IDS detects; this work did not demonstrate IPS blocking.
- Lab 3 did not demonstrate VLAN/802.1Q, its FORWARD counters stayed at 0, and firewall rules were runtime-only.
- Threshold rules can still miss slower activity and can create false positives if tuned too low.
- Lab 5 is local SOC-style practice, not a production SIEM or staffed SOC.
