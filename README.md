# Qwen4-35B-A3B k4 on one RTX PRO 6000

Runs Qwen4-35B-A3B EXLR8 v2 k4 with native Q8_0 dense weights, INT8 activations, and BF16 residual pins. It gives up to 16 sessions a shared pool of 5,636,096 FP8 KV tokens, up to 1M context per session, and DFlash2 speculative decoding. It reads pictures too.

## Run it

You need one RTX PRO 6000 (96 GB), about 70 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.24 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads about 63 GB: the pinned EXLR8 k4 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

Our own RTX PRO 6000 Blackwell Max-Q at a 325 W limit, tesserax 0.8.24, 2026-12-27, with this exact recipe. One-session numbers are from SparkDash with adaptive DFlash2 on. The 128K needle test passed in 5.12 seconds.

| Test | Result |
|---|---|
| One session, code | 566.4 tok/s |
| One session, prose | 340.5 tok/s |
| One session, structured output | 900.7 tok/s |
| 1 / 2 / 4 / 8 / 16 sessions, total | 455.8 / 761.0 / 819.2 / 1,140.9 / 1,551.5 tok/s |
| Reading an 8K / 32K / 128K prompt | 22,174 / 25,449 / 24,881 tok/s |

All 244 compiled kernels checked clean with zero register spills.

## Load test

On 2026-12-27 we ran a 16-session load test on our RTX PRO 6000 Max-Q with tesserax 0.8.24 at the 5,636,096-token FP8 KV pool.

- 501 requests finished with no errors.
- The lowest free GPU memory was 3.9 GiB (4,039 MiB).
- A follow-up check at 5,767,168 tokens also finished 501 requests with 2.5 GiB free, so 5,636,096 leaves a tested cushion.

An earlier 11.8-minute soak on the same k4 INT8 stack at 5,505,024 tokens finished 867 requests (up to 210K tokens per prompt) with no errors, no loops, and 53 of 53 picture tests passed.

## Agent and quality checks

- **BusinessMark (24 jobs, 3 tries each):** 12 of 24 jobs solved 3 times out of 3, 61 of 72 tries passed (84.7%), 94.24% average score, speed score 173.2, 0 API errors.
- **RealMark:** 3,624.6 B across 1, 2 and 4 sessions (48 of 48 tasks, 0 API errors).
- **Sampling sweep:** 100% JSON validity, 0% loops, and 0% truncation at temperature 1.0 and min_p 0.15.
- **Lookups in long prompts:** 257 of 285 right in the 11.8-minute soak. If you need exact lookups in lists of about 200K tokens, check the answers.
