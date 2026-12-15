# Automated Date Fruit Variety Classification

**Award-winning university group project | 2025–2026**

## Award & Recognition
Third place in the Scientific Poster Competition at the 6th International Dates Conference & Exhibition (NCPD 2025), as reported by the project team and supported by the award ceremony photograph. This is a poster award, not a claim of publication.

<p align="center">
  <img src="ncpd_2025_award_ceremony.webp" alt="NCPD 2025 award ceremony" width="600">
</p>

*Receiving third place in the Scientific Poster Competition at NCPD 2025.*

## Project Overview
Image-based classification of Ajwa, Galaxy, Rutab and Sokari using MobileNetV2. The project investigates preprocessing choices and extends the pipeline with CPU multithreading for agricultural automation.

## Phase 1 — Image Processing (ARTI 404)
775 images; reported 70/20/10 training/validation/test split. Images resized to 224 × 224. Techniques: Sobel, histogram equalization, Canny, enhanced histogram equalization, and Gaussian denoising with sharpening.

| Technique | Reported test accuracy |
|---|---:|
| Original | 94.81% |
| Sobel | 80.00% |
| Histogram equalization | 92.50% |
| Canny | 82.50% |
| Enhanced HE | 92.50% |
| Denoising + sharpening | 98.75% |

Historical academic results, not independently reproduced. Original code includes separate random splits and machine-specific paths; identical held-out samples across experiments are not established.

## Phase 2 — Parallel Architecture and Programming (ARTI 503)
Task-level CPU multithreading using ThreadPoolExecutor. Compared sequential execution, unsynchronized shared updates, critical sections, lock-based atomic-style updates and reduction. The report identifies reduction as a favorable correctness/performance tradeoff. Timings are hardware-dependent and have not been independently reproduced.

## Dataset
The Stage 3 report cites Wadha S. N. Al-Hamdan, [Date Fruit Image Dataset in Controlled Environment (Kaggle)](https://www.kaggle.com/datasets/wadhasnalhamdan/date-fruit-image-dataset-in-controlled-environment), reference 35. Four classes selected. Dataset not redistributed.

## Team & Supervisors

### Phase 1 — Image Processing

**Team Members:** Lujeen Maher Sendy, Nora Sami Alsunaid, Norah Saleh Alfaleh, Sara Tariq Alshalfan, Sara Hamed Almosayab, Sara Sultan Alzahrani.

**Supervisor:** Dr. Noor Felemban

### Phase 2 — Parallel Architecture and Programming

**Team Members:** Lujeen Maher Sendy, Nora Sami Alsunaid, Norah Saleh Alfaleh, Sara Tariq Alshalfan, Sara Hamed Almosayab, Sara Sultan Alzahrani, Leena Nabil Bukair.

**Supervisor:** Dr. Rabab Alkhalifa

## Availability
Source notebooks, trained models and academic reports are intended for private archival. This public page is an overview only.
