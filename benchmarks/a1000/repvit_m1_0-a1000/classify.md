# RepViT · `repvit_m1_0-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `repvit_m1_0`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **5.732 ms** (rounds: 5.731, 5.732, 5.733 ms, 50 inferences per round) |
| Equivalent rate | **174.47 FPS** |
| Probe latency | 5.732 ms |
| NPU memory | 17.7 MiB (weights 8.1 MiB, internal 9.5 MiB, I/O 0.2 MiB) |
| Stability | 865 inferences in 5.00 s, 0 failures |
| Model UID | `0x71d395c1` |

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

Directory `model/a1000/repvit_m1_0-a1000/`, compiled from [`conversion/configs/a1000/repvit_m1_0-a1000/classify.yaml`](../../../conversion/configs/a1000/repvit_m1_0-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m1_0.ModelGraph.bin` | 776 | `d9d92a1fadc84e4c6e708cf1b134d8dec1428356473dddcc2985014da5f5404c` |
| `repvit_m1_0.ModelGraph.bin.txt` | 13,681 | `6b8bb793600261793888db436a20c8f257d3c76ddf1bd9e888319f6d58690d42` |
| `repvit_m1_0.meta` | 1,549 | `912cae090171704e5b2731df4c36a7d157e4004f283c7edf418e4f2671fad031` |
| `repvit_m1_0.sdag.bin` | 67,840 | `adfdf0f59b71a4f29066c747d344b51578c058e8b1d5f9c8c7f2463e32c3a33a` |
| `weights.bin` | 8,448,000 | `fce7556d54d441a4ea37c58730a355ab9abff55a19e94e36fa73c5f00ab210a8` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 repvit_m1_0
sh tools/benchmark.sh repvit_m1_0 --chip a1000
```
