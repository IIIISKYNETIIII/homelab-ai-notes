# Small evolved programs ("nanites"): what worked and what did not

**Vision.** A very small, compressed AI made of tiny programs that grow with the available resources (Docker-like, not an OS), with its own compact bytecode **and a readable disassembler**. Safety brakes first. Every idea is judged on a fixed benchmark ("v6") rather than on intuition.

## Results (all small samples, one lab)
- **Dictionary compression of programs:** about 5.5x on never-seen programs, exact round trip 142/142. But compressed size 84.7 KB (+13 KB dictionary) vs 61.3 KB for zlib with a dictionary on the source: **not better than zlib+dictionary**.
- **Signed packets:** 4320/4320 tampered packets refused, 0 false acceptance; 60/60 delivered, 4/4 attacks refused in a development network.
- **Specialists by blocks (mixture-of-experts of tiny programs):** blocks of 16 situations reach 97-99 % on a single thread in 1.5-2 min, but results are **all or nothing** depending on the block and luck (n=2 per case); larger blocks mostly fail (0-58 %).
- **Fleet test, 10 min, 20 workers on 7 machines:** 200 blocks tried, 25 reached at least 90 % (12.5 %), mean 0.28, 105 under 5 %. Extrapolated cost to cover 5625 blocks: about 37 h at that rate with 1 try per minute.

## Help wanted
- A statistically honest protocol (more runs per block, confidence intervals).
- Ideas on why results are all-or-nothing (search landscape? seeds?).
- Prior art: similar "tiny evolved programs + dictionary" work we should read.
