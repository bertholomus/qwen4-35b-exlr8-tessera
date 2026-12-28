# Qwen4-35B-A3B v3-48g on a 256 GB Mac Studio

Runs Qwen4-35B-A3B EXLR8 v3-48g (K6 routed experts, BF16 dense weights, MXFP8 head) with the DFlash2 drafter. It holds 2,097,152 tokens of BF16 KV across up to 16 sessions, with up to 1M tokens per session, and reads pictures too.

## Run it

You need a Mac Studio with 256 GB of memory, about 80 GB of free disk, and tesserax 0.8.24 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and this model needs more. Without it, tesserax stops with "Too many open files".

The first start downloads about 72 GB: the pinned EXLR8 v3-48g weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.25, 2026-12-27, with this recipe at temperature 0. One-session numbers are the median of 6 runs.

| Test | Result |
|---|---|
| One session, code | 219.5 tok/s |
| One session, prose | 139.8 tok/s |
| One session, structured output | 332.8 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 173.3 / 277.6 / 330.9 / 415.0 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 6,140 / 7,130 / 6,123 / 6,192 tok/s |

## Load test

16 sessions burst and 12 sustained sessions ran for 5 minutes on a Mac Studio (M5 Ultra, 256 GB) with tesserax 0.8.25.

- 133 requests finished with no errors, after reading 1.78 million prompt tokens.
- Peak RSS stayed at 61.4 GiB (57.2 GiB wired), with at least 90.0 GiB of free memory and 0 swapouts.
- The 128K-token lookup check, vision checks, and 72-run BusinessMark 24x3 benchmark (92.63% average, 10 of 24 solved, 0 API errors) all passed.
