# RepViT · `repvit_m0_9-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `repvit_m0_9`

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
| Latency (median) | **5.148 ms** (rounds: 5.150, 5.148, 5.144 ms, 50 inferences per round) |
| Equivalent rate | **194.25 FPS** |
| Probe latency | 5.159 ms |
| NPU memory | 14.6 MiB (weights 6.2 MiB, internal 8.3 MiB, I/O 0.2 MiB) |
| Stability | 963 inferences in 5.00 s, 0 failures |
| Model UID | `0xa54a8d68` |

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

Directory `model/a1000/repvit_m0_9-a1000/`, compiled from [`conversion/configs/a1000/repvit_m0_9-a1000/classify.yaml`](../../../conversion/configs/a1000/repvit_m0_9-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m0_9.ModelGraph.bin` | 776 | `d9d92a1fadc84e4c6e708cf1b134d8dec1428356473dddcc2985014da5f5404c` |
| `repvit_m0_9.ModelGraph.bin.txt` | 13,681 | `6b8bb793600261793888db436a20c8f257d3c76ddf1bd9e888319f6d58690d42` |
| `repvit_m0_9.meta` | 1,549 | `51a2e71b52d0998db936d0664e5c186a5aa0f4a1531a620784da56aff590af9c` |
| `repvit_m0_9.sdag.bin` | 67,584 | `c7a5c57987086816e32772e96d320db4cf96e9a2782acb961b0a209f6e5d2e40` |
| `weights.bin` | 6,452,864 | `956866b8a1f937867070d49b2eddf2cb1e0cab0e405ee5951ff70a843a4dd973` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 repvit_m0_9
sh tools/benchmark.sh repvit_m0_9 --chip a1000
```
