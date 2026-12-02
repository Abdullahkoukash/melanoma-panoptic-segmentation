# Panoptic segmentation of nuclei and tissue in advanced melanoma

**Bachelor’s thesis · Technische Hochschule Ingolstadt, WS242025**

Can one model segment both individual nuclei and the surrounding tissue? This project compares joint and task-specific U-Net++ models on melanoma histology images.

![H&E patch, expert nuclei and tissue masks, and multi-task predictions](docs/figures/multitask-primary-roi-20.png)

*Primary melanoma, ROI 20. Expert annotations and multi-task predictions for the same patch (Fig. 30a).*

## Validation results

164 regions of interest for training, 42 for validation. Mean F1 across three foreground classes per task.

| Model | Nuclei mean F1 | Tissue mean F1 |
| --- | ---: | ---: |
| [U-Net++ with HoVer maps](Hover/model_nuc.py) | **0.7515** | — |
| [Attention U-Net++](tissue_seg/model.py) | — | 0.6373 |
| [Multi-task U-Net++](MTL/MTL_unetpp.py) | 0.6599 | **0.7229** |

![Metastatic melanoma patch, expert nuclei mask and HoVer prediction](docs/figures/hover-metastatic-roi-14.png)

*Metastatic melanoma, ROI 14. HoVer labels some other nuclei (green) as lymphocytes (magenta) (Fig. 24b).*

Images and expert annotations from the [PUMA dataset](https://puma.grand-challenge.org/dataset/) (CC0 1.0).
