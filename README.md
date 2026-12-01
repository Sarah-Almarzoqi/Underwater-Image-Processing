<h1 align="center">🌊 Underwater Image Enhancement</h1>

<p align="center">
  Enhanced Visibility & Colour Correction
</p>


<p align="center">
<img src="./enhancement-results.png" width="650">
</p>

---

## 📌 Project Overview

An image enhancement project that improves underwater visibility, colour balance, and contrast using classical Digital Image Processing (DIP) techniques without deep learning.

Developed as part of the Digital Image Processing course at Imam Abdulrahman Bin Faisal University.

---

## 📊 Dataset

- **Dataset:** UIEB (Raw Version)
- **Images:** 890 underwater images
- **Resolution:** 256 × 256
- **Evaluation:** No-reference quality metrics

[Dataset on Kaggle](https://www.kaggle.com/datasets/larjeck/uieb-dataset-raw)

---

## ⚙️ Methodology

The project was conducted in three phases:

1. Implementation of six baseline algorithms.
2. Pipeline development and parameter optimization.
3. Final evaluation and failure-aware colour correction.

**Enhancement Pipeline:**

Colour Correction → CLAHE → Optional Saturation Enhancement → Unsharp Masking

---

## 📈 Key Results

| Metric | Original | Exp. 4 | Exp. 6 | Exp. 7 |
|---|---:|---:|---:|---:|
| UIQM | 2.58 | 2.95 | 2.98 | **3.00** |
| UCIQE | 22.49 | 27.14 | **28.57** | 26.67 |
| Contrast | 35.35 | 49.61 | **50.72** | 49.24 |

- Evaluated 20 variants across 890 images.
- Improved UIQM by **16.2%**.
- Improved contrast by **43.5%**.
- Reduced clipping from **24.8% to 3.4%** on 189 high-risk images compared with Experiment 4.

All three final configurations significantly improved the four quality metrics (p < 0.001).

Experiment 7 requires further independent validation.

---

## 🛠️ Technologies & Tools

`Python` `OpenCV` `NumPy` `SciPy` `scikit-image` `Google Colab` `KaggleHub`

---

## 👩‍💻 Team Members

- Sarah Almarzoqi
- Almaha Alwadie
- Lara Alshamrani
- Fatimah Al Dhahi
- Zainab Alhaiki
- Marwa Almethen

---

<p align="center">
  🎓 Imam Abdulrahman Bin Faisal University<br>
  Computer Science | Digital Image Processing | 2026
</p>

<p align="center">
  <b>✅ Project Completed</b>
</p>
