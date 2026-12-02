# Fundus CNN Benchmark

Research reproducibility repository for the manuscript **Group-Aware Benchmarking of Transfer-Learned CNNs and Median–CLAHE Preprocessing for Four-Class Fundus Image Classification: Accuracy, Calibration, and Efficiency**.

**Authors:** Ahmet Özel and Necmettin Sezgin (Batman University, Türkiye).

## Study overview

Three ImageNet-initialized CNN architectures (MobileNetV2, EfficientNetB0, ResNet50) were compared under standard preprocessing and composite median–CLAHE preprocessing. The original study audited 4,217 images, retained 4,213 images in 2,320 similarity groups, and used 3,347 development and 866 held-out test images (472 test groups). The experimental design comprised 18 group-aware cross-validation runs and six final training runs. Similarity groups are not verified patient identifiers. This is a within-dataset research benchmark, not a clinically validated diagnostic system.

## Original research notebooks

The six notebooks below were retrieved from the original thesis experiment archive. Code and markdown source cells are preserved; execution outputs and notebook/cell metadata were cleared for public distribution. The notebooks retain their original Turkish comments and Google Drive folder conventions.

| Order | Notebook | Purpose |
|---|---|---|
| 01 | [Dataset preparation](notebooks/01_Veri_Seti_Hazirlama.ipynb) | Dataset provenance, SHA-256 and perceptual duplicate audit |
| 02 | [Group-aware splitting](notebooks/02_Veri_Bolme_ve_Dogrulama.ipynb) | Exclusions, similarity groups, frozen test set and CV folds |
| 03 | [GPU training](notebooks/03_GPU_Model_Egitimi.ipynb) | 18 CV runs, model selection and training records |
| 04 | [Final training and test](notebooks/04_Nihai_Model_ve_Bagimsiz_Test.ipynb) | Six final models, held-out evaluation and paired comparisons |
| 05 | [Supplementary analyses](notebooks/05_Hakem_Ek_Analizler.ipynb) | Group bootstrap, PR and calibration analyses |
| 05B | [Grad-CAM verification](notebooks/05B_GradCAM_Duzeltme.ipynb) | Corrected prediction reproduction check and descriptive heatmaps |

## Reproduction procedure

1. Open the notebooks in Google Colab and choose a GPU runtime for training.
2. Mount your own Google Drive and create the project folder `MyDrive/Ahmet_Ozel_Yuksek_Lisans_Tezi_2026`. Inspect paths before running. The notebooks write the private working archive to a sibling folder named `Ahmet_Ozel_Tez_Ham_Veri`.
3. Obtain the dataset directly from [Kaggle](https://www.kaggle.com/datasets/gunavenkatdoddi/eye-diseases-classification), subject to the original sources' access and licensing terms. Use Colab Secrets if authentication is necessary; never commit credentials.
4. Run notebooks 01–04 in sequence, followed by 05 and 05B. Preserve the frozen split and keep the test set separate from development decisions.
5. Consult the archived aggregate records in `results/` and the experimental configurations when available.

The original local ZIP SHA-256 was `d7e4813a92277334e46c6bf64e433ba68498e24760369c5fcb264a4ac741d992`; the original split manifest SHA-256 was `a417fdb42d0d80bb1397750c515145fb9e0c0588a2b1121247ae12913f852bcd`. The notebooks enforce integrity checks; a newly packaged ZIP or changed dataset may not reproduce those exact bytes. Do not bypass checks or claim identical reproduction without verification. The original source dataset's Kaggle version was not recorded. Runtime and package changes may affect results.

## Availability and limitations

This repository publishes original code and selected aggregate experiment records. Raw fundus images, individual-image predictions, the full split manifest, and trained weight files are not included in this initial public release. A complete independent rerun has not been performed as part of this repository preparation. The exact archived run may require additional artifacts from the corresponding author. The code license does not grant redistribution rights to third-party datasets or pretrained weights.

## Citation

Please cite the authors and manuscript title above. Publication details and a DOI will be added after they are assigned by the journal. No acceptance or publication status is implied.
