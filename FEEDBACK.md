# Muse / 本機監督回饋通道（FEEDBACK.md）

此檔案用於將 **Muse 的監督意見**、**使用者指示** 或 **本機審查發現的風險** 傳回給 Codex，形成雙向閉環。

## 使用規範

1. **Codex 在開始每個新里程碑或重大修改前**，必須先在 `T:\Muse-AI-progress` 執行 `git pull --rebase origin main`，並檢查本檔的「待處理指令」區（以及 GitHub Repo `tonylovekitty1314-oss/AI-` 的 Open Issues）。
2. 若有待處理項目，Codex 應在規劃與執行中回應或落實；完成後將該項目移至「已處理」區，並標註處理時間（UTC+8）與對應的里程碑編號，隨 `PROGRESS.md` 一同 commit 並 push。
3. **本檔與整個 Repo 皆為 Public（公開）**，請勿寫入任何 API Key、Token、帳密或隱私資料。

---

## 待處理指令（Pending）

- （目前無待處理項目。Muse 或使用者有新的方向調整、風險提醒或驗收要求時，請直接新增條目於此。）

---

## 已處理（Resolved）

- **2026-12-27 05:03（UTC+8）｜初始化監督設施**
  - 已建立白名單 `.gitignore`（僅允許 `.md` 紀錄檔）、雙向回饋檔 `FEEDBACK.md`，以及 `T:\新增資料夾\AGENTS.md` 與 `T:\Muse-AI-progress\AGENTS.md` 持久化規則。
