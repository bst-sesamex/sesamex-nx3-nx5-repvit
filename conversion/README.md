English | [简体中文](./README_cn.md)

# RepViT model conversion

The packages under `model/` are compiled from the configs in `configs/` with the BSTNNX 8.3.1 toolchain (`bstnnx_run`, compiler version `8.3.1-de1720ad`). Training code is not part of this repository.

## Upstream pretrained weights

- Official RepViT checkpoints via `timm` / HuggingFace (`repvit_m0_9`, `repvit_m1_0`, `repvit_m1_1`, `repvit_m1_5`, `repvit_m2_3`): https://huggingface.co/timm (upstream: https://github.com/THU-MIG/RepViT/releases)

## Steps

1. **Float model.** The float ONNX used for every released package is included under `assets/` and referenced by `model_path` in its config. The scripts below export it again from the upstream checkpoint if needed.
2. **Calibration data.** Calibration data is not included. Place the calibration data in the directory specified by `input_data_set_path` (column *Calibration input* below): images for `image_folder_data_reader`, `.npy` files for `npy_folder_data_reader`. Configs marked *random* use `random_data_reader` and need no data. For split models, the calibration data of a later part is the quantized output of the previous part on the same inputs.
3. **Compile**　Run the following commands from the repository root on a host with BSTNNX 8.3.1.

```bash
cd conversion
bstnnx_run --config configs/a1000/repvit_m0_9-a1000/classify.yaml
bstnnx_run --config configs/c1200/repvit_m0_9-c1200/classify.yaml
```

4. **Verify the output**　Test the new package in a separate directory. Keep the distributed files and checksums intact. When publishing a new version, update the packages, configs, checksum records and test reports together.

Paths in the scripts and configs are relative to `conversion/`; the export scripts expect the upstream code, checkpoints and intermediate files under `./work/`. Adjust them to your environment.

## Scripts

- [`calibration_list.txt`](./calibration_list.txt)
- [`export_onnx_cls.py`](./export_onnx_cls.py): Export torchvision (googlenet, resnet18/34, resnext*) and timm (repvit*) ImageNet models to static ONNX.
- [`prep_calib_images.py`](./prep_calib_images.py): Build the calibration image folder that bstnnx_run reads without resizing.

## Configs

| Platform | Package | Config | Float model (`model_path`) | Shipped | Calibration input |
|-|-|-|-|-|-|
| NX-3000-D008-M | `repvit_m0_9-a1000` | [configs/a1000/repvit_m0_9-a1000/classify.yaml](configs/a1000/repvit_m0_9-a1000/classify.yaml) | `./assets/repvit_m0_9/repvit_m0_9.onnx` | yes | images `./calibration_images/repvit_m0_9` |
| NX-5000-D016-M | `repvit_m0_9-c1200` | [configs/c1200/repvit_m0_9-c1200/classify.yaml](configs/c1200/repvit_m0_9-c1200/classify.yaml) | `./assets/repvit_m0_9/repvit_m0_9.onnx` | yes | images `./calibration_images/repvit_m0_9` |
| NX-3000-D008-M | `repvit_m1_0-a1000` | [configs/a1000/repvit_m1_0-a1000/classify.yaml](configs/a1000/repvit_m1_0-a1000/classify.yaml) | `./assets/repvit_m1_0/repvit_m1_0.onnx` | yes | images `./calibration_images/repvit_m1_0` |
| NX-5000-D016-M | `repvit_m1_0-c1200` | [configs/c1200/repvit_m1_0-c1200/classify.yaml](configs/c1200/repvit_m1_0-c1200/classify.yaml) | `./assets/repvit_m1_0/repvit_m1_0.onnx` | yes | images `./calibration_images/repvit_m1_0` |
| NX-3000-D008-M | `repvit_m1_1-a1000` | [configs/a1000/repvit_m1_1-a1000/classify.yaml](configs/a1000/repvit_m1_1-a1000/classify.yaml) | `./assets/repvit_m1_1/repvit_m1_1.onnx` | yes | images `./calibration_images/repvit_m1_1` |
| NX-5000-D016-M | `repvit_m1_1-c1200` | [configs/c1200/repvit_m1_1-c1200/classify.yaml](configs/c1200/repvit_m1_1-c1200/classify.yaml) | `./assets/repvit_m1_1/repvit_m1_1.onnx` | yes | images `./calibration_images/repvit_m1_1` |
| NX-3000-D008-M | `repvit_m1_5-a1000` | [configs/a1000/repvit_m1_5-a1000/classify.yaml](configs/a1000/repvit_m1_5-a1000/classify.yaml) | `./assets/repvit_m1_5/repvit_m1_5.onnx` | yes | images `./calibration_images/repvit_m1_5` |
| NX-5000-D016-M | `repvit_m1_5-c1200` | [configs/c1200/repvit_m1_5-c1200/classify.yaml](configs/c1200/repvit_m1_5-c1200/classify.yaml) | `./assets/repvit_m1_5/repvit_m1_5.onnx` | yes | images `./calibration_images/repvit_m1_5` |
| NX-3000-D008-M | `repvit_m2_3-a1000` | [configs/a1000/repvit_m2_3-a1000/classify.yaml](configs/a1000/repvit_m2_3-a1000/classify.yaml) | `./assets/repvit_m2_3/repvit_m2_3.onnx` | yes | images `./calibration_images/repvit_m2_3` |
| NX-5000-D016-M | `repvit_m2_3-c1200` | [configs/c1200/repvit_m2_3-c1200/classify.yaml](configs/c1200/repvit_m2_3-c1200/classify.yaml) | `./assets/repvit_m2_3/repvit_m2_3.onnx` | yes | images `./calibration_images/repvit_m2_3` |

## Input format

`Quant.inputs[].image_process_config` in each config defines the color conversion, mean and scale that the compiled model applies on the NPU. The runtimes feed the raw planar uint8 image described by the package `.meta`; they must not repeat these steps.
