# Qwen4-35B-A3B BF16 (MXFP8) on one DGX Spark

Runs the official Qwen4-35B-A3B BF16 weights, converted to MXFP8 while loading, with the DFlash2 speculative drafter. Up to 16 sessions share 3,145,728 tokens of FP8 KV, and each can use up to 1M tokens of context. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 115 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x-bf16 serve
```

The first start downloads about 114 GB of weights ([kindlingai's copy](https://huggingface.co/kindlingai/Qwen4-35B-A3B) of the official repo) and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

One DGX Spark, tesserax 0.8.20, 2026-12-23, with this recipe. One-session numbers are the median of 5 runs.

| Test | Result |
|---|---|
| One session, code | 117.2 tok/s |
| One session, prose | 68.9 tok/s |
| One session, structured output | 183.0 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 85.6 / 140.7 / 184.1 / 248.1 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,259 / 4,559 / 4,370 tok/s |

## Load test

16 sessions ran at once for 51 minutes on tesserax 0.8.20 with short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- 667 requests finished with no errors, after reading 24.3 million prompt tokens.
- All 42 picture tests passed.
- The lowest free memory was 27.5 GiB. It stayed near 32 GiB for most of the test, then fell by about 4 GiB while the last prompts of about 200K tokens finished.
- The longest wait for an answer was about 48 minutes. Six of the longest prompts waited more than 30 minutes while all 16 sessions were busy.

The test loaded the weights from Qwen's own repo. The recipe uses kindlingai's copy of it, which has the same files.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 197 of 222 right. In our separate test of the k4 version, most misses came from lists of about 200K tokens. If you need exact lookups in prompts that long, check the answers.
