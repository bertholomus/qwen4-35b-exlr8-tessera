# Qwen4-35B-A3B BF16 (MXFP8) on one DGX Spark

Runs the official Qwen4-35B-A3B BF16 weights (converted to MXFP8 while loading) with 3,145,728 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 115 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x-bf16 serve
```

The first start downloads about 114 GB of weights ([kindlingai's copy](https://huggingface.co/kindlingai/Qwen4-35B-A3B) of the official repo) and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Load test

16 sessions ran at once for 51 minutes on tesserax 0.8.20 with short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- 667 requests finished with no errors, after reading 24.3 million prompt tokens.
- All 42 picture tests passed.
- The lowest free memory was 27.5 GiB, and it did not keep falling.
- The longest wait for an answer was about 48 minutes. Six of the longest prompts waited more than 30 minutes while all 16 sessions were busy.

The test loaded the weights from Qwen's own repo. The recipe uses kindlingai's copy of it, which has the same files.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 197 of 222 right. In our separate test of the k4 version, most misses came from lists of about 200K tokens. If you need exact lookups in prompts that long, check the answers.
