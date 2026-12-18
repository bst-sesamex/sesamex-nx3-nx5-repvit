# RepViT · `repvit_m1_1-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `repvit_m1_1`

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
| Latency (median) | **3.946 ms** (rounds: 3.949, 3.945, 3.946 ms, 50 inferences per round) |
| Equivalent rate | **253.41 FPS** |
| Probe latency | 3.946 ms |
| NPU memory | 19.8 MiB (weights 9.6 MiB, internal 10.1 MiB, I/O 0.2 MiB) |
| Stability | 1258 inferences in 5.00 s, 0 failures |
| Model UID | `0x80c851af` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 60.0 / 88.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 72.0 / 93.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/repvit_m1_1-c1200/`, compiled from [`conversion/configs/c1200/repvit_m1_1-c1200/classify.yaml`](../../../conversion/configs/c1200/repvit_m1_1-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m1_1.ModelGraph.bin` | 712 | `480753a7322c909bfeac2c0c8c147c50f08ef056d42ef0b60b48fd42ab86b7d6` |
| `repvit_m1_1.ModelGraph.bin.txt` | 12,529 | `69e102ab2d9d56829a84bce55607287d0631d5f655d78fbdc32a3f2f096e08e2` |
| `repvit_m1_1.meta` | 1,549 | `ee911e01f6a6119d0d05e791c27a07898b8834ee71829baa23c38fc571cdfb76` |
| `repvit_m1_1.sdag.bin` | 62,208 | `78c1ea3659010f1a90c0ac052f59e9575cbff040055a42409b4055f7dcb29738` |
| `weights.bin` | 10,017,536 | `b07cfce84b3d819eae25f8526bf8ae4bec36180bd2445e1b8f40b309424da938` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 repvit_m1_1
sh tools/benchmark.sh repvit_m1_1 --chip c1200
```
