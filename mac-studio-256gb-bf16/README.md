# Qwen4-35B-A3B BF16 on Mac Studio (256 GB)

Runs the official Qwen4-35B-A3B BF16 weights (with MXFP8 head) with 2,097,152 tokens of BF16 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need a Mac Studio with 256 GB of unified memory, about 115 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb-bf16 serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads about 114 GB of weights ([kindlingai's copy](https://huggingface.co/kindlingai/Qwen4-35B-A3B) of the official repo) and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.20, 2026-12-23, with this recipe and low reasoning effort. One-session numbers are the median of 5 runs. One of the 5 code runs hit the benchmark's 8,192-token output limit before it finished, at 213.2 tok/s.

| Test | Result |
|---|---|
| One session, code | 214.4 tok/s |
| One session, prose | 109.5 tok/s |
| One session, structured output | 322.2 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 191.5 / 248.7 / 329.7 / 368.7 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,882 / 4,957 / 4,669 tok/s |

## Load test

8 sessions ran at once for 44 minutes on a Mac Studio (M5 Ultra, 256 GB) with tesserax 0.8.20. They used short, 8K, 32K and 128K prompts (up to 200K tokens) and pictures.

- 648 requests finished with no errors, after reading 28.4 million prompt tokens.
- The KV memory filled up to its full 2,097,152 tokens within the first 15 minutes. After that, free memory stayed level at 49% to 50%.
- The longest wait for an answer was about 27 minutes, with all 8 sessions busy.
- All 42 picture tests passed.

The test loaded the weights from Qwen's own repo. The recipe uses kindlingai's copy, which has the same files.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 187 of 211 right (24 wrong). In our separate test of the k4 version, most misses came from lists of about 200K tokens. If you need exact lookups in prompts that long, check the answers.
