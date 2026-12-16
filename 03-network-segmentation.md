# 03 — Network Segmentation Lab

**CyberKnight — Suricata Network Defence Labs**

## Objective

Create a second private segment and prove, with traffic and counters, which services were allowed or blocked.

## Tools and topology

Kali acted as client and firewall. Zone B used the existing private `172.28.128.0/24` network; the tested target service address in the proof notes was `172.28.128.3`. iptables OUTPUT rules controlled Kali-originated traffic, with FORWARD rules configured for transit traffic.

## What was done

- **Configured:** allow HTTP and ICMP; drop FTP 21, SSH 22, MySQL 3306 and SMB 445.
- **Executed:** HTTP request, ping and connection attempts to each blocked service.
- **Verified:** outcomes were checked against packet/byte counters rather than screenshots alone.

## Results

- HTTP returned **200** and ping succeeded **2/2 with 0% loss**.
- FTP, SSH, MySQL and SMB all timed out.
- Counters recorded 7 accepted HTTP packets, 2 ICMP packets and 3 dropped packets for each blocked port; the final drop-all counter was 0.

## Limitations

No VLAN/802.1Q demonstration was performed. Because Kali was both client and firewall, its own traffic used OUTPUT and the FORWARD chain was never exercised (counters 0). Rules were runtime-only, not proved persistent after reboot. The planned subnet changed to match the target interface that actually existed.

## What I learned

Interface names can mislead; addresses, routes and counters tell the truth. A configured chain with a zero counter is not verified enforcement.

---

Lab-only work against an authorised private target. Implementation evidenced; unaided knowledge re-checks remain partial.
