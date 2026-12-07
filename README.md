# HistoSeg: liver histology segmentation with foundation-model U-Nets

> **Status:** The paper for this project is currently under review at a journal.
> The code and models will be published in this repository once the paper is published.

## What will be released

- Code for training and prediction: segmentation of portal tracts and central veins in liver H&E images, built
  on nnU-Net with a CNN encoder and frozen foundation-model encoders.
- Code for the multi-scale U-Net, which builds a frozen pathology foundation-model encoder into nnU-Net. It
  combines high-resolution tiles with whole-field context.
- The trained model weights. The weights of the pretrained encoders are not included; get them from their
  original sources under their own licences.
- The structure-level evaluation protocol used in the paper.
- Instructions and an example for reproducing the results.

## Citation

The citation will be added here once the paper is published.
