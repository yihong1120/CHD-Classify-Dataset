<p align="center">
  <strong>English (UK)</strong> · <a href="README-fr.md">Français</a> · <a href="README-zh-tw.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a> · <a href="https://github.com/yihong1120/CHD-Detect-Dataset">Object detection</a> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset">Pose estimation</a> · <strong>Image classification</strong><br>
  <a href="https://github.com/yihong1120/CHD-OBB-Dataset">Oriented bounding boxes</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset">Instance segmentation</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset">Semantic segmentation</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset">Monocular depth estimation</a>
</p>

<h1 align="center">CHD Classify Dataset</h1>

<p align="center">
  A <code>YOLO Classify</code> dataset of construction workers, protective equipment, machinery and road vehicles.
</p>

<p align="center">
  <strong>46,232</strong> PNG crops · <strong>31</strong> classes · <strong>37,658</strong> training · <strong>8,574</strong> validation
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> · <a href="#object-classes">Object classes</a> · <a href="#annotation-format">Annotation format</a> · <a href="#dataset-statistics">Dataset statistics</a> · <a href="#example-gallery">Example gallery</a> · <a href="#data-quality-and-limitations">Data quality and limitations</a> · <a href="#citation">Citation</a> · <a href="#sources-and-licence">Sources and licence</a>
</p>

## Labelled examples

![Excavator, Dump truck, Helmet, Safety cone](examples/en-gb/example-a.jpg)

## Quick start

Place the local image folders beside this README. The Git repository includes examples only. Run the commands from the dataset root.

```text
yolo26_classify_dataset/
├── train/
│   ├── excavator/*.png
│   ├── helmet/*.png
│   └── ...
└── val/
    ├── excavator/*.png
    ├── helmet/*.png
    └── ...
```

### Verify the split

```bash
diff <(ls -1 train) <(ls -1 val)
find train -name '*.png' | wc -l  # 37658
find val -name '*.png' | wc -l    # 8574
```

### Train a model

```bash
python3 -m pip install ultralytics
yolo classify train model=yolo26n-cls.pt data="$PWD" imgsz=224 epochs=100
```

## Object classes

IDs follow alphabetical folder order. Counts refer to crops.

| ID | Class | Training | Validation | Total |
|---:|---|---:|---:|---:|
| 0 | [`aerial_work_platform`](examples/en-gb/example-d.jpg) | 529 | 86 | 615 |
| 1 | [`asphalt_paver`](examples/en-gb/example-c.jpg) | 75 | 12 | 87 |
| 2 | [`bicycle`](examples/en-gb/example-f.jpg) | 506 | 87 | 593 |
| 3 | [`box_truck`](examples/en-gb/example-e.jpg) | 177 | 25 | 202 |
| 4 | [`bulldozer`](examples/en-gb/example-c.jpg) | 202 | 35 | 237 |
| 5 | [`bus`](examples/en-gb/example-f.jpg) | 445 | 66 | 511 |
| 6 | [`car`](examples/en-gb/example-f.jpg) | 2,016 | 442 | 2,458 |
| 7 | [`concrete_mixer_truck`](examples/en-gb/example-d.jpg) | 415 | 149 | 564 |
| 8 | [`concrete_pump_truck`](examples/en-gb/example-d.jpg) | 172 | 24 | 196 |
| 9 | [`crane`](examples/en-gb/example-d.jpg) | 633 | 131 | 764 |
| 10 | [`dump_truck`](examples/en-gb/example-a.jpg) | 851 | 301 | 1,152 |
| 11 | [`excavator`](examples/en-gb/example-a.jpg) | 1,158 | 384 | 1,542 |
| 12 | [`fire_truck`](examples/en-gb/example-e.jpg) | 332 | 47 | 379 |
| 13 | [`flatbed_truck`](examples/en-gb/example-e.jpg) | 194 | 52 | 246 |
| 14 | [`forklift`](examples/en-gb/example-d.jpg) | 453 | 55 | 508 |
| 15 | [`helmet`](examples/en-gb/example-a.jpg) | 2,832 | 585 | 3,417 |
| 16 | [`loader`](examples/en-gb/example-d.jpg) | 588 | 100 | 688 |
| 17 | [`mask`](examples/en-gb/example-b.jpg) | 409 | 114 | 523 |
| 18 | [`motorcycle`](examples/en-gb/example-f.jpg) | 471 | 63 | 534 |
| 19 | [`no_helmet`](examples/en-gb/example-b.jpg) | 2,944 | 691 | 3,635 |
| 20 | [`no_mask`](examples/en-gb/example-b.jpg) | 1,608 | 373 | 1,981 |
| 21 | [`no_safety_vest`](examples/en-gb/example-b.jpg) | 3,329 | 693 | 4,022 |
| 22 | [`person`](examples/en-gb/example-b.jpg) | 10,757 | 2,343 | 13,100 |
| 23 | [`pickup_truck`](examples/en-gb/example-e.jpg) | 385 | 64 | 449 |
| 24 | [`piling_rig`](examples/en-gb/example-d.jpg) | 188 | 24 | 212 |
| 25 | [`road_roller`](examples/en-gb/example-c.jpg) | 233 | 47 | 280 |
| 26 | [`safety_cone`](examples/en-gb/example-a.jpg) | 1,961 | 760 | 2,721 |
| 27 | [`safety_vest`](examples/en-gb/example-b.jpg) | 2,157 | 529 | 2,686 |
| 28 | [`semi_trailer`](examples/en-gb/example-e.jpg) | 259 | 43 | 302 |
| 29 | [`utility_pole`](examples/en-gb/example-c.jpg) | 917 | 141 | 1,058 |
| 30 | [`van`](examples/en-gb/example-f.jpg) | 462 | 108 | 570 |

