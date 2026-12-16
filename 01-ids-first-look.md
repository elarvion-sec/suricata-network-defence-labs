# 01 — IDS First Look

**CyberKnight — Suricata Network Defence Labs**

## Objective

Deploy Suricata, generate controlled scan traffic, interpret every signature and tune one noisy decoder alert without weakening real scan detection.

## Tools and topology

Kali Linux `192.168.88.140` ran Suricata 8.0.8 on `eth0`; the only target was the lab host `192.168.88.142` on `192.168.88.0/24`. `HOME_NET` matched the lab subnet and Emerging Threats Open rules were loaded (69,570 loaded, 53,593 enabled at initial deployment, per the final report).

## What was done

- **Configured/tested:** sensor, AF-Packet interface and rule set.
- **Executed:** a TCP SYN scan, then diagnostics when `fast.log` stayed empty.
- **Verified capture:** 2,053 decoded packets and 2,002 flows, with 0 alerts — so capture worked while detection missed the internal stealth scan.
- **Executed:** an aggressive Nmap scan with version, OS and default-script probes.
- **Tuned in three measured iterations:** two suppress attempts did not verify; known TLS decoder-noise SID 2230002 was then disabled and retested.

## Results

- SYN scan: **0 alerts**, an honest false-negative/blind-spot finding.
- Aggressive scan: **141 alerts across 11 signatures**. The largest was ET SCAN Possible Nmap User-Agent Observed, SID 2024364, with 81 alerts.
- Final tuning check: SID 2230002 stayed flat at 16 while SID 2024364 rose by 83, showing the noise stopped and scan detection remained intact.

## Limitations

Default external-to-internal rule direction, thresholds and half-open traffic can hide internal reconnaissance. Disabling a decoder rule is broader than a surgical suppress. The same-VM sensor saw Kali-involved traffic only; other-VM traffic remained unseen. This was IDS detection, not IPS blocking.

## What I learned

Count, name, judge, then act. An empty log is a diagnostic problem, not proof that nothing happened.

---

Lab-only work against an authorised private target. Implementation evidenced; unaided knowledge re-checks remain partial.
