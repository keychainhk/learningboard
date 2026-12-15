# 家庭電子學習板 (CSV 版 / Android 6.0 / 1280x800 橫向)

## 檔案結構
- `index.html`：主版面與核心邏輯（自動透過 XHR 讀取同目錄 CSV 並附防快取時間戳）。
- `events.csv`：今日活動設定表（欄位：`date,time,title`）。
- `words.csv`：中文認字設定表（欄位：`image,text`，最多顯示前 4 行）。
- `math.csv`：20 以內加減數題庫（欄位：`question`，支援 `"7 + 5 = 12"` 或 `"7 + 5 = ?"` 自動計答案；若清空題目列則自動隨機出題）。
- `img/`：存放 `.png` 或 `.webp` 插圖資料夾。

## 更新方法
1. 可直接用 Excel、Google Sheets 匯出 CSV，或直接喺 GitHub 網頁版點擊編輯 `events.csv`、`words.csv`、`math.csv`。
2. **注意**：若在 Windows 用 Excel 儲存 CSV，請務必選擇 **「CSV UTF-8 (逗號分隔) (*.csv)」**，避免中文字出現亂碼。
