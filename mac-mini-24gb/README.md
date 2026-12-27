# Qwen4-35B-A3B bit272-k4d-small on a 24 GB Mac mini

Runs Qwen4-35B-A3B EXLR8 v2 bit272-k4d-small with 131,072 tokens of FP8 KV shared by up to 2 sessions, up to 128K tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

This recipe uses 2 slots so prefix reuse stays active: a repeated 126K prompt starts answering in 0.55 seconds instead of reading the whole prompt again. It uses the compact 10.56 GB NF4 per-layer embedding table to fit in 24 GB of memory. That smaller table is weaker on heavy tool calling than the 40.96 GB table used on larger machines.

## Run it

You need a Mac mini with an M4 and 24 GB of memory, about 50 GB of free disk, and tesserax 0.8.23 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-mini-24gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads about 48 GB: the pinned EXLR8 weights and the DFlash2 drafter. Close other big apps first, because peak resident memory reaches about 16.7 GiB. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

Mac mini M4 (24 GB), tesserax main cf9619a06 (matching 0.8.23), 2026-12-26, with 2 slots and adaptive DFlash2 on. With 1 slot on 0.8.23, single-session speed was 66.3 / 34.8 / 80.9 tok/s, but prefix reuse is turned off for 1 slot on this target.

| Test | Result |
|---|---|
| One session, code | 65.4 tok/s |
| One session, prose | 33.1 tok/s |
| One session, structured output | 76.2 tok/s |
| 1 / 2 sessions, total | 42.3 / 60.7 tok/s |
| Reading an 8K / 32K / 126K prompt | 353 / 351 / 334 tok/s |

## Load test and quality checks

- **5-minute soak:** 2 sessions ran at once and finished 96 requests with 0 errors and 0 loops (50.1 tok/s total). Peak resident memory was 16.7 GiB, and swap fell by 48 MiB.
- **Long context:** A cold 126K prompt took 388 seconds to read, and the next turn reused the prefix in 0.55 seconds. The 124K needle check passed.
- **BusinessMark Light:** 95.59% score, 6 of 6 tasks passed, 0 API errors, and 0 hallucinated tool arguments across 663 tool calls.
- **RealMark (1 session):** 805.4 C- with 16 of 16 tasks completed, 0 API errors, and 99.48% prompt cache hit rate.
- **Sampling sweep:** 100% JSON validity, 0% loops, and 0% truncation at temperature 0.7 and min_p 0.05.
