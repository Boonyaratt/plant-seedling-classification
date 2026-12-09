# Plant seedling image inventory

Which visual cues might distinguish 12 seedling species while their leaves are still small?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## A field guide to the training folders

The submission template lists file and species columns. Its sample value “Sugar beet” illustrates the required CSV format. The archived work ends before training or evaluating a species classifier. Image credit: © 2014 Mads Dyrmann, Peter Christiansen, University of Southern Denmark and Aarhus University. The resized gallery is distributed under the dataset’s Creative Commons BY-SA license.

![One labeled example per species, resized into a gallery. Notice the similar narrow leaves of black-grass, loose silky-bent and common wheat.](figures/seedling-gallery.png)

One labeled example per species, resized into a gallery. Notice the similar narrow leaves of black-grass, loose silky-bent and common wheat.

## How it works

I used the Plant Seedlings Classification challenge to inspect labeled training photographs. Each training folder represents one species, and the sample submission shows how a test filename maps to a species name.

The archived notebook extracts the challenge and reads the example submission. Its dataset-class declaration stops before implementation. The portfolio copy includes a gallery cell that displays one labeled training image per folder once the archive is available.

```mermaid
flowchart TD
    n0["Competition archive"]
    n1["Extract class folders"]
    n2["Inspect submission schema"]
    n3["Labeled image inventory"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
```

## Challenge brief

The challenge contains photographs of 12 seedling species at different growth stages. Training folders supply the species labels, and each test filename identifies one image. The submission pairs each filename with a predicted species.

The competition uses micro-averaged F1 across the species. Each photograph has one true species and receives one prediction, so this metric equals the fraction of images classified correctly. The gallery in this repository illustrates the label space. The archived notebook stops before fitting a classifier.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/plant-seedlings-classification) · [Kaggle data files](https://www.kaggle.com/competitions/plant-seedlings-classification/data)
- [Original dataset and license](https://vision.eng.au.dk/plant-seedlings-dataset/)
- [Giselsson et al., A Public Image Database for Benchmark of Plant Seedling Classification Algorithms (2017)](https://arxiv.org/abs/1711.05458)
- [Sample image files](https://github.com/csstarfish/Adv-Machine-Learning/blob/main/Final_Project.md)
- [Gallery license, CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Run the project

Download the Plant Seedlings Classification archive in Colab and extract it under /content. Run the submission preview and the added class-gallery cell with train/ available.

[Main notebook](notebooks/main.ipynb)

Archived source: `Plant Seedlings Classification.ipynb`. Cell numbers refer to the saved notebook order.
