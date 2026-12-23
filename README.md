# Qwen4-35B-A3B k4 on two DGX Sparks

Runs Qwen4-35B-A3B EXLR8 v2 k4 split across two DGX Sparks with 6,291,456 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast network ports (ConnectX), about 70 GB of free disk on each, and tesserax 0.8.20 or newer on both.

Each Spark runs its own tesserax process. Replace `<spark1-ip>` and `<spark2-ip>` with the addresses of the fast network ports. From a clone of this repo on both, start:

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

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/qwen4-35b-exlr8-tessera#readme). The first start downloads about 62 GB on each Spark. Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

## Measured speed

Measured on 2x DGX Spark with this recipe (tesserax 0.8.20, 2026-12-23).

| Test | Result |
|---|---|
| One session, code | 226.4 tok/s |
| One session, prose | 111.2 tok/s |
| One session, structured output | 330.6 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 186.0 / 254.6 / 390.7 / 571.8 tok/s |
| Reading an 8K / 32K / 128K prompt | 7,331 / 7,646 / 7,201 tok/s |

## Load test

16 sessions ran at once for 46 minutes on tesserax 0.8.20 with short, 8K, 32K and 128K prompts (up to 210K tokens) and pictures.

- 1,044 requests finished with no errors, after reading 43.9 million prompt tokens.
- The lowest free memory was 51 GiB on the first Spark and 53 GiB on the second, and it did not keep falling.
- The longest wait for an answer was about 43 minutes. Six of the longest prompts waited more than 30 minutes while all 16 sessions were busy.
- All 58 picture tests passed.
- The model found the right item in a long list 310 times out of 343. On one Spark, most misses came from lists of about 200K tokens. See [the one-Spark page](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-1x#lookups-in-very-long-prompts).
