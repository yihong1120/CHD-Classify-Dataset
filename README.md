# YOLO26 分類資料集

這個專案整理施工場景的分類裁圖與審查流程。影像與審查資料留在本機，GitHub 用於版本管理專案文件。

| 路徑 | 內容 |
|---|---|
| `staging/train/` | 前段分類裁圖，依類別分目錄 |
| `tail_review/staging/val/` | 尾段驗證候選裁圖，依類別分目錄 |
| `metadata/` | 裁圖索引、來源與場景分組 |
| `tail_review/` | 尾段審查腳本與紀錄 |
| `docs/REVIEW_HISTORY.md` | 原始審查歷程 |
| `ANNOTATION_GUIDELINES.md` | 本機標註規範 |
| `verify.py` | 對照 Detect 原圖驗證裁圖 |

兩個暫存分割尚待整併。正式訓練前須以同一來源或同場景為單位切分，再確認訓練集與驗證集的場景分組互斥。

既有驗證腳本會以工作目錄的 `../yolo26_detect_dataset` 為原圖來源。原始 Detect 資料集保留在來源專案，目前可在來源專案的分類資料集目錄執行既有驗證。
