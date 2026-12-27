# Qwen4-35B-A3B bit300-small on a 32 GB MacBook Pro

Runs Qwen4-35B-A3B EXLR8 v2 bit300-small with 262,144 tokens of FP8 KV shared by up to 2 sessions, up to 256K tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

This recipe uses the compact 10.56 GB NF4 per-layer embedding table to fit in 32 GB of unified memory with room for 256K of FP8 KV. That smaller table is weaker on heavy tool calling than the 40.96 GB table used on larger machines.

## Run it

You need a 32 GB MacBook Pro with an M2 Max, about 50 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./macbook-pro-32gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads about 47 GB: the pinned EXLR8 weights and the DFlash2 drafter. Peak resident memory reaches about 19.2 GiB. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

MacBook Pro M2 Max (32 GB, 30-core GPU), tesserax main e92ff79b5 (knobs shipped in 0.8.20), 2026-12-26, with adaptive DFlash2 on.

| Test | Result |
|---|---|
| One session, code | 79.3 tok/s |
| One session, prose | 41.6 tok/s |
| One session, structured output | 90.7 tok/s |
| 1 / 2 sessions, total | 47.9 / 74.9 tok/s |
| Reading an 8K / 32K / 128K prompt | 587 / 578 / 565 tok/s |

## Load test and quality checks

- **5-minute soak:** 2 sessions ran at once and finished 176 requests with 0 errors and 0 swapouts. Peak resident memory was 19.2 GiB.
- **Long context:** A cold 128K prompt took 232 seconds to read, and the next turn reused the prefix in 0.51 seconds. The 128K needle check passed.
- **BusinessMark Light:** 95.76% score, 5 of 6 tasks passed (4 solved), 0 API errors, and 0 hallucinated tool arguments across 654 tool calls.
- **RealMark (1 and 2 sessions):** 1,157.2 C+ (1,049.9 at 1 session, 1,275.4 at 2 sessions), 16 of 16 tasks completed, 0 API errors, and 99.91% prompt cache hit rate.
- **Sampling sweep:** 100% JSON validity and 0% loops at temperature 0.7 and min_p 0.1.
