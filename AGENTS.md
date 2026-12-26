# Muse 監督同步規則（進度 Repo 專用）

本目錄（本機進度目錄）是對應 GitHub Repo `tonylovekitty1314-oss/AI-`（`main` 分支）的**純文字進度與監督紀錄庫**，供 Muse 每 30 分鐘自動檢查並評估方向與風險。

## 必要規則

1. **每次動工前先拉取並讀取回饋**：
   - 在開始新里程碑前，先於本目錄執行 `git pull --rebase origin main`。
   - 讀取 `FEEDBACK.md` 的「待處理指令（Pending）」區（若環境支援 GitHub 工具，也檢查 `tonylovekitty1314-oss/AI-` 的 Open Issues）。
2. **每個里程碑完成後必須更新並推送**：
   - 更新 `PROGRESS.md`，包含：
     - 時間戳（UTC+8）與里程碑編號
     - 目前任務、已完成、正在做與下一步
     - 問題、風險與驗收數據（區分預設版本與候選版本）
     - 明確註明硬體與選型假設（GPU 型號與 VRAM、底模、文字編碼器、VAE、LoRA 框架與強度、相容性限制）
     - 本次改動檔案摘要
   - 若已處理 `FEEDBACK.md` 中的待辦項目，將其移至「已處理（Resolved）」區。
   - 執行 `git add PROGRESS.md FEEDBACK.md`、`git commit` 並 `git push origin main`。
3. **嚴格禁止洩漏與大檔上傳（Repo 為 Public）**：
   - 絕對不可將模型權重（`.safetensors` / `.ckpt` / `.pt` / `.bin`）、圖片（`.png` / `.jpg` / `.webp`）、壓縮檔（`.zip`）、訓練資料集、原始日誌或任何金鑰 / Token / 憑證複製到本目錄，也**絕對不可使用 `git add -f` 繞過 `.gitignore`**。
   - 原專案檔案保留在原專案目錄，不要把原專案程式碼直接搬進本目錄。
   - **禁止在公開 Repo 的 `.md` 檔案中寫入本機磁碟機絕對路徑**，一律以「本機進度目錄」「原專案目錄」等通用描述代替。
