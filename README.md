# Qwen4-35B-A3B k4 on one DGX Spark

Runs Qwen4-35B-A3B EXLR8 v2 k4 with 4,194,304 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 70 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 62 GB: the pinned EXLR8 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

Measured on 1x DGX Spark with this recipe (tesserax 0.8.19, 2026-12-22).

| Test | Result |
|---|---|
| One session, code | 147.6 tok/s |
| One session, prose | 80.8 tok/s |
| One session, structured output | 224.4 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 125.4 / 168.9 / 252.4 / 386.2 tok/s |
| Reading an 8K / 32K / 128K prompt | 3,579 / 3,625 / 3,521 tok/s |

## Load test

16 sessions ran at once with short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- tesserax 0.8.19, 50 minutes: 629 requests finished with no errors, after reading 23.4 million prompt tokens.
- tesserax 0.8.20, 11 minutes: 128 requests finished with no errors.
- The lowest free memory was 31.4 GiB, and it did not keep falling.
- The longest wait for an answer was about 45 minutes. Five of the longest prompts waited more than 30 minutes while all 16 sessions were busy.
- All 43 picture tests passed.

## Lookups in very long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 185 of 210 right on 0.8.19 and 41 of 45 on 0.8.20.

We then asked the same 48 questions (thinking off) one at a time and with 16 sessions at once, on 0.8.20:

| Prompt size | One at a time | 16 at once |
|---|---|---|
| Up to 52K tokens | 34 of 36 | 35 of 36 |
| About 190K to 210K tokens | 8 of 12 | 6 of 12 |

So the misses come mostly from very long lists, not from a busy server. If you need exact lookups in prompts that long, check the answers.
