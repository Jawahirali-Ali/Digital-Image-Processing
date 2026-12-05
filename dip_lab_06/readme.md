# Digital Image Processing Lab – Lab Task 06
**Discrete Fourier Transform and Spectrum Analysis**

University of Azad Jammu and Kashmir · Department of Software Engineering
Lab Instructor: Engr. Fahad Nisar · Semester: Fifth · Session: 2024-28 (SE)

**Name:** Jawahir Ali
**Roll No:** 2024-SE-34

## Contents
| File | Description |
| --- | --- |
| `2024-SE-34-LAB06.ipynb` | Completed notebook (code, outputs, dry-run calculations, written answers, viva answers) |
| `requirements.txt` | Python packages needed to run the notebook |

## What the notebook covers
- 2D FFT of the `camera` and `coins` images from `skimage.data` (float64 only), DC-term verification, magnitude and phase
- Centred (`fftshift`) and `log1p`-scaled spectrum displays
- Synthetic stripe generator at N = 256 for four (u, v) pairs (two diagonal) with automatic peak reading
- Energy-within-radius measurements (r = 10, 30, 60) on both real images
- Inverse FFT reconstruction (`ifftshift` → `ifft2` → real part) and the deliberate missing-`ifftshift` checkerboard
- Both dry-run exercises, written answers, viva answers, and automatic R1–R6 compliance checks

## How to run
```bash
pip install -r requirements.txt
jupyter notebook 2024-SE-34-LAB06.ipynb
```
Then use **Kernel → Restart & Run All**. Every cell runs without errors, and the last cell prints `All rule checks passed.`

