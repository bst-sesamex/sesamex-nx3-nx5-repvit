# RepViT · `repvit_m2_3-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `repvit_m2_3`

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
| Latency (median) | **9.952 ms** (rounds: 9.950, 9.952, 9.966 ms, 50 inferences per round) |
| Equivalent rate | **100.48 FPS** |
| Probe latency | 9.992 ms |
| NPU memory | 56.7 MiB (weights 25.2 MiB, internal 31.4 MiB, I/O 0.2 MiB) |
| Stability | 501 inferences in 5.00 s, 0 failures |
| Model UID | `0x46a41750` |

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

Directory `model/c1200/repvit_m2_3-c1200/`, compiled from [`conversion/configs/c1200/repvit_m2_3-c1200/classify.yaml`](../../../conversion/configs/c1200/repvit_m2_3-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m2_3.ModelGraph.bin` | 1,672 | `f62eaa8f8700ea595dc57aa77b27ce4b07d8f86462086a3663e2e56d47c7fca4` |
| `repvit_m2_3.ModelGraph.bin.txt` | 30,177 | `be620a838ba2c67d2ae708566b9c6f1169d1150ad9b5a31187b04619494fbd08` |
| `repvit_m2_3.meta` | 1,550 | `f0489fa48fc5742aa74d96363389d854e4c25476a51d81571b9763f47365909f` |
| `repvit_m2_3.sdag.bin` | 147,200 | `3f90bd586470d3824a96aea93dab31efad0a09d3040de87ade5fdd9465138e05` |
| `weights.bin` | 26,383,296 | `0d30dcbc88117c1e20425453605467e15401a86fc9ed2029d5140751563e6dc0` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 repvit_m2_3
sh tools/benchmark.sh repvit_m2_3 --chip c1200
```
