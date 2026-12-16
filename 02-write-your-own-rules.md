# 02 — Write Your Own Rules

**CyberKnight — Suricata Network Defence Labs**

## Objective

Write and live-test local Suricata rules for the internal scan Lab 1 missed, plus FTP login and repeated SSH connection activity.

## Tools and topology

Same isolated Kali sensor and lab target. Custom rules were loaded from `local.rules`; clean text is preserved in [`local.rules`](local.rules).

## What was done

- **Configured:** SID 9000001 internal SYN scan (20 SYNs/10 seconds), 9000002 FTP `USER` content, and 9000003 repeated SSH connections (5/60 seconds).
- **Diagnosed:** leading whitespace silently prevented rule lines loading; bisection isolated the cause.
- **Tested:** full configuration loaded 53,595 rules / 53,600 signatures.
- **Executed:** one controlled live test for each rule, from a 440-line `fast.log` baseline.

## Results

`fast.log` rose by exactly three lines. **9000001, 9000002 and 9000003 each fired once.** Most importantly, 9000001 caught the internal SYN scan that produced no default-rule alert in Lab 1.

## Limitations

Threshold `type both` alerts once per window by design. A scan below 20 SYNs/10 seconds can miss 9000001; the FTP rule can also fire for legitimate users; the SSH rule counts TCP connections, not failed passwords inside encrypted SSH. Same-VM visibility still applies.

## What I learned

A rule in a file is not a loaded rule, and a loaded rule is not a verified detection. Baselines and one-variable tests make the difference visible.

---

Lab-only work against an authorised private target. Implementation evidenced; unaided knowledge re-checks remain partial.
