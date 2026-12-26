# Gemini 角色工作室進度

**里程碑 03 · 服裝 LoRA 第 480 步階段檔已核對**　｜　2026-12-27 05:02（UTC+8）

目前任務是追蹤 Gemini 角色在不同視角下的一致性，並區分工作室已採用的模型與仍在測試的候選版本。本次只讀取既有設定、訓練紀錄和驗收結果，沒有啟動訓練或生圖。

## 已完成

- 已從 GitHub 讀回首份紀錄，內容與本機逐字相符。獨立的 Git 工作目錄已追蹤 `origin/main`。
- 核對兩套 ComfyUI 工作流。底模、文字編碼器和 VAE 都在本機，4 個使用中的 LoRA 與 8 張範例 PNG 的 SHA-256 均與專案記錄相符。
- 既有 Anima 角色 LoRA V2 訓練已完成 600 步，每 120 步保存一版，共 5 個候選版本。工作室預設仍使用 Anima V1。

## 正在做與下一步

- **正在做**　Anima 服裝 LoRA 訓練已達 489/600 步。已核對第 120、240、360、480 步的 4 份階段檔。底模為 Anima Base v1.0，rank 32。每份檔案的 840 個張量，其形狀、資料型別推算的大小、起訖位置與檔案長度相符。成圖品質尚未驗收。
- **下一步**　確認服裝訓練完成與各階段檔案完整性，再以同一組種子和視角比較候選版本。保留目前預設，等角色特徵和服裝都通過再決定是否切換。
- **同步**　此後每個里程碑更新本檔，逐次提交並推送到 `main`，以遠端提交紀錄確認送達。這是公開 repo，只提交進度文字，排除模型權重、圖片、資料集、原始日誌、壓縮檔及憑證。

## 問題與限制

既有驗收表 `GeminiStudio/checks/review.json` 有 29 筆。下表只計算角色特徵符合的張數（`identity_ok`），不代表服裝、動作和構圖也通過。兩組樣本數不同，重測的 5 張另計。

| 工作流 | 首輪正面 | 首輪純側臉 | 閉眼及背面 | 選樣重測 |
| --- | ---: | ---: | ---: | ---: |
| Anima Base v1.0 | 5/6 | 1/6 | 2/2 | 3/5 |
| MOSS SFT | 4/4 | 0/6 | 未測 | 未測 |

- 純側臉容易露出遠側眼睛或額外的人耳。MOSS 的遮耳新詞尚未重測。Anima 首輪也有橘紅外套變藍的情況。
- **同步權限已解決**　GitHub 連接器只能讀取這個 repo。改用已授權的本機 Git 推送，並從 GitHub 讀回驗證。目前沒有同步阻塞。

## 硬體、選型假設與決策理由

| 項目 | 已確認的設定 | 判斷依據與適用範圍 |
| --- | --- | --- |
| GPU 與 VRAM | NVIDIA GeForce RTX 5080，16 GB 級，`nvidia-smi` 回報總量 16,303 MiB | Anima 角色 V2 既有訓練紀錄為 PyTorch 2.10.0+cu128，峰值已分配顯存 5,937 MiB、峰值保留 6,968 MiB。兩者不能相加。這次紀錄只支持相同設定下的單項任務。 |
| 主要生圖模型 | Anima Base v1.0，搭配 Qwen3 0.6B、Qwen Image VAE，角色／畫風 LoRA 均為 Anima V1，強度 0.90／0.65 | 沿用工作室預設。使用 kohya-ss/sd-scripts 的 `networks.lora_anima`，針對 Anima 影像主幹訓練。批次 1、BF16、梯度檢查點及快取可降低顯存需求。 |
| 對照生圖模型 | MOSS Image SFT INT8 ConvRot，搭配 Qwen3.5 9B INT8、FLUX.2 VAE，角色／畫風 LoRA 均為 MOSS V2，強度 0.80／0.55 | 既有設定用 sd-scripts 的 `moss_image_train_network.py` 和 `networks.lora_generic`，指定 MOSS 底模，採用量化與文字編碼器分塊換入換出。已有本機出圖紀錄。 |

**相容性假設**　兩套工作流都透過 ComfyUI 的 `LoraLoaderModelOnly` 把 LoRA 掛到對應的影像模型。訓練目標層和張量形狀須與底模一致，因此兩套 LoRA 分開使用。單次訓練的顯存紀錄不足以保證同時生圖與訓練能順利執行，後續按順序使用 GPU。

**查核依據**　工作室的 `identity.py`、`graphs.json`、`runtime.py`、`sample-hashes.json` 和驗收表，以及本機訓練設定、`train.json`、`checkpoints.json` 與服裝訓練日誌。

## 里程碑紀錄

| 時間（UTC+8） | 完成事項 | 本次提交的檔案 |
| --- | --- | --- |
| 2026-12-27 05:02 | 03 · 確認第 480 步已保存，核對 4 份階段檔共 3,360 個張量的儲存位置和大小 | 更新 `PROGRESS.md` |
| 2026-12-27 05:00 | [02 · 驗證 GitHub 同步](https://github.com/tonylovekitty1314-oss/AI-/commit/30523ba9223dbfd658214869cabfc07d1929bf2f)，確認 3 份服裝 LoRA 階段檔的檔頭和長度 | 更新 `PROGRESS.md` |
| 2026-12-27 04:58 | [01 · 建立基準紀錄](https://github.com/tonylovekitty1314-oss/AI-/commit/c93aa4c6bba6f23bd7b40fef79641ba0bb87e426)，核對 GPU、工作流、LoRA 與既有驗收結果 | 新增 `PROGRESS.md` |

原專案沒有因本次同步而新增或修改檔案。既有訓練自行產生的檔案皆留在本機。
