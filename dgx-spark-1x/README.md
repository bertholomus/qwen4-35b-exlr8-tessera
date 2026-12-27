# Qwen4-35B-A3B k6 on one DGX Spark

Runs Qwen4-35B-A3B EXLR8 v2 k6 with 6,029,312 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 80 GB of free disk, and tesserax 0.8.24 or newer.

The main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 70 GB: the pinned EXLR8 weights and the DFlash2 drafter. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x DGX Spark, tesserax 0.8.20, 2026-12-23, low reasoning effort, at the earlier 4,194,304 FP8 KV pool. This recipe then read prompts in blocks of 4,096 tokens. It now reads them in order, in blocks of 2,048, which was about as fast. One-session numbers are the median of 5 runs. In 2 of the 5 code runs the model used all 8,192 allowed tokens on thinking and never reached the answer. Those two ran at 119.3 and 117.4 tok/s.

| Test | Result |
|---|---|
| One session, code | 120.6 tok/s |
| One session, prose | 71.0 tok/s |
| One session, structured output | 191.5 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 113.0 / 141.5 / 222.3 / 315.5 tok/s |
| Reading an 8K / 32K / 128K prompt | 3,990 / 4,103 / 3,976 tok/s |

## Same prompt, same scores

Since 2026-12-24 this recipe reads prompts in order, in blocks of 2,048 tokens. We sent the same prompt six times at each of five lengths, from about 600 to 40,000 tokens. The scores for the first answer token were identical every time. With the earlier setting they changed from run to run. Longer answers can still differ, because the speculative drafter is on.

We ran each setting twice on tesserax 0.8.20, with thinking and prompt reuse off:

| Test | Now | Before |
|---|---|---|
| Reading an 8K prompt | 4,047 and 4,035 tok/s | 4,077 and 4,043 tok/s |
| One session | 115 and 120 tok/s | 118 and 119 tok/s |
| 4 sessions, total | 198 and 195 tok/s | 190 and 187 tok/s |
| 8 sessions, total | 228 and 235 tok/s | 240 and 231 tok/s |

This is a different test from the speed table above, so compare the two columns only with each other.

## Load test

On 2026-12-27 we tested the expanded 6,029,312-token FP8 KV pool on tesserax 0.8.24 with 16 sessions at once, long prompts, and pictures.

- 158 requests finished with no errors and no loops.
- All 9 picture tests passed.
- The lowest free memory was 8.3 GiB, with 0.0 MiB of swap used.
- A follow-up check at 6,291,456 tokens also passed with 5.1 GiB free and no swap, so 6,029,312 leaves a tested cushion.

An earlier 51-minute soak on tesserax 0.8.20 at 4,194,304 tokens finished 660 requests (23.6 million prompt tokens, up to 210K tokens per prompt, and 43 picture tests) with no errors. The longest wait for an answer was about 47 minutes while all 16 sessions were busy.

## Lookups in very long prompts

The 51-minute load test also asks the model to find one item in a long list of near-identical lines. It got 193 of 220 right.

We asked the smaller k4 version of these weights the same 48 questions (thinking off) one at a time and with 16 sessions at once, on tesserax 0.8.20:

| Prompt size | One at a time | 16 at once |
|---|---|---|
| Up to 52K tokens | 34 of 36 | 35 of 36 |
| About 190K to 210K tokens | 8 of 12 | 6 of 12 |

So the misses come mostly from very long lists, not from a busy server. If you need exact lookups in prompts that long, check the answers.
