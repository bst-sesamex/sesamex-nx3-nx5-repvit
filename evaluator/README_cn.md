[English](./README.md) | 简体中文

# RepViT 评测说明

本文说明本仓库性能与精度数据的测试方法。

## 准备

- 板卡：NX-3000-D008-M 或 NX-5000-D016-M，已安装 libbsnnrt 0.13.0 与 PyBSNN。
- `model/<芯片>/` 下的模型包已通过 `sh tools/verify.sh --chip <芯片>` 校验。
- 精度评测：板端 Python 3 及 numpy、opencv-python；主机端 onnxruntime（FP32 参考）。

## NPU 推理基准

2026-12-18 · libbsnnrt 0.13.0 · 固件 master-v8.0.0 · 自动选核。

| 板卡 | 系统 | 内核 | bstnpu 驱动 |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。

先独立探测两次调用的平均时延。低于 15 ms、15 至不足 80 ms、80 至不足 300 ms、300 ms 及以上分别使用 50、20、8、3 次。单包折算速率由工具使用未舍入时延计算。多包使用各段报告中的毫秒值相加。稳定性测试另行连续运行至少 5 秒，按执行状态统计调用次数。数字链接指向逐包报告。本次测试不验证精度。

| 模型 | 包数 | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `repvit_m0_9` | 1 | 5.148 / 194.25 ([1](../benchmarks/a1000/repvit_m0_9-a1000/classify.md)) | 3.420 / 292.39 ([1](../benchmarks/c1200/repvit_m0_9-c1200/classify.md)) |
| `repvit_m1_0` | 1 | 5.732 / 174.47 ([1](../benchmarks/a1000/repvit_m1_0-a1000/classify.md)) | 4.012 / 249.26 ([1](../benchmarks/c1200/repvit_m1_0-c1200/classify.md)) |
| `repvit_m1_1` | 1 | 5.759 / 173.63 ([1](../benchmarks/a1000/repvit_m1_1-a1000/classify.md)) | 3.946 / 253.41 ([1](../benchmarks/c1200/repvit_m1_1-c1200/classify.md)) |
| `repvit_m1_5` | 1 | 9.473 / 105.56 ([1](../benchmarks/a1000/repvit_m1_5-a1000/classify.md)) | 6.646 / 150.48 ([1](../benchmarks/c1200/repvit_m1_5-c1200/classify.md)) |
| `repvit_m2_3` | 1 | 14.373 / 69.58 ([1](../benchmarks/a1000/repvit_m2_3-a1000/classify.md)) | 9.952 / 100.48 ([1](../benchmarks/c1200/repvit_m2_3-c1200/classify.md)) |

### 复测步骤

在目标板安装 g++（C++17）、libbsnnrt 和 libbsrpc 开发文件。从仓库根目录在 Bash 中执行，按板卡选择一个平台。

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
sh tools/verify.sh --chip "$CHIP" repvit_m0_9
sh tools/benchmark.sh repvit_m0_9 --chip "$CHIP"
```

## 精度

| 模型 | 评测集 | 指标 | FP32（ONNX Runtime） | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `repvit_m0_9` | ImageNet-1k val（100 张） | Top-1 / Top-5 (%) | 64.0 / 92.0 | 58.0 / 83.0 | 58.0 / 83.0 |
| `repvit_m1_0` | ImageNet-1k val（100 张） | Top-1 / Top-5 (%) | 70.0 / 93.0 | 53.0 / 79.0 | 53.0 / 79.0 |
| `repvit_m1_1` | ImageNet-1k val（100 张） | Top-1 / Top-5 (%) | 72.0 / 93.0 | 60.0 / 88.0 | 60.0 / 88.0 |
| `repvit_m1_5` | ImageNet-1k val（100 张） | Top-1 / Top-5 (%) | 72.0 / 95.0 | 70.0 / 86.0 | 70.0 / 86.0 |
| `repvit_m2_3` | ImageNet-1k val（100 张） | Top-1 / Top-5 (%) | 73.0 / 91.0 | 68.0 / 88.0 | 68.0 / 88.0 |

### 评测集

- ImageNet-1k：[imagenet_val100.txt](./imagenet_val100.txt) 列出的 100 张验证集图像（文件名与类别号）。将其放在同一目录，文件名保留 synset 前缀。

数据集不随本仓库提供，请从官方渠道按其许可获取。

### 使用方法

```bash
read -r -p "IMAGES directory: " IMAGES
python3 evaluator/eval_cls_imagenet.py --backend pybsnn --model model/c1200/repvit_m0_9-c1200 --images "$IMAGES" --classes runtime/common/imagenet_classes.txt --offset 0 --limit 0
```

在主机仓库根目录用相同数据运行以下 FP32 示例。

```bash
read -r -p "IMAGES directory: " IMAGES
python3 evaluator/eval_cls_imagenet.py --backend onnx --model conversion/assets/repvit_m0_9/repvit_m0_9.onnx --images "$IMAGES" --classes runtime/common/imagenet_classes.txt --offset 0 --limit 0
```

## 文件

- [`eval_cls_imagenet.py`](./eval_cls_imagenet.py)：ImageNet Top-1/Top-5 accuracy for the RepViT models (board INT8 or float ONNX on a PC)
