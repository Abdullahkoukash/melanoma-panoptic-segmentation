<div align="center">

<h1>Panoptic segmentation in advanced melanoma</h1>
<p><strong>Bachelor’s thesis · Technische Hochschule Ingolstadt, WS242025</strong></p>

<p>The thesis compares four U-Net++ variants for nuclei segmentation (baseline, foreground-guided, cascaded and HoVer), an attention model for tissue, and a joint model for both tasks.</p>

<img src="docs/figures/multitask-architecture.png" alt="Multi-task experiment: a histology patch passes through a shared DenseNet-121 encoder and two separate U-Net++ decoders, each with a 1×1 convolutional head for its mask." width="100%">

</div>

## Validation results

Models were trained on 164 regions of interest and validated on 42. Each score is the mean F1 across three foreground classes.

| Model | Nuclei mean F1 | Tissue mean F1 |
| --- | ---: | ---: |
| [U-Net++ with HoVer maps](Hover/model_nuc.py) | **0.7515** | — |
| [Attention U-Net++](tissue_seg/model.py) | — | 0.6373 |
| [Multi-task U-Net++](MTL/MTL_unetpp.py) | 0.6599 | **0.7229** |

## Prediction examples

![H&E patch, expert nuclei and tissue masks, and multi-task predictions](docs/figures/multitask-primary-roi-20.png)

**Primary melanoma.** The multi-task model traces the tumor–stroma boundary but misses the narrow strip of blue tissue at the upper left.

![Metastatic melanoma patch, expert nuclei mask and HoVer prediction](docs/figures/hover-metastatic-roi-14.png)

**Metastatic melanoma.** Compare the annotation (center) with the HoVer prediction (right). Several nuclei marked green in the annotation are classified as lymphocytes (magenta).

Images and expert annotations from the [PUMA dataset](https://puma.grand-challenge.org/dataset/) (CC0 1.0).
