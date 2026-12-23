# Qwen4-35B-A3B recipes for Tessera

Recipes by Bertholomus AI for running Qwen4-35B-A3B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [Qwen4-35B-A3B k4](#1x-dgx-spark-128-gb-qwen4-35b-a3b-k4) | **147.6** | **386.2** (8 sessions) | **3,625** (32K) | 1M | 4,194,304 fp8 |
| 2x DGX Spark, 256 GB | [Qwen4-35B-A3B k4](#2x-dgx-spark-256-gb-qwen4-35b-a3b-k4) | **226.4** | **571.8** (8 sessions) | **7,646** (32K) | 1M | 6,291,456 fp8 |
| Mac Studio, 256 GB | [Qwen4-35B-A3B k4](#mac-studio-256-gb-qwen4-35b-a3b-k4) | **265.5** | **312.7** (8 sessions) | **4,163** (32K) | 1M | 2,097,152 bf16 |
| 1x RTX PRO 6000, 96 GB | [Qwen4-35B-A3B k6](#1x-rtx-pro-6000-96-gb-qwen4-35b-a3b-k6) | **430.9** | **955.0** (8 sessions) | **12,760** (32K) | 1M | 4,980,736 fp8 |
| 1x DGX Spark, 128 GB | [Qwen4-35B-A3B BF16 (MXFP8)](#1x-dgx-spark-128-gb-qwen4-35b-a3b-bf16-mxfp8) | – | – | – | 1M | 3,145,728 fp8 |
| Mac Studio, 256 GB | [Qwen4-35B-A3B BF16](#mac-studio-256-gb-qwen4-35b-a3b-bf16) | – | – | – | 1M | 2,097,152 bf16 |
| 1x RTX PRO 6000, 96 GB | [Qwen4-35B-A3B BF16 (MXFP8)](#1x-rtx-pro-6000-96-gb-qwen4-35b-a3b-bf16-mxfp8) | – | – | – | 1M | 4,194,304 fp8 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card. A dash means not measured yet.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware below. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: Qwen4-35B-A3B k4

[![Qwen4-35B-A3B k4 on 1x DGX Spark, 128 GB: 147.6 tok/s for one session, 386.2 tok/s in total for 8 sessions, 3,625 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#9406b287e2f89a9b269bd9f7b96aa6ca61376432 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-22 with tesserax 0.8.19, then a short check on 0.8.20. 16 sessions ran for 50 minutes: 629 requests finished with no errors, and at least 31.4 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x/)**

### 2x DGX Spark, 256 GB: Qwen4-35B-A3B k4

[![Qwen4-35B-A3B k4 on 2x DGX Spark, 256 GB: 226.4 tok/s for one session, 571.8 tok/s in total for 8 sessions, 7,646 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#fb7e69ccbe44bb17721f9a52e1976d9c65d7265a`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 46 minutes: 1,044 requests finished with no errors, and at least 51 GiB of memory stayed free on each Spark.

**[Recipe and full results](dgx-spark-2x/)**

### Mac Studio, 256 GB: Qwen4-35B-A3B k4

[![Qwen4-35B-A3B k4 on Mac Studio, 256 GB: 265.5 tok/s for one session, 312.7 tok/s in total for 8 sessions, 4,163 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#3d8a34ca7a3816e00a0bd679924c1ed5e16c9e7f serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 43 minutes: 591 requests finished with no errors, and at least 67% of memory stayed free.

**[Recipe and full results](mac-studio-256gb/)**

### 1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B k6

[![Qwen4-35B-A3B k6 on 1x RTX PRO 6000, 96 GB: 430.9 tok/s for one session, 955.0 tok/s in total for 8 sessions, 12,760 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#e3cb675eceed9ae92bea52328016e1c820326567 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an RTX PRO 6000 Server Edition with tesserax 0.8.20. 16 sessions ran for 43 minutes: 1,926 requests finished with no errors, and at least 4.0 GiB of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x/)**

### 1x DGX Spark, 128 GB: Qwen4-35B-A3B BF16 (MXFP8)

Speed is not measured on this setup yet.

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#f3ef82747928f90013f317ee95a630b0cc87c4fe serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 51 minutes: 667 requests finished with no errors, and at least 27.5 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x-bf16/)**

### Mac Studio, 256 GB: Qwen4-35B-A3B BF16

Speed is not measured on this setup yet.

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#da509bf450dc862a9a97999f773b66318772b2b9 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 44 minutes: 648 requests finished with no errors, and at least 49% of memory stayed free.

**[Recipe and full results](mac-studio-256gb-bf16/)**

### 1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B BF16 (MXFP8)

Speed is not measured on this setup yet.

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#28d0c2be6f5a4b2fdd4006deae4e21daebc88796 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an RTX PRO 6000 Server Edition with tesserax 0.8.20. 16 sessions ran for 41 minutes: 2,575 requests finished with no errors, and at least 4.2 GiB of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x-bf16/)**
<!-- recipes:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- The engine: [kindlingai/tessera](https://github.com/kindlingai/tessera)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- EXLR8 weights: [kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4)
- BF16 weights: [kindlingai/Qwen4-35B-A3B](https://huggingface.co/kindlingai/Qwen4-35B-A3B), a copy of the official [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- Drafter: [kindlingai/Qwen4-35B-A3B-DFlash2-exlr8-k4](https://huggingface.co/kindlingai/Qwen4-35B-A3B-DFlash2-exlr8-k4)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights and drafter: Apache-2.0
