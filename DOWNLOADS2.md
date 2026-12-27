# DOWNLOADS2 民間彙整試卷直達下載連結

日期：2026-12-27。使用者定調：民間彙整改一鍵直達下載、不用跳頁找；不下載檔案回本站、不繞付費/登入牆。
結果寫 `data/exams-direct-links.json`（以試卷 id 為鍵，值含 directDownloadUrl、directAnswerUrl、directImageUrls、status、note），未改 `data/exams.json`（避免與官網公開下載批次衝突），合併時依 id 填入即可。未推 GitHub、未上傳 Drive。

## 總計（民間彙整 794 筆）

- found（單一檔案直達）：499 筆，其中 490 筆另有答案直達連結
- images_only（逐頁圖片直達）：225 筆，共 621 張 webp（每卷 2–6 張）
- not_found：68 筆，保留原站連結
- login_required：2 筆

## 各來源

### 百世 aniMath（487 筆）：found 485、not_found 2
清單頁 https://www.animath.com.tw/freewabao 單頁載入全部條目，試卷/解答直連在 HTML data-pdf 屬性（CloudFront PDF，試卷 blank_*.pdf、解答 answer_*.pdf 分開），只發 1 次 GET 解析 1,231 組條目，標題正規化對照。抽查 8 個連結 HEAD 皆 200 application/pdf；未逐一驗證全部 970 個連結。
not_found：ntpc2-200（原標題未標年級/版本，清單頁 4 筆候選無法判定，未臆測）、tp-064（清單頁查無，疑原建檔標題有誤或已下架）。
central-006 清單頁同名重複 2 筆，取較晚建立者，另一筆連結記於 note。

### maiyajiaoan 麥芽教案（227 筆）：images_only 225、login_required 2
逐卷頁只有逐頁圖片（/d/file/ webp），無公開單一 PDF/Word 直達，答案如有含在圖片內未逐卷判讀。站方「下載」入口需登入（實測顯示請先登入後再下載檔案），未繞牆，入口 URL 記於每筆 note。login_required：central-118、central-123。621 張圖片 URL 未逐一驗證存活/清晰度（robots 禁止爬 /d/，只記錄頁面連結）。

### 其他（80 筆）：found 14、not_found 66
- Hugging Face 鏡像 14/14 found：sourceUrl 本身即 PDF 直達（HEAD 200），另 5 筆同路徑 Answer.pdf 存在填 directAnswerUrl（合併時可去除 etag 參數僅留 download=true，已驗證可用）。
- woqu 0/43：逐題線上拆解呈現，無檔案下載（站型確認後統一標記，未逐筆開 43 頁）。
- 阿摩 0/14：線上測驗，題目/解答部分在登入/權限牆後，未繞牆。
- Scribd 0/4：僅線上閱覽，官方下載需登入/訂閱，未繞牆。
- 公開 Google Drive 資料夾 0/5：未登入請求回 HTTP 404，疑權限已變更或移除，搜尋快取曾列檔案名（記於 note）；需登入狀態/即時瀏覽器再確認。

## 合併建議
- found 筆：卡片按鈕直接連 directDownloadUrl（答案連 directAnswerUrl），保留原始出處連結。
- images_only 筆：以逐頁圖片組呈現/列印，或連回原站；單一檔案需登入原站取得，待使用者決定。
- not_found/login_required：維持前往原站按鈕。
- 授權狀態不變：民間彙整、授權未明，僅索引連回原出處；未下載內容，列印品質與答案對應未核對。
