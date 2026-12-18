# RepViT · `repvit_m1_0-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `repvit_m1_0`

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
| Latency (median) | **4.012 ms** (rounds: 4.012, 4.006, 4.018 ms, 50 inferences per round) |
| Equivalent rate | **249.26 FPS** |
| Probe latency | 4.017 ms |
| NPU memory | 18.5 MiB (weights 8.1 MiB, internal 10.2 MiB, I/O 0.2 MiB) |
| Stability | 1238 inferences in 5.00 s, 0 failures |
| Model UID | `0xe6ea9de5` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 53.0 / 79.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 70.0 / 93.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/repvit_m1_0-c1200/`, compiled from [`conversion/configs/c1200/repvit_m1_0-c1200/classify.yaml`](../../../conversion/configs/c1200/repvit_m1_0-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m1_0.ModelGraph.bin` | 776 | `d9d92a1fadc84e4c6e708cf1b134d8dec1428356473dddcc2985014da5f5404c` |
| `repvit_m1_0.ModelGraph.bin.txt` | 13,681 | `6b8bb793600261793888db436a20c8f257d3c76ddf1bd9e888319f6d58690d42` |
| `repvit_m1_0.meta` | 1,548 | `6c69cacd524888e6df1540dc1163d57fdf9a81ea02e5d9caf79e242e8df60b68` |
| `repvit_m1_0.sdag.bin` | 68,096 | `06c7159557ecc3c0404d007f0236600d9e334c734db96629b0b06d8621622513` |
| `weights.bin` | 8,454,912 | `98f49e71ff70cbc34a82571e0c1210d678701ca125d104fca0b3490d2ab07e3f` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 repvit_m1_0
sh tools/benchmark.sh repvit_m1_0 --chip c1200
```