## Annotation format

Each PNG inherits one label from its parent folder. A scene can yield several crops. Use `no_helmet`, `no_mask` or `no_safety_vest` only when the relevant area is visible. Occlusion alone cannot establish absence.

## Dataset statistics

The largest class is `person` (13,100 crops). The smallest is `asphalt_paver` (87). Report per-class recall alongside overall accuracy.

[Full report](reports/en-gb/dataset-report.pdf) · [Statistics](reports/en-gb/dataset-statistics.pdf) · [Classes](metadata/classes.csv) · [Co-occurrence](metadata/cooccurrence.csv)

### Seven-panel overview

![Seven-panel overview](charts/en-gb/dataset-statistics.png)

### Class metrics

![Class metrics](charts/en-gb/class-metrics.png)

### Class co-occurrence

![Class co-occurrence](charts/en-gb/cooccurrence-counts.png)

Group crops by split and source SHA-256 (8,647 groups). Each group counts once per class pair. Diagonal counts give the number of sources per class. Colour shows the share of the row class.

## Example gallery

### People, protective equipment and infrastructure

![Safety vest, No safety vest, No helmet, Mask, No mask, Person](examples/en-gb/example-b.jpg)

### Roadworks and civil engineering

![Asphalt paver, Road roller, Bulldozer, Utility pole](examples/en-gb/example-c.jpg)

### Heavy machinery

![Aerial work platform, Forklift, Crane, Piling rig, Loader, Concrete mixer truck, Concrete pump truck](examples/en-gb/example-d.jpg)

### Transport and emergency vehicles

![Box truck, Flatbed truck, Fire truck, Semi trailer, Pickup truck](examples/en-gb/example-e.jpg)

### Road traffic

![Bicycle, Motorcycle, Bus, Car, Van](examples/en-gb/example-f.jpg)

## Data quality and limitations

9,393 crops have a shorter side below 32 pixels. Check these labels manually and verify that no scene appears in both splits before reporting results.

## Citation

Cite the repository and record the local dataset version used.

[CHD Classify Dataset](https://github.com/yihong1120/CHD-Classify-Dataset)

[CITATION.cff](CITATION.cff)

## Sources and licence

Crops come from the CHD detection image collection. Privacy and third-party rights remain under review. No redistribution licence has been confirmed.

[LICENSE](LICENSE)

## Contributing

For a label correction, include the split, filename, current class, proposed class and reason.
