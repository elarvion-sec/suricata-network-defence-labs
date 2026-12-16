# 05 — SOC in a Box

**CyberKnight — Suricata Network Defence Labs**

## Objective

Turn Suricata alerts into a local SOC-style workflow: collection, triage, a simulated campaign, escalation and a hashed handover.

## Tools and topology

Kali remained sensor and local collector. rsyslog 8.2610 used `imfile` to collect Suricata `fast.log` into `/var/log/soc-suricata.log`; the only scan target remained the private lab host.

## What was done

- **Audited/fixed:** a wrong-interface fault; target ping then succeeded 4/4 with ARP on `eth0`.
- **Configured/tested:** rsyslog and the Suricata-to-SOC-log input; historical Lab 4 alerts were imported.
- **Verified live:** a rerun moved `fast.log` from 3 to 5 lines and the SOC log from 4 to 6, including SIDs 9000004 and 9000001.
- **Triaged:** SOC-001 as High.
- **Simulated campaign:** SSH, slow-scan and FTP activity fired SIDs 9000003, 9000004 and 9000002; logs moved 5→8 and 6→9.
- **Escalated and handed over:** SOC-002 as Critical, then a six-file SHA-256 handover and verified sensor stop.

## Results

Alerts reached the local SOC log in live tests, three custom rules fired during the campaign, and both triage records and the hashed handover were completed. Evidence items 001–011 were reviewed in the project register.

## Limitations

This was not a production SOC or SIEM. Kali was attacker, sensor and collector together; separate-collector forwarding and other-VM visibility were not proved. Stop packet/drop statistics were not shown in the daemon-log tail, so they are not claimed.

## What I learned

Detection becomes defence work when alerts are collected, prioritised, explained and handed over with integrity checks.

---

Lab-only work against an authorised private target. Implementation evidenced; unaided knowledge re-checks remain partial.
