# Hindi–Marathi language discrimination in the shared Devanagari script

This repository has the code for training and evaluating the models in our
paper. The notebook tests five models (C0, E1, VC0, VE1 and VE1H) on 500
sentence images using five-fold cross-validation. The saved outputs are
from our run on 16 November 2026. Some text descriptions were shortened
after the run. The code and outputs were not changed.

## How to run

1. Open experiments.ipynb in Kaggle.
2. Turn on GPU and Internet.
3. Attach the dataset and run all cells.

The dataset and trained models are not included here.

## Notes

- We first tested ResNet-18 (C0 and E1) in an earlier notebook. In this
  notebook, we added ViT-Tiny (VC0, VE1 and VE1H) and trained all five models
  on the same folds. We used the same seed (20261114) and the same method to
  make the folds again, so the outputs call them "reconstructed".
- The attention maps are an extra check and were not used for any result.
- TG-B02 and TG-B03 are marked as open-concern groups because we have not
  confirmed that their Hindi words are natural on their own. We chose the
  pairs only by their written form, so both groups meet our definition.
