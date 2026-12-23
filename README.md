# Qwen4-35B-A3B k4 on a 256 GB Mac Studio

Runs Qwen4-35B-A3B EXLR8 v2 k4 with 2,097,152 tokens of BF16 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need a Mac Studio with 256 GB of memory, about 70 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./mac-studio-256gb serve
```

The first start downloads about 62 GB: the pinned EXLR8 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Load test

8 sessions ran at once for 43 minutes on a Mac Studio (M5 Ultra, 256 GB) with tesserax 0.8.20. They used short, 8K, 32K and 128K prompts (up to 200K tokens) and pictures.

- 591 requests finished with no errors, after reading 26.6 million prompt tokens.
- The KV memory filled up to its full 2,097,152 tokens. After that, free memory stayed level at 67%.
- The longest wait for an answer was about 8 minutes, with all 8 sessions busy.
- All 38 picture tests passed.

We have not measured the speed of a single session on this setup yet.

## Lookups in very long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 176 of 195 right. On one DGX Spark, most misses came from lists of about 200K tokens. See [the one-Spark page](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-1x#lookups-in-very-long-prompts). If you need exact lookups in prompts that long, check the answers.
