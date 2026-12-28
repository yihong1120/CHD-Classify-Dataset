<p align="center">
  <a href="README.md">English (UK)</a> · <a href="README-fr.md">Français</a> · <strong>繁體中文</strong>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a> · <a href="https://github.com/yihong1120/CHD-Detect-Dataset/blob/main/README-zh-tw.md">Detect 物件偵測</a> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-zh-tw.md">Pose 姿態估計</a> · <strong>Classify 影像分類</strong><br>
  <a href="https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-zh-tw.md">OBB 旋轉框</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-zh-tw.md">Segment 實例分割</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-zh-tw.md">Semantic 語意分割</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-zh-tw.md">Depth 單目深度估測</a>
</p>

<h1 align="center">CHD Classify Dataset</h1>

<p align="center">
  用於 <code>YOLO Classify</code> 的工地影像分類資料集，涵蓋人員、防護裝備、施工機具與道路車輛。
</p>

<p align="center">
  <strong>46,232</strong> 張 PNG 裁圖 · <strong>31</strong> 個類別 · <strong>37,658</strong> 張訓練圖 · <strong>8,574</strong> 張驗證圖
</p>

<p align="center">
  <a href="#快速開始">快速開始</a> · <a href="#物件類別">物件類別</a> · <a href="#標註格式">標註格式</a> · <a href="#資料集統計">資料集統計</a> · <a href="#範例圖庫">範例圖庫</a> · <a href="#資料品質與限制">資料品質與限制</a> · <a href="#引用方式">引用方式</a> · <a href="#來源與授權">來源與授權</a>
</p>

## 標註範例

![挖掘機, 傾卸車, 安全帽, 交通錐](examples/zh-tw/example-a.jpg)

## 快速開始

Git 儲存庫只收錄範例圖。將本機完整資料夾放在 README 同一層，從該目錄執行以下指令。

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

### 核對資料分割

```bash
diff <(ls -1 train) <(ls -1 val)
find train -name '*.png' | wc -l  # 37658
find val -name '*.png' | wc -l    # 8574
```

### 訓練模型

```bash
python3 -m pip install ultralytics
yolo classify train model=yolo26n-cls.pt data="$PWD" imgsz=224 epochs=100
```

## 物件類別

編號依類別目錄字母順序排列。表中數量以裁圖為單位。

| ID | 類別 | 訓練 | 驗證 | 合計 |
|---:|---|---:|---:|---:|
| 0 | [`aerial_work_platform`](examples/zh-tw/example-d.jpg) | 529 | 86 | 615 |
| 1 | [`asphalt_paver`](examples/zh-tw/example-c.jpg) | 75 | 12 | 87 |
| 2 | [`bicycle`](examples/zh-tw/example-f.jpg) | 506 | 87 | 593 |
| 3 | [`box_truck`](examples/zh-tw/example-e.jpg) | 177 | 25 | 202 |
| 4 | [`bulldozer`](examples/zh-tw/example-c.jpg) | 202 | 35 | 237 |
| 5 | [`bus`](examples/zh-tw/example-f.jpg) | 445 | 66 | 511 |
| 6 | [`car`](examples/zh-tw/example-f.jpg) | 2,016 | 442 | 2,458 |
| 7 | [`concrete_mixer_truck`](examples/zh-tw/example-d.jpg) | 415 | 149 | 564 |
| 8 | [`concrete_pump_truck`](examples/zh-tw/example-d.jpg) | 172 | 24 | 196 |
| 9 | [`crane`](examples/zh-tw/example-d.jpg) | 633 | 131 | 764 |
| 10 | [`dump_truck`](examples/zh-tw/example-a.jpg) | 851 | 301 | 1,152 |
| 11 | [`excavator`](examples/zh-tw/example-a.jpg) | 1,158 | 384 | 1,542 |
| 12 | [`fire_truck`](examples/zh-tw/example-e.jpg) | 332 | 47 | 379 |
| 13 | [`flatbed_truck`](examples/zh-tw/example-e.jpg) | 194 | 52 | 246 |
| 14 | [`forklift`](examples/zh-tw/example-d.jpg) | 453 | 55 | 508 |
| 15 | [`helmet`](examples/zh-tw/example-a.jpg) | 2,832 | 585 | 3,417 |
| 16 | [`loader`](examples/zh-tw/example-d.jpg) | 588 | 100 | 688 |
| 17 | [`mask`](examples/zh-tw/example-b.jpg) | 409 | 114 | 523 |
| 18 | [`motorcycle`](examples/zh-tw/example-f.jpg) | 471 | 63 | 534 |
| 19 | [`no_helmet`](examples/zh-tw/example-b.jpg) | 2,944 | 691 | 3,635 |
| 20 | [`no_mask`](examples/zh-tw/example-b.jpg) | 1,608 | 373 | 1,981 |
| 21 | [`no_safety_vest`](examples/zh-tw/example-b.jpg) | 3,329 | 693 | 4,022 |
| 22 | [`person`](examples/zh-tw/example-b.jpg) | 10,757 | 2,343 | 13,100 |
| 23 | [`pickup_truck`](examples/zh-tw/example-e.jpg) | 385 | 64 | 449 |
| 24 | [`piling_rig`](examples/zh-tw/example-d.jpg) | 188 | 24 | 212 |
| 25 | [`road_roller`](examples/zh-tw/example-c.jpg) | 233 | 47 | 280 |
| 26 | [`safety_cone`](examples/zh-tw/example-a.jpg) | 1,961 | 760 | 2,721 |
| 27 | [`safety_vest`](examples/zh-tw/example-b.jpg) | 2,157 | 529 | 2,686 |
| 28 | [`semi_trailer`](examples/zh-tw/example-e.jpg) | 259 | 43 | 302 |
| 29 | [`utility_pole`](examples/zh-tw/example-c.jpg) | 917 | 141 | 1,058 |
| 30 | [`van`](examples/zh-tw/example-f.jpg) | 462 | 108 | 570 |

