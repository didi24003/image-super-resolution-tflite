# 🖼️ Image Super-Resolution (PTQ & QAT → TFLite)

Single-image super-resolution (**x4**) on the **DIV2K** dataset using PyTorch. Instead of full RGB, the network (`RPQNet_WSDR_EV2`) enhances only the **Y (luminance) channel** from YCbCr images, while Cb and Cr are upsampled via bilinear interpolation and recombined into RGB.

## 🚀 Key Features
- **Y-channel processing** on DIV2K (HR & LR x4)
- **Model optimization:** Post-Training Quantization (**PTQ**) & Quantization-Aware Training (**QAT**) to INT8
- **Deployment pipeline:** `PyTorch → TorchScript → ONNX → TensorFlow → TFLite`
- **Evaluation:** PSNR & SSIM metrics

## 📊 Results (Float32 Baseline — 8 epochs)
| Metric | Epoch 1 | Epoch 8 |
| :--- | :---: | :---: |
| **Train Loss** | `0.0918` | `0.0399` |
| **Val PSNR** | `18.53 dB` | `24.97 dB` |
| **Val SSIM** | `0.2653` | `0.6002` |

## 🛠️ Tech Stack
`PyTorch` · `OpenCV` · `scikit-image` · `ONNX` · `TensorFlow Lite` · `Google Colab`

## ▶️ Usage
Open the `.ipynb` notebook in **Google Colab** (GPU recommended), mount Google Drive with the DIV2K dataset and `clb_wsdr_efficientv2_2.py`, and run the cells sequentially.
```[cite: 6]

---

Si quieres, pásame el siguiente notebook o dime qué prefieres ajustar y lo hacemos igual de rápido.
