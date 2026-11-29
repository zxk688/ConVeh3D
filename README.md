# ConVeh3D

<p align="center">
  <img src="./overview.png" alt="SIGMAE Overview" width="500"/>
</p>

<div align="center">

**A LiDAR benchmark for 3D object detection in construction and roadwork scenes**

[![Paper](https://img.shields.io/badge/Paper-JAG-0071BC.svg)](https://doi.org/10.1016/j.jag.2026.105678)
[![Dataset](https://img.shields.io/badge/Dataset-ConVeh3D-2EA44F.svg)](#download)

</div>

ConVeh3D is a LiDAR point-cloud dataset for detecting vehicles and heavy machinery in construction and roadwork environments. It supports evaluation of 3D object detectors under limited annotation budgets and controlled experiments in which selected categories are withheld from training.

ConVeh3D was introduced in [*Hierarchical active learning for annotation-efficient 3D object detection in construction-scene LiDAR sensing*](https://doi.org/10.1016/j.jag.2026.105678), published in the *International Journal of Applied Earth Observation and Geoinformation*.

## Dataset Overview

| Item | Description |
| --- | --- |
| Scenes | Construction sites and roadwork environments |
| Input | LiDAR point clouds |
| Annotations | Object categories and 3D bounding boxes |
| Object categories | Cars, trucks, diggers, and bulldozers |
| Benchmark tasks | 3D object detection, active learning, and controlled evaluation with withheld categories |

The scenes present challenges including occlusion, sparse LiDAR returns, irregular site layouts, and substantial variation in vehicle size and shape.

<!-- Add a point-cloud visualization with 3D boxes and class names here. -->
<!-- Add the sensor model, number of scenes and annotated frames, and per-class instance counts when the release manifest is confirmed. -->

## Download

The dataset can be downloaded through [BaiduNetDisk](https://pan.baidu.com/s/1JhCrduQRdlRJCM8RvRG57A?pwd=g8u9).

<!-- Replace the sentence above with the public download link(s). List the release version, archive size(s), and checksums. Identify any separately distributed point clouds, annotations, or split files. -->

## Data Format

ConVeh3D uses a KITTI-style directory layout. After extracting the archive, use the directory shown below as the dataset root.

```text
ConVeh3D/
├── gt_database/
│   ├── 00000_Bulldozer_3.bin
│   ├── 00000_Bulldozer_4.bin
│   ├── 00000_Car_0.bin
│   ├── 00000_Digger_2.bin
│   ├── 00000_Truck_1.bin
│   └── ...
├── ImageSets/
├── testing/
├── training/
├── kitti_dbinfos_train.pkl
├── kitti_infos_test.pkl
├── kitti_infos_train.pkl
├── kitti_infos_trainval.pkl
└── kitti_infos_val.pkl
```

| Path | Contents |
| --- | --- |
| `training/` | Frame-level data for training and validation. |
| `testing/` | Frame-level data for testing. |
| `ImageSets/` | Split lists that identify which frames belong to each subset. |
| `kitti_infos_{train,val,trainval,test}.pkl` | Precomputed frame metadata for the training, validation, combined training and validation, and test splits. |
| `gt_database/` | Object-level LiDAR point crops from training frames, stored as binary files for ground-truth sampling during training. |
| `kitti_dbinfos_train.pkl` | Metadata index for the training ground-truth database. |

### Ground-Truth Database

Each `gt_database/` file follows the pattern `<frame_id>_<class_name>_<object_index>.bin`. For example, `00000_Bulldozer_3.bin` stores the point crop for object index `3` of class `Bulldozer` in frame `00000`. The class names used in these filenames are `Car`, `Truck`, `Digger`, and `Bulldozer`. Preserve the leading zeros in frame identifiers when matching files.

Use `ImageSets/` and the corresponding `kitti_infos_*.pkl` file to select a frame-level split. For ground-truth sampling, use `kitti_dbinfos_train.pkl` with the object crops in `gt_database/`.

<!-- Add the training/ and testing/ subdirectory layouts, binary point fields and data types, and annotation schema once confirmed. -->

## Benchmark Protocols

| Protocol | How to use the data |
| --- | --- |
| 3D object detection | Train on the designated training split and report results on the designated evaluation split using the settings in the paper. |
| Active learning | Start from the specified labeled subset, select additional frames from the training pool, and compare detection performance at matched annotation budgets. |
| Category-withheld evaluation | Follow the paper's rules for withholding categories during training and evaluating them as unknown at test time. |

When reporting results, include the split, detector, annotation budget where applicable, and evaluation metrics. See the [paper](https://doi.org/10.1016/j.jag.2026.105678) for the experimental settings and the HCAL frame-selection method.




## Citation

If you use ConVeh3D in your research, please cite:

```bibtex
@article{li2026conveh3d,
  author  = {Li, You and Sui, Jialu and Shi, Yasong and Zhang, Xiaokang and
             Tang, Shengjun and Wang, Ruisheng and Guo, Renzhong},
  title   = {Hierarchical active learning for annotation-efficient {3D} object
             detection in construction-scene {LiDAR} sensing},
  journal = {International Journal of Applied Earth Observation and Geoinformation},
  year    = {2026},
  volume  = {155},
  pages   = {105678},
  doi     = {10.1016/j.jag.2026.105678}
}
```
