# RepViT · `repvit_m2_3-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `repvit_m2_3`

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
| Latency (median) | **14.373 ms** (rounds: 14.374, 14.369, 14.373 ms, 50 inferences per round) |
| Equivalent rate | **69.58 FPS** |
| Probe latency | 14.360 ms |
| NPU memory | 53.5 MiB (weights 25.1 MiB, internal 28.2 MiB, I/O 0.2 MiB) |
| Stability | 347 inferences in 5.00 s, 0 failures |
| Model UID | `0x93c958fa` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 68.0 / 88.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 73.0 / 91.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/repvit_m2_3-a1000/`, compiled from [`conversion/configs/a1000/repvit_m2_3-a1000/classify.yaml`](../../../conversion/configs/a1000/repvit_m2_3-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m2_3.ModelGraph.bin` | 1,672 | `f62eaa8f8700ea595dc57aa77b27ce4b07d8f86462086a3663e2e56d47c7fca4` |
| `repvit_m2_3.ModelGraph.bin.txt` | 30,177 | `be620a838ba2c67d2ae708566b9c6f1169d1150ad9b5a31187b04619494fbd08` |
| `repvit_m2_3.meta` | 1,552 | `f274d215cb35f6f82e57964ba5d00af13e520605f1d65ab4370a5321c9c10fbf` |
| `repvit_m2_3.sdag.bin` | 147,200 | `ba662324c73850f0d49efce35f4449aba7980090ba4d3ad031b45dcd19378b20` |
| `weights.bin` | 26,368,320 | `cb6149158e7928582a3eb5e8dcccefccc0cfbf250470b24dac161c74167f6894` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 repvit_m2_3
sh tools/benchmark.sh repvit_m2_3 --chip a1000
```
