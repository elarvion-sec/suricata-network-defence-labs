# 04 — Evasion vs Detection

**CyberKnight — Suricata Network Defence Labs**

## Objective

Challenge the custom scan rule with a normal control, fragmentation and slow timing, then tune only after measuring a miss.

## Tools and topology

Same Suricata sensor and authorised lab target, using SID 9000001 and a new slow-scan rule, SID 9000004 (10 SYNs/60 seconds).

## What was done

- **Control:** normal SYN scan from a zero-alert baseline.
- **Fragmentation:** fragmented SYN scan.
- **Slow timing:** one-second scan delay across the top 30 ports.
- **Tuning:** added 9000004, configuration-tested it (53,596 loaded, 0 failed), restarted and repeated the slow scan.

## Results

- Control: 9000001 fired.
- Fragmentation: 9000001 fired again — fragmentation did not evade it.
- Slow scan: **missed** by 9000001 because it stayed below 20 SYNs/10 seconds.
- Retest: 9000004 fired once at the tested slow rate. Clean stop recorded 114 packets and 0 drops.

## Limitations

Activity slower than 10 SYNs/60 seconds or touching fewer than 10 ports can still evade these thresholds. Lower thresholds increase false-positive risk. ET SID 2024364 did not fire for these plain internal SYN scans. IDS detection is not blocking, and same-VM visibility remains limited.

## What I learned

Evasion testing is useful only with a control, a baseline and a retest. Tuning should answer a measured miss, not a guess.

---

Lab-only work against an authorised private target. Implementation evidenced; unaided knowledge re-checks remain partial.
