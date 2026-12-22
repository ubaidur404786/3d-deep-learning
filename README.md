# 3D Deep Learning

Small, easy-to-read projects on 3D data: point clouds, CAD models and graphs. The main interest is **explanation**: not only what the model predicts, but why.

| # | Project | What it shows | Result |
|---|---|---|---|
| 01 | [PointNet on ModelNet40](01_pointnet_modelnet40) | Classify 3D objects and show the reason as a heatmap on the object | 89.0% test accuracy |

## 01. PointNet on ModelNet40

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ubaidur404786/3d-deep-learning/blob/main/01_pointnet_modelnet40/pointnet_modelnet40.ipynb)

A beginner-friendly notebook. A small PointNet looks at 1024 points of an object, says what it is, and shows which points led to the answer.

![Heatmap on eight objects](01_pointnet_modelnet40/figures/heatmap.png)

*Dark red = the points that pushed the prediction the most.*

**Is the heatmap right?** We remove points from all the test objects and measure the accuracy again:

| Points removed | Most important points | Random points |
|---|---|---|
| 0% | 89.0% | 89.0% |
| 20% | 82.1% | 89.1% |
| 50% | 78.7% | 88.5% |

Removing the important points hurts. Removing random points almost does not.

[Read the full project page](01_pointnet_modelnet40)

## Next

The same kind of heatmap on the **faces and edges** of a CAD model, described as a face adjacency graph.

## Author

Ubaid Ur Rehman · [Portfolio](https://ubaidur404786.github.io/) · [GitHub](https://github.com/ubaidur404786)
