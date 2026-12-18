# RepViT · `repvit_m1_5-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `repvit_m1_5`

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
| Latency (median) | **9.473 ms** (rounds: 9.473, 9.468, 9.475 ms, 50 inferences per round) |
| Equivalent rate | **105.56 FPS** |
| Probe latency | 9.500 ms |
| NPU memory | 33.1 MiB (weights 16.1 MiB, internal 16.9 MiB, I/O 0.2 MiB) |
| Stability | 526 inferences in 5.01 s, 0 failures |
| Model UID | `0x3cf7a908` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 70.0 / 86.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 72.0 / 95.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/repvit_m1_5-a1000/`, compiled from [`conversion/configs/a1000/repvit_m1_5-a1000/classify.yaml`](../../../conversion/configs/a1000/repvit_m1_5-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m1_5.ModelGraph.bin` | 1,272 | `720d8653d892b95cdc103253a5b6901fcea643021f6b2a5ac27aeb21b209a73a` |
| `repvit_m1_5.ModelGraph.bin.txt` | 22,797 | `45b9e402e3bba733d78699aa823d24f9fd9e88851ca943e4e9b037a14e1ada43` |
| `repvit_m1_5.meta` | 1,552 | `f0ea731b58352e9142d8202075b828177c41bed941589b7c8f8e20c9edb316b7` |
| `repvit_m1_5.sdag.bin` | 111,360 | `7b6e3f188a8b98e72a481b0069ad1c23f68e25c69014216722297b73bd32d80c` |
| `weights.bin` | 16,891,008 | `22df3b3d6d3133f4872a651155235e5302bba55a78dc4f8a04c34f4f85d8aaca` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 repvit_m1_5
sh tools/benchmark.sh repvit_m1_5 --chip a1000
```
