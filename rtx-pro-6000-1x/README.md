# Qwen4-35B-A3B k4-q8 on one RTX PRO 6000

Runs Qwen4-35B-A3B EXLR8 v2 k4-q8 (4.00 bpw) with native Q8_0 dense weights, INT8 activations, and BF16 residual pins. It gives up to 16 sessions a shared pool of 5,636,096 FP8 KV tokens, up to 1M context per session, and DFlash2 speculative decoding. It reads pictures too.

## Run it

You need one RTX PRO 6000 (96 GB), about 70 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.24 or newer (certified on 0.8.25). tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads about 63 GB: the pinned EXLR8 k4 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

Our own RTX PRO 6000 Blackwell Max-Q at a 325 W limit, tesserax 0.8.25, 2026-12-27, with this exact recipe. One-session numbers are from SparkDash with adaptive DFlash2 on. The 128K needle test passed in 5.05 seconds.

| Test | Result |
|---|---|
| One session, code | 580.3 tok/s |
| One session, prose | 353.3 tok/s |
| One session, structured output | 793.5 tok/s |
| One session, counting | 884.4 tok/s |
| 1 / 2 / 4 / 8 / 16 sessions, total | 440.1 / 806.7 / 899.7 / 1,342.7 / 1,747.8 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 21,782 / 24,043 / 25,318 / 24,819 tok/s |

All 244 compiled kernels checked clean with zero register spills.

## Load test

On 2026-12-27 we ran a 5-minute 16-session load test on our RTX PRO 6000 Max-Q with tesserax 0.8.25 at the 5,636,096-token FP8 KV pool.

- 522 requests finished with no errors and 0 loops (prompts up to 210K tokens).
- 31 of 31 picture requests in the load test passed (plus 5 of 5 standalone picture checks).
- The lowest free GPU memory was 3.0 GiB (3,079 MiB).

## Agent and quality checks

- **BusinessMark (24 jobs, 3 tries each):** 12 of 24 jobs solved 3 times out of 3, with 62 of 72 tries passed (86.1%). Average score was 94.49% (+/- 0.40%), speed score 189.6, 0 hard fails, and 0 API errors.
- **RealMark:** 3,687.7 B+ across 1, 2 and 4 sessions (48 of 48 tasks, 0 API errors).
- **Sampling sweep:** 100% JSON validity and 0% loops at the best arm (`temperature 0.8`, `min_p 0.15`); 100% JSON validity at the recipe default (`temperature 1.0`, `min_p 0.15`).
- **Lookups in long prompts:** 155 of 176 right in the 16-session load test. If you need exact lookups in lists of about 200K tokens, check the answers.
