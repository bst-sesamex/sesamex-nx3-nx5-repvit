English | [简体中文](./README_cn.md)

# RepViT

Supported platforms: **NX-3000-D008-M** and **NX-5000-D016-M**.

ImageNet-1k image classification with RepViT (M0.9, M1.0, M1.1, M1.5, M2.3). The models are compiled with BSTNNX 8.3.1 for both platforms. This repository provides the compiled packages, Python and C++ samples, conversion configs and test reports.

## Overview

- **Task**: Image classification
- **Paper**: https://arxiv.org/abs/2307.09283
- **Upstream**: [THU-MIG/RepViT](https://github.com/THU-MIG/RepViT), [timm](https://github.com/huggingface/pytorch-image-models)
- **Toolchain**: BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **Board runtime**: libbsnnrt 0.13.0
Training code is not part of this repository.

### Deployment notes

- Input: short side resized to 224, center crop 224x224, BGR planar uint8. The NPU input stage converts BGR to RGB and applies the ImageNet normalization, so the runtime does no color conversion.
- Output: 1000 INT8 logits; softmax and Top-K run on the CPU.

### Upstream pretrained weights

- Official RepViT checkpoints via `timm` / HuggingFace (`repvit_m0_9`, `repvit_m1_0`, `repvit_m1_1`, `repvit_m1_5`, `repvit_m2_3`): https://huggingface.co/timm (upstream: https://github.com/THU-MIG/RepViT/releases)

## Supported models

| Model | Task | Input | Parts | NX-3000-D008-M (FPS) | NX-5000-D016-M (FPS) |
|-|-|-|-:|-:|-:|
| `repvit_m0_9` | Image classification | 1x3x224x224 | 1 | [194.25](benchmarks/a1000/repvit_m0_9-a1000/classify.md) | [292.39](benchmarks/c1200/repvit_m0_9-c1200/classify.md) |
| `repvit_m1_0` | Image classification | 1x3x224x224 | 1 | [174.47](benchmarks/a1000/repvit_m1_0-a1000/classify.md) | [249.26](benchmarks/c1200/repvit_m1_0-c1200/classify.md) |
| `repvit_m1_1` | Image classification | 1x3x224x224 | 1 | [173.63](benchmarks/a1000/repvit_m1_1-a1000/classify.md) | [253.41](benchmarks/c1200/repvit_m1_1-c1200/classify.md) |
| `repvit_m1_5` | Image classification | 1x3x224x224 | 1 | [105.56](benchmarks/a1000/repvit_m1_5-a1000/classify.md) | [150.48](benchmarks/c1200/repvit_m1_5-c1200/classify.md) |
| `repvit_m2_3` | Image classification | 1x3x224x224 | 1 | [69.58](benchmarks/a1000/repvit_m2_3-a1000/classify.md) | [100.48](benchmarks/c1200/repvit_m2_3-c1200/classify.md) |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. Single-package rates use the unrounded latency. Split-model sums use the displayed millisecond values. Stability is measured separately. [Method](./evaluator/README.md)

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `repvit_m0_9` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 64.0 / 92.0 | 58.0 / 83.0 | 58.0 / 83.0 |
| `repvit_m1_0` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 70.0 / 93.0 | 53.0 / 79.0 | 53.0 / 79.0 |
| `repvit_m1_1` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 72.0 / 93.0 | 60.0 / 88.0 | 60.0 / 88.0 |
| `repvit_m1_5` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 72.0 / 95.0 | 70.0 / 86.0 | 70.0 / 86.0 |
| `repvit_m2_3` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 73.0 / 91.0 | 68.0 / 88.0 | 68.0 / 88.0 |

INT8 results are measured on the boards; the FP32 reference runs the float ONNX model in ONNX Runtime on the same images. Where the dataset column names a subset, the figures compare INT8 with FP32 and are not comparable with full-set results published upstream. Image lists and commands are in [evaluator/README.md](./evaluator/README.md).

## Model packages

| Platform | Model | Package directories (execution order) | Size | Config | Report |
|-|-|-|-:|-|-|
| NX-3000-D008-M | `repvit_m0_9` | `repvit_m0_9-a1000` | 6.2 MiB | [1](conversion/configs/a1000/repvit_m0_9-a1000/classify.yaml) | [1](benchmarks/a1000/repvit_m0_9-a1000/classify.md) |
| NX-5000-D016-M | `repvit_m0_9` | `repvit_m0_9-c1200` | 6.2 MiB | [1](conversion/configs/c1200/repvit_m0_9-c1200/classify.yaml) | [1](benchmarks/c1200/repvit_m0_9-c1200/classify.md) |
| NX-3000-D008-M | `repvit_m1_0` | `repvit_m1_0-a1000` | 8.1 MiB | [1](conversion/configs/a1000/repvit_m1_0-a1000/classify.yaml) | [1](benchmarks/a1000/repvit_m1_0-a1000/classify.md) |
| NX-5000-D016-M | `repvit_m1_0` | `repvit_m1_0-c1200` | 8.1 MiB | [1](conversion/configs/c1200/repvit_m1_0-c1200/classify.yaml) | [1](benchmarks/c1200/repvit_m1_0-c1200/classify.md) |
| NX-3000-D008-M | `repvit_m1_1` | `repvit_m1_1-a1000` | 9.6 MiB | [1](conversion/configs/a1000/repvit_m1_1-a1000/classify.yaml) | [1](benchmarks/a1000/repvit_m1_1-a1000/classify.md) |
| NX-5000-D016-M | `repvit_m1_1` | `repvit_m1_1-c1200` | 9.6 MiB | [1](conversion/configs/c1200/repvit_m1_1-c1200/classify.yaml) | [1](benchmarks/c1200/repvit_m1_1-c1200/classify.md) |
| NX-3000-D008-M | `repvit_m1_5` | `repvit_m1_5-a1000` | 16.2 MiB | [1](conversion/configs/a1000/repvit_m1_5-a1000/classify.yaml) | [1](benchmarks/a1000/repvit_m1_5-a1000/classify.md) |
| NX-5000-D016-M | `repvit_m1_5` | `repvit_m1_5-c1200` | 16.3 MiB | [1](conversion/configs/c1200/repvit_m1_5-c1200/classify.yaml) | [1](benchmarks/c1200/repvit_m1_5-c1200/classify.md) |
| NX-3000-D008-M | `repvit_m2_3` | `repvit_m2_3-a1000` | 25.3 MiB | [1](conversion/configs/a1000/repvit_m2_3-a1000/classify.yaml) | [1](benchmarks/a1000/repvit_m2_3-a1000/classify.md) |
| NX-5000-D016-M | `repvit_m2_3` | `repvit_m2_3-c1200` | 25.3 MiB | [1](conversion/configs/c1200/repvit_m2_3-c1200/classify.yaml) | [1](benchmarks/c1200/repvit_m2_3-c1200/classify.md) |

The model packages are stored in this repository under `model/<chip>/<package>/` and can be used on the board right after cloning. Run `sh tools/verify.sh --chip <chip> <model>` to check every file against the SHA256 in `manifest.yaml`.

## Layout

```text
.
├── README.md / README_cn.md
├── LICENSE                                # MIT
├── manifest.yaml                          # model index and per-file SHA256
├── model/<chip>/<package>/                # compiled model packages
├── conversion/                            # export scripts and compile configs
├── benchmarks/<chip>/<package>/<task>.md  # per-package test report
├── runtime/{common,cpp,python}/           # Python and C++ samples, shared headers
├── evaluator/                             # benchmark and accuracy instructions
├── test_data/                             # sample inputs and reference outputs
├── tools/                                 # zoo.py, verify / run / benchmark scripts, bsnn_bench
```

## Quick start

Requirements on the board: libbsnnrt 0.13.0 with PyBSNN, Python 3 with numpy, opencv-python and PyYAML, and g++ / CMake for the C++ sample.

Check the board installation with `python3 -c "import pybsnn"`. To install PyBSNN, obtain a wheel matching the board image, Python ABI and libbsnnrt from the corresponding SDK release. Copy it to the board. The repository does not include a wheel.

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

```bash
# On the board, from the repository root (use --chip a1000 on NX-3000-D008-M)
python3 tools/zoo.py list
sh tools/verify.sh --chip c1200 repvit_m0_9
sh tools/run.sh repvit_m0_9 --chip c1200
sh tools/benchmark.sh repvit_m0_9 --chip c1200

# Python sample (PyBSNN)
(cd runtime/python && python3 pybsnn_demo.py)

# C++ sample (native build on the board)
sh tools/build.sh
(cd runtime/cpp && bash run_demo.sh)
```

To compile the models yourself, see [conversion/README.md](./conversion/README.md).

## License

The code and documentation in this repository are licensed under the MIT License, see [LICENSE](./LICENSE).

The models are derived from the third-party projects and datasets below. Use and redistribution of the compiled models must also follow their licenses:

| Component | Source | License |
|-|-|-|
| Model code and weights | [THU-MIG/RepViT](https://github.com/THU-MIG/RepViT) | Apache-2.0 |
| Training data | [ImageNet-1k (non-commercial research use)](https://image-net.org/download) | Non-commercial research |
