# Panoptic segmentation of nuclei and tissue in advanced melanoma

**Abdullah Koukash · Bachelor’s thesis in Artificial Intelligence · Technische Hochschule Ingolstadt, 2025**

A melanoma biopsy poses two segmentation problems at different scales. At the cellular scale, a model must separate touching nuclei and distinguish tumor cells from lymphocytes. At the tissue scale, it must trace the boundary between tumor and surrounding stroma. I compared task-specific models with a multi-task U-Net++ that predicts both masks from the same H&E image patch.

![H&E patch, expert nuclei and tissue masks, and the two corresponding multi-task predictions](docs/figures/multitask-primary-roi-20.png)

*Primary melanoma, ROI 20 (thesis Fig. 30a). The two middle panels are the expert annotations. The two right panels are the model outputs. The predicted tissue mask captures the broad tumor–stroma boundary but misses the narrow blue region at the upper left. In the tissue panels, red denotes tumor, green stroma and blue other tissue.*

## Validation results

I split the 206 public PUMA regions of interest **before extracting patches**. Training used 164 regions and validation used 42. The table gives the mean F1 scores reported on this validation split (thesis Tables 4–6). Each column covers three foreground classes.

| Model | Nuclei mean F1 | Tissue mean F1 |
| --- | ---: | ---: |
| U-Net++ with HoVer maps | **0.7515** | — |
| Attention U-Net++ | — | 0.6373 |
| Multi-task U-Net++ | 0.6599 | **0.7229** |

Joint training improved tissue mean F1 by **0.0856** over the tissue-only model. For nuclei, the dedicated HoVer model performed best. Its F1 ranged from **0.9264** for tumor nuclei to **0.7697** for lymphocytes and **0.5585** for the pooled “other nuclei” class.

![Metastatic melanoma patch, expert nuclei mask and HoVer prediction](docs/figures/hover-metastatic-roi-14.png)

*Metastatic melanoma, ROI 14 (thesis Fig. 24b). From left to right: H&E image, expert annotation and HoVer prediction. Red marks tumor nuclei, magenta lymphocytes and green other nuclei. The model picks up many of the densely packed tumor nuclei but labels several green nuclei as lymphocytes.*

## Explore the experiments

| Experiment | Implementation | Results notebook or training configuration |
| --- | --- | --- |
| Nuclei segmentation | [U-Net++ with HoVer maps](Hover/model_nuc.py) | [Evaluation notebook](Hover/eval.ipynb) |
| Tissue segmentation | [Attention U-Net++](tissue_seg/model.py) | [Training configuration](tissue_seg/train_specs.yaml) |
| Joint nuclei and tissue segmentation | [Multi-task U-Net++](MTL/MTL_unetpp.py) | [Prediction visualization](visualisierungen/BA_visual-MTL.ipynb) |

**Data and figure credits.** The H&E images and expert annotations come from the PUMA dataset (CC0 1.0). The predictions and comparison figures are from my bachelor’s thesis, *Deep Learning-Based Panoptic Segmentation of Nuclei and Tissue in Advanced Melanoma*. [PUMA dataset](https://puma.grand-challenge.org/dataset/) · [Dataset paper](https://doi.org/10.1093/gigascience/giaf011)
