# Qwen4-35B-A3B k4 on a 256 GB Mac Studio

Runs Qwen4-35B-A3B EXLR8 v2 k4 with 2,097,152 tokens of BF16 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need a Mac Studio with 256 GB of memory, about 70 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and this model needs more. Without it, tesserax stops with "Too many open files".

The first start downloads about 62 GB: the pinned EXLR8 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.20, 2026-12-23, with this recipe and low reasoning effort. One-session numbers are the median of 5 runs.

| Test | Result |
|---|---|
| One session, code | 265.5 tok/s |
| One session, prose | 151.7 tok/s |
| One session, structured output | 397.5 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 220.6 / 228.4 / 244.9 / 312.7 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,193 / 4,163 / 4,275 tok/s |

## Load test

8 sessions ran at once for 43 minutes on a Mac Studio (M5 Ultra, 256 GB) with tesserax 0.8.20. They used short, 8K, 32K and 128K prompts (up to 200K tokens) and pictures.

- 591 requests finished with no errors, after reading 26.6 million prompt tokens.
- The KV memory filled up to its full 2,097,152 tokens. After that, free memory stayed level at 67%.
- The longest wait for an answer was about 8 minutes, with all 8 sessions busy.
- All 38 picture tests passed.

## Lookups in very long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 176 of 195 right. On one DGX Spark, most misses came from lists of about 200K tokens. See [the one-Spark page](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-1x#lookups-in-very-long-prompts). If you need exact lookups in prompts that long, check the answers.
