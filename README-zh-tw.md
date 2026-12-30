<p align="center">
  <a href="README.md">English (UK)</a> · <a href="README-fr.md">Français</a> · <strong>繁體中文</strong>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a><br>
  <a href="https://github.com/yihong1120/CHD-Detect-Dataset/blob/main/README-zh-tw.md">Detect</a> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-zh-tw.md">Pose</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-zh-tw.md">Segment</a> · <strong>Classify</strong> · <a href="https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-zh-tw.md">OBB</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-zh-tw.md">Semantic</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-zh-tw.md">Depth</a>
</p>

<h1 align="center">CHD Classify Dataset</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25780367"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25780367.svg" alt="所有版本的 Zenodo DOI"></a>
  <a href="#標註格式"><img src="https://img.shields.io/badge/YOLO-Classify-0069B4" alt="YOLO Classify 標註格式"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Classification"><img src="https://img.shields.io/badge/Hugging%20Face-YOLO26-FFD21E?logo=huggingface" alt="Hugging Face 上的 YOLO26 模型"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Classification/blob/main/BENCHMARKS.md"><img src="https://img.shields.io/badge/%E9%A9%97%E8%AD%89%E7%B5%90%E6%9E%9C-15%20%E7%B5%84-5156B8" alt="YOLO26 的 15 組驗證結果"></a>
  <a href="#來源與授權"><img src="https://img.shields.io/badge/%E5%8E%9F%E5%89%B5%E5%85%A7%E5%AE%B9-CC%20BY%204.0-00765A?logo=creativecommons&amp;logoColor=white" alt="原創內容的 CC BY 4.0 授權與第三方素材的適用範圍"></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/%E5%BC%95%E7%94%A8-CFF-35516D" alt="資料集的 CFF 引用檔"></a>
</p>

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

[下載資料集 (OneDrive)](https://1drv.ms/u/c/fe8347250d266d29/IQBhF-LTyKpLTZLfaRiCAx79AbXC_SSnKI6Qzs3AUbaR2Xk?e=tRtaAX) · [YOLO26 模型 (Hugging Face)](https://huggingface.co/yihong1120/Construction-Hazard-Classification) · [評測結果](https://huggingface.co/yihong1120/Construction-Hazard-Classification/blob/main/BENCHMARKS.md)

存取連結可能需要權限。評測使用原始驗證集，比較 5 個 PyTorch 權重與 10 個 TensorRT 引擎。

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

請引用實際使用的版本。[通用 DOI](https://doi.org/10.5281/zenodo.25780367) 涵蓋所有版本，以下範例引用 [v1.0.0 的 DOI](https://doi.org/10.5281/zenodo.25780368)。Zenodo 封存的是 GitHub 儲存庫。若從 OneDrive 下載完整資料集，請在研究方法中一併記錄下載日期。[引用資料檔](./CITATION.cff)

**BibTeX**

```bibtex
@misc{chd_classify_dataset,
  author    = {{yihong1120}},
  title     = {{CHD Classify Dataset}},
  year      = {2026},
  publisher = {Zenodo},
  version   = {v1.0.0},
  doi       = {10.5281/zenodo.25780368},
  url       = {https://doi.org/10.5281/zenodo.25780368}
}
```

**建議引用格式（APA）**

> yihong1120. (2026). *CHD Classify Dataset* (Version 1.0.0) [GitHub repository archive]. Zenodo. <https://doi.org/10.5281/zenodo.25780368>

若也使用了 [Construction Hazard Detection 軟體](https://github.com/yihong1120/Construction-Hazard-Detection#citation)，請另行引用實際使用的軟體版本。[Zenodo DOI](https://doi.org/10.5281/zenodo.25186297) 僅對應主程式 v6.0.0。

## 來源與授權

PNG 裁圖來自本機 CHD 偵測影像集，類別由上一層資料夾決定。原圖的署名與授權仍待查核。

### 開放授權

團隊有權授權的原創內容採用 **[創用 CC 姓名標示 4.0 國際（CC BY 4.0）](LICENSE)**。適用範圍包括本儲存庫及下載包中的文件、分類標籤、類別定義、統計圖表及報告。

你可以分享、修改及商業使用這些內容。分享原作或改作時，請註明作者與來源、附上[授權連結](https://creativecommons.org/licenses/by/4.0/)，並標示是否修改。詳見[繁體中文授權摘要](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)。

**署名範例**（以未修改的內容為例）

> [CHD Classify Dataset](https://github.com/yihong1120/CHD-Classify-Dataset)，yihong1120，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，未修改。

### 第三方素材

原始影像及其裁切圖、示例圖與報告中的第三方影像，以及上游標註，均不在本專案的 CC BY 4.0 授權範圍內。使用或散布含有這些素材的檔案前，請先確認各自的授權與署名要求。

## 參與貢獻

請透過 [Issues](https://github.com/yihong1120/CHD-Classify-Dataset/issues) 回報問題，附上版本、檔名與建議修正。若為錯標，請補充分割與類別編號。若能追溯來源，請附上網址、版本及授權資訊。

[回到頁首](#chd-classify-dataset) · [物件類別](#物件類別) · [Detect](https://github.com/yihong1120/CHD-Detect-Dataset/blob/main/README-zh-tw.md) · [Pose](https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-zh-tw.md) · [Segment](https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-zh-tw.md) · [OBB](https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-zh-tw.md) · [Semantic](https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-zh-tw.md) · [Depth](https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-zh-tw.md)
