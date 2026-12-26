# Gemini 角色工作室進度

**里程碑 04 · 服裝 LoRA 完成 600 步訓練，待成圖驗收**　｜　2026-12-27 05:06（UTC+8）

**目前任務**　追蹤 Gemini 角色、服裝與畫風 LoRA 的訓練及驗收。工作室維持 Anima Base v1.0 搭配角色和畫風 V1，尚未加入獨立服裝 LoRA。這次同步只查核既有工作，沒有啟動訓練或改動預設。

## 已完成

- **服裝候選版**　Anima 服裝 LoRA V1 完成 600/600 步，訓練程序耗時約 13 分 23 秒。第 120、240、360、480、600 步的 5 份階段檔和 1 份最終檔，檔案大小及 SHA-256 全部符合本機清單。每份為 rank 32，含 280 層、840 個張量，儲存位置和長度檢查通過。
- 核對兩套 ComfyUI 工作流。底模、文字編碼器和 VAE 都在本機，4 個使用中的 LoRA 與 8 張範例 PNG 的 SHA-256 均與專案記錄相符。
- 既有 Anima 角色 LoRA V2 訓練已完成 600 步，每 120 步保存一版，共 5 個候選版本。工作室預設仍使用 Anima V1。

## 正在做與下一步

- **正在做**　既有流程已接著啟動 Anima 畫風 LoRA V2 訓練，目標 600 步。角色 V2 和服裝 V1 都還是候選版本。
- **下一步**　畫風訓練完成後先核對階段檔。建議固定種子和視角，分別測試角色、服裝及畫風，再測試疊加效果。要逐張驗收眼色、星飾、可見耳朵和服裝顏色，才能決定是否更換預設。
- **同步**　此後每個里程碑更新本檔，逐次提交並推送到 `main`，以遠端提交紀錄確認送達。這是公開 repo，只提交進度文字，排除模型權重、圖片、資料集、原始日誌、壓縮檔及憑證。

## 問題與限制

以下是目前工作室版本的基準資料。新服裝 LoRA 尚未驗收，不可沿用此表作為其成績。

既有驗收表 `GeminiStudio/checks/review.json` 有 29 筆。下表只計算角色特徵符合的張數（`identity_ok`），不代表服裝、動作和構圖也通過。兩組樣本數不同，重測的 5 張另計。

| 工作流 | 首輪正面 | 首輪純側臉 | 閉眼及背面 | 選樣重測 |
| --- | ---: | ---: | ---: | ---: |
| Anima Base v1.0 | 5/6 | 1/6 | 2/2 | 3/5 |
| MOSS SFT | 4/4 | 0/6 | 未測 | 未測 |

- 純側臉容易露出遠側眼睛或額外的人耳。MOSS 的遮耳新詞尚未重測。Anima 首輪也有橘紅外套變藍的情況。
- **同步權限已解決**　GitHub 連接器只能讀取這個 repo。改用已授權的本機 Git 推送，並從 GitHub 讀回驗證。目前沒有同步阻塞。[回饋檔](FEEDBACK.md) 與 [GitHub Issues](https://github.com/tonylovekitty1314-oss/AI-/issues) 均無待辦。

## 硬體、選型假設與決策理由

| 項目 | 已確認的設定 | 判斷依據與適用範圍 |
| --- | --- | --- |
| GPU 與 VRAM | NVIDIA GeForce RTX 5080，16 GB 級，`nvidia-smi` 回報總量 16,303 MiB | PyTorch 2.10.0+cu128 實測顯存峰值（已分配／已保留）為角色 V2 5,937／6,968 MiB、服裝 V1 5,939／6,604 MiB。兩項指標有重疊，不能相加。 |
| 主要生圖模型 | Anima Base v1.0，搭配 Qwen3 0.6B、Qwen Image VAE，角色／畫風 LoRA 均為 Anima V1，強度 0.90／0.65 | 沿用工作室預設。使用 kohya-ss/sd-scripts 的 `networks.lora_anima`，針對 Anima 影像主幹訓練。批次 1、BF16、梯度檢查點及快取可降低顯存需求。 |
| 對照生圖模型 | MOSS Image SFT INT8 ConvRot，搭配 Qwen3.5 9B INT8、FLUX.2 VAE，角色／畫風 LoRA 均為 MOSS V2，強度 0.80／0.55 | 既有設定用 sd-scripts 的 `moss_image_train_network.py` 和 `networks.lora_generic`，指定 MOSS 底模，採用量化與文字編碼器分塊換入換出。已有本機出圖紀錄。 |

**相容性假設**　兩套工作流都透過 ComfyUI 的 `LoraLoaderModelOnly` 把 LoRA 掛到對應的影像模型。訓練目標層和張量形狀須與底模一致，因此兩套 LoRA 分開使用。單次訓練的顯存紀錄不足以保證同時生圖與訓練能順利執行，後續按順序使用 GPU。

**查核依據**　工作室的 `identity.py`、`graphs.json`、`runtime.py`、`sample-hashes.json` 和驗收表，以及本機訓練設定、`train.json`、`checkpoints.json` 與服裝訓練日誌。

## 里程碑紀錄

| 時間（UTC+8） | 完成事項 | 本次提交的檔案 |
| --- | --- | --- |
| 2026-12-27 05:06 | 04 · 確認服裝訓練完成，核對 6 份檔案與顯存紀錄，保留既有預設 | 更新 `PROGRESS.md` |
| 2026-12-27 05:02 | [03 · 確認第 480 步已保存](https://github.com/tonylovekitty1314-oss/AI-/commit/9b229de51f59e1d2c7693e8e47d309ac0937fcac)，核對 4 份階段檔共 3,360 個張量的儲存位置和大小 | 更新 `PROGRESS.md` |
| 2026-12-27 05:00 | [02 · 驗證 GitHub 同步](https://github.com/tonylovekitty1314-oss/AI-/commit/30523ba9223dbfd658214869cabfc07d1929bf2f)，確認 3 份服裝 LoRA 階段檔的檔頭和長度 | 更新 `PROGRESS.md` |
| 2026-12-27 04:58 | [01 · 建立基準紀錄](https://github.com/tonylovekitty1314-oss/AI-/commit/c93aa4c6bba6f23bd7b40fef79641ba0bb87e426)，核對 GPU、工作流、LoRA 與既有驗收結果 | 新增 `PROGRESS.md` |

本次進度同步沒有修改原專案。訓練程序產生的 5 份階段檔、最終權重、`train.json`、`checkpoints.json` 及日誌全部留在本機。