## 標註格式

每張 PNG 以所在資料夾為唯一標籤。同一場景可裁出多張圖。只有頭部、口鼻或軀幹清楚可見時，才能分別判斷 `no_helmet`、`no_mask` 或 `no_safety_vest`。遮擋本身不足以判定未穿戴。

## 資料集統計

最多的 `person` 有 13,100 張，最少的 `asphalt_paver` 只有 87 張。評估時建議同時列出整體準確率與各類別召回率。

[完整報告](reports/zh-tw/dataset-report.pdf) · [統計概覽](reports/zh-tw/dataset-statistics.pdf) · [類別資料](metadata/classes.csv) · [共現矩陣](metadata/cooccurrence.csv)

### 七圖統計概覽

![七圖統計概覽](charts/zh-tw/dataset-statistics.png)

### 各類別統計

![各類別統計](charts/zh-tw/class-metrics.png)

### 類別共現

![類別共現](charts/zh-tw/cooccurrence-counts.png)

按分割與來源原圖 SHA-256 分組，共 8,647 組。每組對同一類別組合只計一次。對角線是各類別的來源組數，色深表示占該列來源組數的比例。

## 範例圖庫

### 人員、防護裝備與基礎設施

![反光背心, 未穿反光背心, 未戴安全帽, 口罩, 未戴口罩, 人員](examples/zh-tw/example-b.jpg)

### 道路與土木工程

![瀝青鋪路機, 壓路機, 推土機, 電線桿](examples/zh-tw/example-c.jpg)

### 重型機具

![高空作業平台, 堆高機, 起重機, 打樁機, 裝載機, 混凝土攪拌車, 混凝土泵車](examples/zh-tw/example-d.jpg)

### 運輸與緊急車輛

![廂式貨車, 平板貨車, 消防車, 半拖車, 皮卡車](examples/zh-tw/example-e.jpg)

### 道路交通

![自行車, 機車, 公車, 汽車, 廂型車](examples/zh-tw/example-f.jpg)

## 資料品質與限制

9,393 張裁圖的短邊小於 32 像素。這些標籤仍待人工複核，發表結果前也需確認訓練集與驗證集沒有共用場景。

## 引用方式

引用時請附上儲存庫連結與使用的本機資料版本。

[CHD Classify Dataset](https://github.com/yihong1120/CHD-Classify-Dataset)

[CITATION.cff](CITATION.cff)

## 來源與授權

裁圖來自 CHD 偵測資料集的原始影像。隱私與第三方權利仍待審查，目前尚未確認再散布授權。

[LICENSE](LICENSE)

## 參與貢獻

回報錯標時，請提供訓練或驗證分割、檔名、目前類別、建議類別與原因。
