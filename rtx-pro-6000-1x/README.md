# Qwen4-35B-A3B k6 on one RTX PRO 6000

Runs Qwen4-35B-A3B EXLR8 v2 k6 with 4,980,736 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need one RTX PRO 6000 (96 GB), about 80 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.20 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads about 70 GB: the pinned EXLR8 k6 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

Our own RTX PRO 6000 Blackwell Max-Q at a 325 W limit, tesserax 0.8.20, 2026-12-23, with this recipe and low reasoning effort. One-session numbers are the median of 5 runs. One of the 5 code runs hit the benchmark's 8,192-token output limit before it finished; its speed was in line with the others.

| Test | Result |
|---|---|
| One session, code | 430.9 tok/s |
| One session, prose | 231.2 tok/s |
| One session, structured output | 694.4 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 382.1 / 519.2 / 825.2 / 955.0 tok/s |
| Reading an 8K / 32K / 128K prompt | 12,375 / 12,760 / 12,481 tok/s |

The load test below ran on a different card, a Server Edition.

## Load test

16 sessions ran at once for 43 minutes on an RTX PRO 6000 Blackwell Server Edition (Google Colab) with tesserax 0.8.20. We have not run this load test on a Max-Q or Workstation card. It used short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- 1,926 requests finished with no errors, after reading 79.6 million prompt tokens.
- All 87 picture tests passed.
- The lowest free GPU memory was 4.0 GiB, and it did not keep falling.
- The longest wait for an answer was about 40 minutes. Seven of the longest prompts waited more than 30 minutes while all 16 sessions were busy.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 564 of 622 right. In our separate test of the k4 version, most misses came from lists of about 200K tokens. If you need exact lookups in prompts that long, check the answers.
