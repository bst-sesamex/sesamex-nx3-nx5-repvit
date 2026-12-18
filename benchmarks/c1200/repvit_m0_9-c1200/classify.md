# RepViT · `repvit_m0_9-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `repvit_m0_9`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **3.420 ms** (rounds: 3.429, 3.420, 3.418 ms, 50 inferences per round) |
| Equivalent rate | **292.39 FPS** |
| Probe latency | 3.440 ms |
| NPU memory | 15.5 MiB (weights 6.2 MiB, internal 9.1 MiB, I/O 0.2 MiB) |
| Stability | 1450 inferences in 5.00 s, 0 failures |
| Model UID | `0x9ec25aad` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 58.0 / 83.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 64.0 / 92.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/repvit_m0_9-c1200/`, compiled from [`conversion/configs/c1200/repvit_m0_9-c1200/classify.yaml`](../../../conversion/configs/c1200/repvit_m0_9-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m0_9.ModelGraph.bin` | 776 | `d9d92a1fadc84e4c6e708cf1b134d8dec1428356473dddcc2985014da5f5404c` |
| `repvit_m0_9.ModelGraph.bin.txt` | 13,681 | `6b8bb793600261793888db436a20c8f257d3c76ddf1bd9e888319f6d58690d42` |
| `repvit_m0_9.meta` | 1,547 | `50af9b02722d631d5b4b29b02d9d3e45c81189820e6366421d4ef1e15454b658` |
| `repvit_m0_9.sdag.bin` | 67,840 | `ec062a4bd57bd0b49be44b3092140b99ddbfb2e1a5c9ad068c27cf155ed9e831` |
| `weights.bin` | 6,459,776 | `1ae5b9d21996c797809f50fd19b42c7a411331e106fdd5a03c043503b975bd1f` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 repvit_m0_9
sh tools/benchmark.sh repvit_m0_9 --chip c1200
```
