# PointNet on ModelNet40, with a 3D heatmap

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ubaidur404786/3d-deep-learning/blob/main/01_pointnet_modelnet40/pointnet_modelnet40.ipynb)

**Question:** can a neural network look at a 3D object and say what it is, and can we see why?

Notebook: [pointnet_modelnet40.ipynb](pointnet_modelnet40.ipynb)

## What is in the notebook

1. Set up
2. Load ModelNet40 (9,840 training and 2,468 test objects, 40 classes)
3. Look at the objects and the classes
4. Prepare the points (normalise, augment)
5. Build a small PointNet in plain PyTorch (811,048 parameters)
6. Train it for 30 epochs
7. Test it and look at the mistakes
8. Explain the answer with a heatmap, and check the heatmap
9. Conclusion and next step

## The data

Each object is a cloud of points: only `x, y, z`, no colour.

![Eight objects from ModelNet40](figures/objects.png)

## Results

| Measure | Value |
|---|---|
| Overall test accuracy | **89.0%** |
| Mean class accuracy | **83.4%** |
| Training time | about 5 minutes (RTX 3050 laptop GPU) |

![Training loss and accuracy](figures/training.png)

Correct answers (top) and mistakes (bottom):

![Predictions](figures/predictions.png)

The hardest class is `flower_pot` (5% correct), mostly confused with `plant`.

## Why did the model say that?

PointNet keeps only one winning point for each of its 1024 features (the max). So we can go back to the winning points and give each one its share of the score (feature value x gradient).

![Heatmap on eight objects](figures/heatmap.png)

A nice picture is not a proof, so we test it: remove the most important points, or the same number of random points, and measure the accuracy again.

![Accuracy after removing points](figures/heatmap_check.png)

## Limits

- This is basic work: a simplified PointNet, without the T-Net part of the paper.
- One training run with one random seed. Your numbers may be slightly different.
- The test accuracy is shown during training, but the result is the last epoch, not the best one.
- The accuracy falls only by about 7 points when we remove the 20% most important points, because a nearby point can take the place of a removed one.
- The heatmap shows what the model uses, not what is correct.

## Run it

**Google Colab:** click the badge above, choose a T4 GPU, then `Run all`.

**On your computer:** `pip install torch numpy matplotlib pyarrow jupyter`, then open the notebook. It downloads about 300 MB of data the first time.

## References

- Qi et al., [PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation](https://arxiv.org/abs/1612.00593), CVPR 2017
- Wu et al., 3D ShapeNets: A Deep Representation for Volumetric Shapes, CVPR 2015 ([ModelNet](https://modelnet.cs.princeton.edu/))
- Data copy used here: [jxie/modelnet40-2048](https://huggingface.co/datasets/jxie/modelnet40-2048)
- Notebook structure inspired by the [PyTorch PointCloud quickstart](https://pytorch-pointcloud.org/0.0.4/examples/01-quickstart/)
