# RepViT · `repvit_m1_1-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `repvit_m1_1`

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
| Latency (median) | **5.759 ms** (rounds: 5.764, 5.759, 5.759 ms, 50 inferences per round) |
| Equivalent rate | **173.63 FPS** |
| Probe latency | 5.790 ms |
| NPU memory | 19.8 MiB (weights 9.5 MiB, internal 10.1 MiB, I/O 0.2 MiB) |
| Stability | 862 inferences in 5.00 s, 0 failures |
| Model UID | `0x93c32ad5` |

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

Directory `model/a1000/repvit_m1_1-a1000/`, compiled from [`conversion/configs/a1000/repvit_m1_1-a1000/classify.yaml`](../../../conversion/configs/a1000/repvit_m1_1-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `repvit_m1_1.ModelGraph.bin` | 712 | `480753a7322c909bfeac2c0c8c147c50f08ef056d42ef0b60b48fd42ab86b7d6` |
| `repvit_m1_1.ModelGraph.bin.txt` | 12,529 | `69e102ab2d9d56829a84bce55607287d0631d5f655d78fbdc32a3f2f096e08e2` |
| `repvit_m1_1.meta` | 1,551 | `58e8cef9047d494cbf9ec080f14d3e5b73fc34663b5e4fb4d1dd1bb7a7f39358` |
| `repvit_m1_1.sdag.bin` | 61,952 | `26392819695b515374dc3da6e172e4d408049448fd2e289ad856aa8f928ebecc` |
| `weights.bin` | 10,011,200 | `569e14c22d696bdbeaab506c2c5b0873e5c0b9219102c37010a82c0a733e817c` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 repvit_m1_1
sh tools/benchmark.sh repvit_m1_1 --chip a1000
```
