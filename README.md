# Qwen4-35B-A3B recipes for Tessera

<!-- banner:start -->
![Qwen4-35B-A3B recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Qwen4-35B-A3B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | Many sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x&nbsp;DGX&nbsp;Spark, 128&nbsp;GB | [bit325-k4d](#1x-dgx-spark-128-gb-qwen4-35b-a3b-bit325-k4d) | **178.2** | **414.8**&nbsp;(8&nbsp;sessions) | **8,056** | 1M | 6,291,456&nbsp;fp8 |
| 1x&nbsp;DGX&nbsp;Spark, 128&nbsp;GB | [BF16 (MXFP8)](#1x-dgx-spark-128-gb-qwen4-35b-a3b-bf16-mxfp8) | **117.2** | **248.1**&nbsp;(8&nbsp;sessions) | **4,559** | 1M | 3,145,728&nbsp;fp8 |
| 2x&nbsp;DGX&nbsp;Spark, 256&nbsp;GB | [k6](#2x-dgx-spark-256-gb-qwen4-35b-a3b-k6) | **200.4** | **476.8**&nbsp;(8&nbsp;sessions) | **7,049** | 1M | 6,291,456&nbsp;fp8 |
| Mac&nbsp;mini&nbsp;M4, 24&nbsp;GB | [bit272-k4d-small](#mac-mini-m4-24-gb-qwen4-35b-a3b-bit272-k4d-small) | **65.4** | **60.7**&nbsp;(2&nbsp;sessions) | **351** | 131,072 | 131,072&nbsp;fp8 |
| Mac&nbsp;Studio, 256&nbsp;GB | [k6](#mac-studio-256-gb-qwen4-35b-a3b-k6) | **219.5** | **415.0**&nbsp;(8&nbsp;sessions) | **7,130** | 1M | 2,097,152&nbsp;bf16 |
| Mac&nbsp;Studio, 256&nbsp;GB | [BF16](#mac-studio-256-gb-qwen4-35b-a3b-bf16) | **214.4** | **368.7**&nbsp;(8&nbsp;sessions) | **4,957** | 1M | 2,097,152&nbsp;bf16 |
| MacBook&nbsp;Pro&nbsp;M2&nbsp;Max, 32&nbsp;GB | [bit300-small](#macbook-pro-m2-max-32-gb-qwen4-35b-a3b-bit300-small) | **79.3** | **74.9**&nbsp;(2&nbsp;sessions) | **578** | 262,144 | 262,144&nbsp;fp8 |
| 1x&nbsp;RTX&nbsp;PRO&nbsp;6000, 96&nbsp;GB | [k4-q8](#1x-rtx-pro-6000-96-gb-qwen4-35b-a3b-k4-q8) | **580.3** | **1,747.8**&nbsp;(16&nbsp;sessions) | **24,043** | 1M | 5,636,096&nbsp;fp8 |
| 1x&nbsp;RTX&nbsp;PRO&nbsp;6000, 96&nbsp;GB | [BF16 (MXFP8)](#1x-rtx-pro-6000-96-gb-qwen4-35b-a3b-bf16-mxfp8) | **426.3** | **877.4**&nbsp;(8&nbsp;sessions) | **18,669** | 1M | 4,194,304&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Keep them on a local SSD, because Qwen4 reads its embedding tables from disk while it answers. A network drive makes it much slower.

The first start also builds GPU code for your machine, and this can take a while. On two DGX Sparks that had never run the k6 recipe, the server was still not ready 30 minutes after the download. The next start took 5 minutes, because the finished code is kept in `~/.cache/tessera/kernels`.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: Qwen4-35B-A3B bit325-k4d

[![Qwen4-35B-A3B bit325-k4d on 1x DGX Spark, 128 GB: 178.2 tok/s for one session, 414.8 tok/s in total for 8 sessions, 8,056 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#719c1663d7734df4e86dd2bfaba789652ff0e73d serve
```

Needs tesserax 0.8.26 or newer. Tested: 2026-12-30 on a DGX Spark with tesserax 0.8.26. 16 sessions ran at 6,291,456 FP8 KV: 565 requests finished with no errors, 0 swap used, and at least 80.0 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x/)**

### 1x DGX Spark, 128 GB: Qwen4-35B-A3B BF16 (MXFP8)

[![Qwen4-35B-A3B BF16 (MXFP8) on 1x DGX Spark, 128 GB: 117.2 tok/s for one session, 248.1 tok/s in total for 8 sessions, 4,559 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x-bf16.svg)](dgx-spark-1x-bf16/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#42827621f3f24f4f5f50e9bc745daf7ac7e8ef2b serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 51 minutes: 667 requests finished with no errors, and at least 27.5 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x-bf16/)**

### 2x DGX Spark, 256 GB: Qwen4-35B-A3B k6

[![Qwen4-35B-A3B k6 on 2x DGX Spark, 256 GB: 200.4 tok/s for one session, 476.8 tok/s in total for 8 sessions, 7,049 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#37bef03833f5a277fa8674145a1a561eee1735bd`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 46 minutes: 982 requests finished with no errors, and at least 47.4 GiB of memory stayed free on each Spark.

**[Recipe and full results](dgx-spark-2x/)**

### Mac mini M4, 24 GB: Qwen4-35B-A3B bit272-k4d-small

[![Qwen4-35B-A3B bit272-k4d-small on Mac mini M4, 24 GB: 65.4 tok/s for one session, 60.7 tok/s in total for 2 sessions, 351 tok/s prefill, 131,072 tokens of context](docs/cards/mac-mini-24gb.svg)](mac-mini-24gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#a48de04c4bfa12ed3e030a09c550148a3924bd89 serve
```

Needs tesserax 0.8.23 or newer. Tested: 2026-12-26 on an M4 with tesserax 0.8.23. 2 sessions ran for 5 minutes: 96 requests finished with no errors, peak RSS 16.7 GiB, and swap fell by 48 MiB.

**[Recipe and full results](mac-mini-24gb/)**

### Mac Studio, 256 GB: Qwen4-35B-A3B k6

[![Qwen4-35B-A3B k6 on Mac Studio, 256 GB: 219.5 tok/s for one session, 415.0 tok/s in total for 8 sessions, 7,130 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#6e6eefbdf2f6c3ead4d15bf9f8212b3841804330 serve
```

Needs tesserax 0.8.24 or newer. Tested: 2026-12-27 on an M5 Ultra with tesserax 0.8.25. 12 to 16 sessions ran for 5 minutes: 133 requests finished with no errors, peak RSS 61.4 GiB, 0 swapouts, and at least 90 GiB of memory stayed free.

**[Recipe and full results](mac-studio-256gb/)**

### Mac Studio, 256 GB: Qwen4-35B-A3B BF16

[![Qwen4-35B-A3B BF16 on Mac Studio, 256 GB: 214.4 tok/s for one session, 368.7 tok/s in total for 8 sessions, 4,957 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb-bf16.svg)](mac-studio-256gb-bf16/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#e3cf53920d6c96ae5ea72a3589b973f673392658 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 44 minutes: 648 requests finished with no errors, and at least 49% of memory stayed free.

**[Recipe and full results](mac-studio-256gb-bf16/)**

### MacBook Pro M2 Max, 32 GB: Qwen4-35B-A3B bit300-small

[![Qwen4-35B-A3B bit300-small on MacBook Pro M2 Max, 32 GB: 79.3 tok/s for one session, 74.9 tok/s in total for 2 sessions, 578 tok/s prefill, 262,144 tokens of context](docs/cards/macbook-pro-32gb.svg)](macbook-pro-32gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#9a7284aca0e2e2e7ae88bd48803461dc99915b51 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-26 on an M2 Max with tesserax 0.8.20. 2 sessions ran for 5 minutes: 176 requests finished with no errors, peak RSS 19.2 GiB, and 0 swapouts.

**[Recipe and full results](macbook-pro-32gb/)**

### 1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B k4-q8

[![Qwen4-35B-A3B k4-q8 on 1x RTX PRO 6000, 96 GB: 580.3 tok/s for one session, 1,747.8 tok/s in total for 16 sessions, 24,043 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#c8ef6fd100f3bbdc9375d31c36679cca3719d02c serve
```

Needs tesserax 0.8.24 or newer. Tested: 2026-12-27 on an RTX PRO 6000 Max-Q with tesserax 0.8.25. 16 sessions ran at 5,636,096 FP8 KV: 522 requests finished with no errors, and at least 3.0 GiB of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x/)**

### 1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B BF16 (MXFP8)

[![Qwen4-35B-A3B BF16 (MXFP8) on 1x RTX PRO 6000, 96 GB: 426.3 tok/s for one session, 877.4 tok/s in total for 8 sessions, 18,669 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x-bf16.svg)](rtx-pro-6000-1x-bf16/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#dc13a0a865116dc19fbefd881acdc8a0ba174a4c serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an RTX PRO 6000 Server Edition with tesserax 0.8.20. 16 sessions ran for 41 minutes: 2,575 requests finished with no errors, and at least 4.2 GiB of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x-bf16/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `qwen4-35b-a3b` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen4-35b-a3b", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. The first four rows are our own runs on one RTX PRO 6000, one 256 GB Mac Studio, and one DGX Spark. On tesserax 0.8.26, bit325-k4d with INT8 activations on one DGX Spark solved 10 of 24 jobs at 91.9% average score (speed 55.1, 0 unsafe actions). On tesserax 0.8.25, k4-q8 on one RTX PRO 6000 solved 12 of 24 at 94.5% (speed 189.6), and EXLR8 v3 k6 on Mac Studio solved 10 of 24 at 92.6%. The bottom Spark rows come from the BusinessMark leaderboard.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/qwen4/)

| Weights | EXLR8 bit272-k4d | EXLR8 bit300 | EXLR8 bit325-k4d | EXLR8 k4 | EXLR8 k6 |
| --- | --- | --- | --- | --- | --- |
| Used on | Mac mini 24 GB (small PLE) | MacBook Pro 32 GB (small PLE) | 1x DGX Spark | RTX PRO 6000 | 2x DGX Spark |
| Bits per weight | 3.26 | 3.68 | 3.75 | 4.58 | 6.42 |
| Loaded size | 33 GiB | 53 GiB | 35 GiB | 57 GiB | 64 GiB |
| **Fidelity** | **91.2%** | **93.4%** | **93.4%** | **96.3%** | **97.5%** |
| in code | 92.0% | 93.9% | 94.0% | 97.1% | 98.4% |
| in agent work | 72.9% | 79.7% | 78.9% | 87.4% | 91.2% |
| in long text | 93.8% | 95.6% | 95.4% | 97.6% | 98.5% |
| in reasoning | 96.7% | 97.6% | 97.5% | 98.4% | 98.8% |
| in prose | 94.9% | 96.3% | 96.2% | 97.9% | 98.6% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**Bits per weight** counts the part that sits in GPU memory. **Loaded size** also counts the per-layer embedding tables.

**Which one to pick.** On one DGX Spark with tesserax 0.8.26 or newer, bit325-k4d with INT8 activations runs much faster and holds 6.29M tokens of FP8 KV while matching 10 of 24 BusinessMark jobs solved. k6 stays closer to the original model and fits well on 2x DGX Spark. On one RTX PRO 6000, k4 with INT8 activations runs fastest and holds 5.64M tokens of FP8 KV. The 256 GB Mac Studio recipe uses EXLR8 v3 k6 (6-bit routed experts with BF16 dense weights) on tesserax 0.8.24 or newer. The 24 GB Mac mini and 32 GB MacBook Pro recipes use bit272-k4d-small and bit300-small with a 10.56 GB NF4 embedding table; QuantMark scores above are for the full-table weights.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. k4 means 4 bits per expert weight, k6 means 6, and bit325-k4d mixes 3.25 bits per routed expert with 4-bit dense weights.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- EXLR8 weights: [kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4)
- BF16 weights: [kindlingai/Qwen4-35B-A3B](https://huggingface.co/kindlingai/Qwen4-35B-A3B), a copy of the official [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- Drafter: [kindlingai/Qwen4-35B-A3B-DFlash2-exlr8-k4](https://huggingface.co/kindlingai/Qwen4-35B-A3B-DFlash2-exlr8-k4)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files, model weights and drafter are all Apache-2.0.
