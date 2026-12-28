# 🖼️ Image Super-Resolution (PTQ & QAT → TFLite)

Single-image super-resolution (**x4**) on the **DIV2K** dataset using PyTorch. Instead of full RGB, the network (`RPQNet_WSDR_EV2`) enhances only the **Y (luminance) channel** from YCbCr images, while Cb and Cr are upsampled via bilinear interpolation and recombined into RGB.

## 🚀 Key Features
- **Y-channel processing** on DIV2K (HR & LR x4)
- **Model optimization:** Post-Training Quantization (**PTQ**) & Quantization-Aware Training (**QAT**) to INT8
- **Deployment pipeline:** `PyTorch → TorchScript → ONNX → TensorFlow → TFLite`
- **Evaluation:** PSNR & SSIM metrics

## 📊 Baseline Results (Validation)
Quick baseline evaluation on a DIV2K subset (x4) to validate the training pipeline before quantization:
* **Train Loss:** `0.0918` → `0.0399`
* **Val PSNR:** `18.53 dB` → `24.97 dB`
* **Val SSIM:** `0.2653` → `0.6002`

## 🛠️ Tech Stack
`PyTorch` · `OpenCV` · `scikit-image` · `ONNX` · `TensorFlow Lite` · `Google Colab`

## ▶️ Usage

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/didi24003/image-super-resolution-tflite/blob/main/super_resolution_quantization_tflite.ipynb)

Open [`super_resolution_quantization_tflite.ipynb`](./super_resolution_quantization_tflite.ipynb) in **Google Colab** (GPU recommended), mount Google Drive with the DIV2K dataset and `clb_wsdr_efficientv2_2.py`, and run the cells sequentially.
