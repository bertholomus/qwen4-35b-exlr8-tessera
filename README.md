# Qwen4-35B-A3B recipes for Tessera

<!-- banner:start -->
![Qwen4-35B-A3B recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Qwen4-35B-A3B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [Qwen4-35B-A3B k6](#1x-dgx-spark-128-gb-qwen4-35b-a3b-k6) | **120.6** | **315.5** (8 sessions) | **4,103** (32K) | 1M | 4,194,304 fp8 |
| 1x DGX Spark, 128 GB | [Qwen4-35B-A3B BF16 (MXFP8)](#1x-dgx-spark-128-gb-qwen4-35b-a3b-bf16-mxfp8) | **117.2** | **248.1** (8 sessions) | **4,559** (32K) | 1M | 3,145,728 fp8 |
| 2x DGX Spark, 256 GB | [Qwen4-35B-A3B k6](#2x-dgx-spark-256-gb-qwen4-35b-a3b-k6) | **200.4** | **476.8** (8 sessions) | **7,049** (32K) | 1M | 6,291,456 fp8 |
| Mac Studio, 256 GB | [Qwen4-35B-A3B k4](#mac-studio-256-gb-qwen4-35b-a3b-k4) | **265.5** | **312.7** (8 sessions) | **4,163** (32K) | 1M | 2,097,152 bf16 |
| Mac Studio, 256 GB | [Qwen4-35B-A3B BF16](#mac-studio-256-gb-qwen4-35b-a3b-bf16) | **214.4** | **368.7** (8 sessions) | **4,957** (32K) | 1M | 2,097,152 bf16 |
| 1x RTX PRO 6000, 96 GB | [Qwen4-35B-A3B k6](#1x-rtx-pro-6000-96-gb-qwen4-35b-a3b-k6) | **430.9** | **955.0** (8 sessions) | **12,760** (32K) | 1M | 4,980,736 fp8 |
| 1x RTX PRO 6000, 96 GB | [Qwen4-35B-A3B BF16 (MXFP8)](#1x-rtx-pro-6000-96-gb-qwen4-35b-a3b-bf16-mxfp8) | **426.3** | **877.4** (8 sessions) | **18,669** (32K) | 1M | 4,194,304 fp8 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Keep them on a local SSD, because Qwen4 reads its embedding tables from disk while it answers. A network drive makes it much slower.

The first start also builds GPU code for your machine, and this can take a while. On two DGX Sparks that had never run the k6 recipe, the server was still not ready 30 minutes after the download. The next start took 5 minutes, because the finished code is kept in `~/.cache/tessera/kernels`.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: Qwen4-35B-A3B k6

[![Qwen4-35B-A3B k6 on 1x DGX Spark, 128 GB: 120.6 tok/s for one session, 315.5 tok/s in total for 8 sessions, 4,103 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#3643ede6c4ca7bdc1efcc68d98602017c5571936 serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 50 minutes: 660 requests finished with no errors, and at least 22.8 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x/)**

### 1x DGX Spark, 128 GB: Qwen4-35B-A3B BF16 (MXFP8)

[![Qwen4-35B-A3B BF16 (MXFP8) on 1x DGX Spark, 128 GB: 117.2 tok/s for one session, 248.1 tok/s in total for 8 sessions, 4,559 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x-bf16.svg)](dgx-spark-1x-bf16/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#42827621f3f24f4f5f50e9bc745daf7ac7e8ef2b serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 51 minutes: 667 requests finished with no errors, and at least 27.5 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x-bf16/)**

### 2x DGX Spark, 256 GB: Qwen4-35B-A3B k6

[![Qwen4-35B-A3B k6 on 2x DGX Spark, 256 GB: 200.4 tok/s for one session, 476.8 tok/s in total for 8 sessions, 7,049 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#194f519abf238264a020f6c40117d9737daafecf`.

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 46 minutes: 982 requests finished with no errors, and at least 47.4 GiB of memory stayed free on each Spark.

**[Recipe and full results](dgx-spark-2x/)**

### Mac Studio, 256 GB: Qwen4-35B-A3B k4

[![Qwen4-35B-A3B k4 on Mac Studio, 256 GB: 265.5 tok/s for one session, 312.7 tok/s in total for 8 sessions, 4,163 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#3d8a34ca7a3816e00a0bd679924c1ed5e16c9e7f serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 43 minutes: 591 requests finished with no errors, and at least 67% of memory stayed free.

**[Recipe and full results](mac-studio-256gb/)**

### Mac Studio, 256 GB: Qwen4-35B-A3B BF16

[![Qwen4-35B-A3B BF16 on Mac Studio, 256 GB: 214.4 tok/s for one session, 368.7 tok/s in total for 8 sessions, 4,957 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb-bf16.svg)](mac-studio-256gb-bf16/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#e3cf53920d6c96ae5ea72a3589b973f673392658 serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 44 minutes: 648 requests finished with no errors, and at least 49% of memory stayed free.

**[Recipe and full results](mac-studio-256gb-bf16/)**

### 1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B k6

[![Qwen4-35B-A3B k6 on 1x RTX PRO 6000, 96 GB: 430.9 tok/s for one session, 955.0 tok/s in total for 8 sessions, 12,760 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#e3cb675eceed9ae92bea52328016e1c820326567 serve
```

Tested: 2026-12-23 on an RTX PRO 6000 Server Edition with tesserax 0.8.20. 16 sessions ran for 43 minutes: 1,926 requests finished with no errors, and at least 4.0 GiB of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x/)**

### 1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B BF16 (MXFP8)

[![Qwen4-35B-A3B BF16 (MXFP8) on 1x RTX PRO 6000, 96 GB: 426.3 tok/s for one session, 877.4 tok/s in total for 8 sessions, 18,669 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x-bf16.svg)](rtx-pro-6000-1x-bf16/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#dc13a0a865116dc19fbefd881acdc8a0ba174a4c serve
```

Tested: 2026-12-23 on an RTX PRO 6000 Server Edition with tesserax 0.8.20. 16 sessions ran for 41 minutes: 2,575 requests finished with no errors, and at least 4.2 GiB of GPU memory stayed free.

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

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. Here k6 solved two jobs fewer than k4 and the original BF16 weights, but 24 jobs are too few to say which one is better. The k6 result is our own run with this repo's recipe. The other two come from the BusinessMark leaderboard.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/qwen4/)

| Weights | Used on | Bits per weight | Loaded size | Overall | Code | Agent work | Long text | Reasoning | Prose |
|---|---|---|---|---|---|---|---|---|---|
| **EXLR8 k4** | Mac Studio | 4.58 | 57 GiB | **96.3%** | 97.1% | 87.4% | 97.6% | 98.4% | 97.9% |
| **EXLR8 k6** | 1x and 2x DGX Spark, RTX PRO 6000 | 6.42 | 64 GiB | **97.5%** | 98.4% | 91.2% | 98.5% | 98.8% | 98.6% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**Bits per weight** counts the part that sits in GPU memory. **Loaded size** also counts the 38 GiB of per-layer embedding tables.

**Which one to pick.** k6 stays closer to the original model, most of all in agent work. It needs 7.5 GiB more than k4. The Mac Studio recipe uses k4 because tesserax 0.8.20 has no fast Mac kernel for the k6 experts: in our test, a prompt of 2,436 tokens took 69 seconds to read with k6 and 0.7 seconds with k4. The BF16 recipes load the original weights: at full BF16 on the Mac Studio, and converted to MXFP8 on the Spark and the RTX PRO 6000. QuantMark has no score for the MXFP8 version.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. k4 means 4 bits per expert weight, and k6 means 6.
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
