# Qwen4-35B-A3B recipes for Tessera

Recipes by Bertholomus AI for running Qwen4-35B-A3B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
| Hardware | Recipe | KV tokens | Sessions | Needs tesserax |
|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [Qwen4-35B-A3B k4](dgx-spark-1x/) | 4,194,304 fp8 | 16 | 0.8.20 or newer |
| 1x DGX Spark, 128 GB | [Qwen4-35B-A3B BF16 (MXFP8)](dgx-spark-1x-bf16/) | 3,145,728 fp8 | 16 | 0.8.20 or newer |
| 2x DGX Spark, 256 GB | [Qwen4-35B-A3B k4](dgx-spark-2x/) | 6,291,456 fp8 | 16 | 0.8.20 or newer |
| Mac Studio, 256 GB | [Qwen4-35B-A3B k4](mac-studio-256gb/) | 2,097,152 bf16 | 8 | 0.8.20 or newer |
| Mac Studio, 256 GB | [Qwen4-35B-A3B BF16](mac-studio-256gb-bf16/) | 2,097,152 bf16 | 8 | 0.8.20 or newer |
| 1x RTX PRO 6000, 96 GB | [Qwen4-35B-A3B k6](rtx-pro-6000-1x/) | 4,980,736 fp8 | 16 | 0.8.20 or newer |
| 1x RTX PRO 6000, 96 GB | [Qwen4-35B-A3B BF16 (MXFP8)](rtx-pro-6000-1x-bf16/) | 4,194,304 fp8 | 16 | 0.8.20 or newer |

**1x DGX Spark, 128 GB: Qwen4-35B-A3B k4**

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#9406b287e2f89a9b269bd9f7b96aa6ca61376432 serve
```

Tested: 2026-12-22 with tesserax 0.8.19, then a short check on 0.8.20. 16 sessions ran for 50 minutes: 629 requests finished with no errors, and at least 31.4 GiB of memory stayed free.

**1x DGX Spark, 128 GB: Qwen4-35B-A3B BF16 (MXFP8)**

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#f3ef82747928f90013f317ee95a630b0cc87c4fe serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 51 minutes: 667 requests finished with no errors, and at least 27.5 GiB of memory stayed free.

**2x DGX Spark, 256 GB: Qwen4-35B-A3B k4**

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md) for the commands. The recipe is `git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#fb7e69ccbe44bb17721f9a52e1976d9c65d7265a`.

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 46 minutes: 1,044 requests finished with no errors, and at least 51 GiB of memory stayed free on each Spark.

**Mac Studio, 256 GB: Qwen4-35B-A3B k4**

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#068c2ddde024bf86ad8f8c25c0f276481b16f7ea serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 43 minutes: 591 requests finished with no errors, and at least 67% of memory stayed free.

**Mac Studio, 256 GB: Qwen4-35B-A3B BF16**

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#da509bf450dc862a9a97999f773b66318772b2b9 serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 44 minutes: 648 requests finished with no errors, and at least 49% of memory stayed free.

**1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B k6**

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#d3aec2375ccbfbfa2a821c26df12fb7fda05a6d6 serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 43 minutes: 1,926 requests finished with no errors, and at least 4.0 GiB of GPU memory stayed free.

**1x RTX PRO 6000, 96 GB: Qwen4-35B-A3B BF16 (MXFP8)**

```bash
tesserax --recipe git+https://github.com/bertholomus/qwen4-35b-exlr8-tessera#afcae81d3d8a2392447214f3f72fdcd8c84b04bb serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 41 minutes: 2,575 requests finished with no errors, and at least 4.2 GiB of GPU memory stayed free.
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## More

- EXLR8 weights: [kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4)
- BF16 weights: [kindlingai/Qwen4-35B-A3B](https://huggingface.co/kindlingai/Qwen4-35B-A3B), a copy of the official [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- Drafter: [kindlingai/Qwen4-35B-A3B-DFlash2-exlr8-k4](https://huggingface.co/kindlingai/Qwen4-35B-A3B-DFlash2-exlr8-k4)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights and drafter: Apache-2.0
