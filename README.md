### Physician building medical AI

I am a medical doctor who writes code. I work on medical imaging pipelines,
clinical prediction models and evidence-grounded clinical tools, and I care
about results that hold up clinically, not just on a leaderboard.

**Available for freelance and part-time work** in medical imaging, clinical data
analysis and health research.

#### Selected work

| Project | What it is | Status |
|---|---|---|
| [Chest X-ray label efficiency](https://github.com/freakrash/xray-label-efficiency) | Learning curves from 40 to 1,280 labelled chest X-rays for a pneumonia classifier, with random vs uncertainty-based labelling (active learning) compared over 10 seeds | Run; held-out test results in the README (AUROC 0.97 with 27% of the labels; no reliable advantage for uncertainty sampling) |
| [Segmentation failure detection](https://github.com/freakrash/segmentation-failure-detection) | Six reference-free self-check scores (confidence, entropy, test-time augmentation and ensemble agreement) compared on how well they flag failed polyp segmentations, across six trained U-Nets | Run; held-out test results in the README (best score AUROC 0.92, catching 82% of failures at about 20% review) |
| [Split leakage audit](https://github.com/freakrash/split-leakage-audit) | Tool that checks whether a dataset's train/validation/test splits share exact or near-duplicate images, with a planted-copy test of its own detection rate; run on DermaMNIST, PneumoniaMNIST and Kvasir-SEG | Run; findings in the README (24 of 2,005 DermaMNIST test images have a near-copy in training) |
| [Colon polyp segmentation](https://github.com/freakrash/polyp-segmentation) | Small U-Net trained from scratch on Kvasir-SEG colonoscopy frames; cross-entropy vs Dice + cross-entropy loss compared over 3 seeds and by polyp size, with an image-blind baseline | Trained; held-out test results in the README (Dice 0.82; no reliable difference between losses) |
| [Chest X-ray enhancement](https://github.com/freakrash/xray-enhancement) | U-Net and DnCNN trained to denoise and sharpen simulated low-dose chest X-rays, against tuned classical filters, across five dose levels and 3 seeds | Trained; held-out test results in the README (+2.0 dB PSNR over the best filter) |
| [Skin-lesion classification and calibration](https://github.com/freakrash/skin-lesion-calibration) | ResNet-18 trained from scratch on DermaMNIST (7 classes); class weighting compared over 3 seeds, with temperature scaling, calibration error, bootstrap intervals and per-class sensitivity | Trained; held-out test results in the README (macro AUC 0.94) |
| [Kardia EKG extractor](https://github.com/freakrash/kardia-ekg-extractor) | Heart rate, HRV and QT/QTc from KardiaMobile ECG PDFs, with exact waveform recovery and quality flags | Tested (23 unit tests, synthetic ground truth) |
| [ACL oblique MRI synthesis](https://github.com/freakrash/ACL_oblique_synth) | DICOM-to-tensor preprocessing and multi-plane registration for paired knee MRI synthesis | Preprocessing and registration complete |
| [Undiagnosed CKD case-finding (NHANES)](https://github.com/freakrash/Case-finding-for-undiagnosed-CKD-in-NHANES) | Survey-weighted prediction models with calibration, decision curves and equity subgroups, in R | Analysis code |
| [Clinical guidelines RAG](https://github.com/freakrash/Clinical-Guidelines-RAG-Grounded-Q-A-with-Citations) | Question answering over guideline PDFs with page-level citations; refuses when evidence is missing | Code |
| [Chest X-ray pneumonia detection](https://github.com/freakrash/Chest-X-Ray-Pneumonia-Detection-DenseNet-121-Grad-CAM) | DenseNet-121 transfer learning with Grad-CAM | Code |
| [Brain MRI tumour segmentation](https://github.com/freakrash/Brain-MRI-Tumor-Segmentation-PyTorch-U-Net) | 2D U-Net on multi-modal MRI | Code; training results pending |

#### Tools

Python, PyTorch, MONAI, SimpleITK, R (survey, mice)

<sub>Projects here are research and portfolio work on public or de-identified data. None is a medical device.</sub>
