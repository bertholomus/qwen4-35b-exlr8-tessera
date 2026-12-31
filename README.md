# Qwen4-35B-A3B bit325-k4d on one DGX Spark

Runs Qwen4-35B-A3B EXLR8 v2 bit325-k4d (3.25 bpw) with K4 dense weights, INT8 activations, and BF16 residual pins. It gives up to 16 sessions a shared pool of 6,291,456 FP8 KV tokens, up to 1M tokens of context per session, and adaptive DFlash2 speculative decoding. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 70 GB of free disk, and tesserax 0.8.26 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 61 GB: the pinned EXLR8 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x DGX Spark, tesserax 0.8.26, 2026-12-30, with this exact recipe and adaptive DFlash2 on. One-session numbers are the median of 6 runs. The 128K needle test passed at 131,018 tokens, and count-to-200 passed 3 of 3.

| Test | Result |
|---|---|
| One session, code | 178.2 tok/s |
| One session, prose | 100.5 tok/s |
| One session, structured output | 246.3 tok/s |
| One session, counting | 250.8 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 132.2 / 224.0 / 283.8 / 414.8 tok/s |
| Reading an 8K / 32K / 128K prompt | 6,337 / 8,056 / 7,890 tok/s |

All 324 compiled kernels checked clean with zero register spills.

## Load test

On 2026-12-30 we ran a 16-session load test on a DGX Spark with tesserax 0.8.26 at the 6,291,456-token FP8 KV pool.

- 565 requests finished with no errors and 0 loops (394.3 tok/s total output).
- All 5 standalone picture checks passed with 0 errors.
- The lowest free memory was 80.0 GiB (81,907 MiB), with 0 swap activity.

## Agent and quality checks

- **BusinessMark (24 jobs, 3 tries each):** 10 of 24 jobs solved 3 times out of 3, with 54 of 72 tries passed (75.0%). Average score was 91.93% (+/- 2.89%), speed score 55.1, 0 hard fails, 0 unsafe actions, and 0 API errors.
- **RealMark:** 2,422.1 B across 1, 2 and 4 sessions (48 of 48 tasks, 0 API errors; 1,999.0 at 1 session, 2,401.3 at 2, 2,960.3 at 4).
- **Sampling sweep:** 100% pass rate, 100% JSON validity, and 0% loops at the recipe default (`temperature 0.7`, `think_temperature 1.0`, `min_p 0.12`).
- **Agent protocol checks:** 33 of 33 raw OpenAI and Anthropic wire checks passed with 0 hard errors.
