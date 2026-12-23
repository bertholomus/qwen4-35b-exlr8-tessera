# Qwen4-35B-A3B BF16 (MXFP8) on one RTX PRO 6000

Runs the official Qwen4-35B-A3B BF16 weights, converted to MXFP8 while loading. Up to 16 sessions share 4,194,304 tokens of FP8 KV, and each can use up to 1M tokens of context. It uses the DFlash2 speculative drafter and reads pictures too.

## Run it

You need one RTX PRO 6000 (96 GB), about 115 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.20 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x-bf16 serve
```

The first start downloads about 114 GB of weights ([kindlingai's copy](https://huggingface.co/kindlingai/Qwen4-35B-A3B) of the official repo) and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

Our own RTX PRO 6000 Blackwell Max-Q at a 325 W limit, tesserax 0.8.20, 2026-12-23, with this recipe. One-session numbers are the median of 5 runs. One of the 5 code runs hit the benchmark's 8,192-token output limit before it finished, and that run is the median shown here. The other four ran at 384.0 to 478.0 tok/s.

| Test | Result |
|---|---|
| One session, code | 426.3 tok/s |
| One session, prose | 272.3 tok/s |
| One session, structured output | 712.7 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 356.6 / 521.0 / 672.6 / 877.4 tok/s |
| Reading an 8K / 32K / 128K prompt | 18,380 / 18,669 / 18,340 tok/s |

The load test below ran on a different card, a Server Edition.

## Load test

16 sessions ran at once for 41 minutes on an RTX PRO 6000 Blackwell Server Edition (Google Colab) with tesserax 0.8.20. We have not run this load test on a Max-Q or Workstation card. It used short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- 2,575 requests finished with no errors, after reading 105.7 million prompt tokens.
- All 106 picture tests passed.
- The lowest free GPU memory was 4.2 GiB, and it did not keep falling.
- The longest wait for an answer was about 36 minutes. Five of the longest prompts waited more than 30 minutes while all 16 sessions were busy.

The test loaded the weights from Qwen's own repo. The recipe uses kindlingai's copy of it, which has the same files.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 756 of 826 right. In our separate test of the k4 version, most misses came from lists of about 200K tokens. If you need exact lookups in prompts that long, check the answers.
