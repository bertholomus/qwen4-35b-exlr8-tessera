# Qwen4-35B-A3B k6 on two DGX Sparks

Runs Qwen4-35B-A3B EXLR8 v2 k6 split across two DGX Sparks, with the DFlash2 speculative drafter. Up to 16 sessions share 6,291,456 tokens of FP8 KV, and each can use up to 1M tokens of context. It reads pictures too.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast network ports (ConnectX), about 80 GB of free disk on each, and tesserax 0.8.20 or newer on both.

Each Spark runs its own tesserax process. From a clone of this repo on both Sparks, pre-fetch the 70 GB of weights before starting `serve`:

```bash
# On both Sparks
tesserax --recipe ./dgx-spark-2x fetch
```

Replace `<spark1-ip>` and `<spark2-ip>` with the addresses of the fast network ports, then start both ranks:

```bash
# On the second Spark
tesserax --recipe ./dgx-spark-2x serve \
  --rank 1 --peers <spark1-ip>:19055,<spark2-ip>:19055 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-2x serve \
  --rank 0 --peers <spark1-ip>:19055,<spark2-ip>:19055 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --port 8000
```

Multi-rank `serve` pauses at `sync peers` right after fetching small weight headers until both Sparks join. Pre-fetching first keeps one Spark from timing out while the other downloads.

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme). The first start downloads about 70 GB on each Spark. It then builds GPU code, which took more than 30 minutes on Sparks that had never run this recipe. Later starts take about 5 minutes. Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

## Measured speed

Measured on 2x DGX Spark with this recipe (tesserax 0.8.20, 2026-12-23). One-session numbers are the median of 5 runs.

| Test | Result |
|---|---|
| One session, code | 200.4 tok/s |
| One session, prose | 110.6 tok/s |
| One session, structured output | 304.4 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 172.2 / 242.0 / 307.7 / 476.8 tok/s |
| Reading an 8K / 32K / 128K prompt | 6,824 / 7,049 / 6,702 tok/s |

## Load test

16 sessions ran at once for 46 minutes on tesserax 0.8.20 with short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- 982 requests finished with no errors, after reading 39.9 million prompt tokens.
- The lowest free memory was 47.4 GiB on the first Spark and 49.5 GiB on the second. It stayed about 2 GiB above that for most of the test, then fell while the last prompts of about 200K tokens finished.
- The longest wait for an answer was about 43 minutes. Five of the longest prompts waited more than 30 minutes while all 16 sessions were busy.
- All 59 picture tests passed.
- The model found the right item in a long list 294 times out of 322. Most misses in our one-Spark tests came from lists of about 200K tokens. See [the one-Spark page](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-1x#lookups-in-very-long-prompts).
