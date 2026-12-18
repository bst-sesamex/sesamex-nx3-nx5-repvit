# RepViT · `repvit_m1_5-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `repvit_m1_5`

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
| Latency (median) | **6.646 ms** (rounds: 6.644, 6.646, 6.648 ms, 50 inferences per round) |
| Equivalent rate | **150.48 FPS** |
| Probe latency | 6.723 ms |
| NPU memory | 33.1 MiB (weights 16.1 MiB, internal 16.9 MiB, I/O 0.2 MiB) |
| Stability | 749 inferences in 5.00 s, 0 failures |
| Model UID | `0xe4b57d4d` |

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

Directory `model/c1200/repvit_m1_5-c1200/`, compiled from [`conversion/configs/c1200/repvit_m1_5-c1200/classify.yaml`](../../../conversion/configs/c1200/repvit_m1_5-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m1_5.ModelGraph.bin` | 1,272 | `720d8653d892b95cdc103253a5b6901fcea643021f6b2a5ac27aeb21b209a73a` |
| `repvit_m1_5.ModelGraph.bin.txt` | 22,797 | `45b9e402e3bba733d78699aa823d24f9fd9e88851ca943e4e9b037a14e1ada43` |
| `repvit_m1_5.meta` | 1,550 | `76f36efacc1e8a256a4a2006251e5317930275c56ac381e9006221e3e9d6cd40` |
| `repvit_m1_5.sdag.bin` | 111,616 | `50a38737a0d24a6866499dc0659168f79c6760a5dbf2ba0bb2a6a402c5cf77ff` |
| `weights.bin` | 16,902,336 | `0ce491170cbe2bf8a067a6d3a490ce92698c0cc6f76e782ce5f7b3f9dbff5cb1` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 repvit_m1_5
sh tools/benchmark.sh repvit_m1_5 --chip c1200
```
