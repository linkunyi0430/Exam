# DOWNLOADS3 官網試卷檔上傳 Google Drive

日期：2026-12-27
決定：使用者定調官網試卷檔放 Google Drive，網站下載連過去。

## 結果
- Drive「國小考試卷資料庫」下建立子資料夾「試卷檔案」，已設定 anyone with link reader 公開分享（檔案繼承資料夾權限，家長點連結可直接下載）。
- 本機 files/ 共 284 個試卷/答案檔（約 858MB）全數上傳成功，失敗 0。
- 檔名對 Drive file id 對照表：data/drive-files-map.json（284 筆）。
- exams.json 更新：243 筆 downloadUrl、41 筆 answerUrl 由相對路徑 files/... 換成 https://drive.google.com/uc?export=download&id=... 格式；原相對路徑保留於 localPath / answerLocalPath 欄位。
- 抽查下載連結回應正常（303 導向檔案）。
- 未推 GitHub（parent 批次處理）。

## 備註
- 上傳腳本 upload_drive.py 可重跑（依 drive-files-map.json 跳過已上傳）。
- 本機 files/ 仍保留，之後可視需要清理或留作備份。
