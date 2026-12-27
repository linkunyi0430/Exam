# DOWNLOADS1 官網公開試卷下載統計（2026-12-27）

使用者定調：官網公開的試卷下載到我們這邊提供下載，民間彙整的連回原站（民間彙整 794 筆未動）。

## 總計
- 官網公開共 476 筆：**成功下載 243 筆**（downloadUrl 已填入 data/exams.json，相對路徑 files/...），失敗 233 筆（downloadStatus=failed、downloadFailReason 已記錄）
- 答案分開檔：41 筆（answerUrl 已填，hasAnswer=true）
- 檔案：284 個檔（試卷+答案），總量約 858MB，存放 ~/workspace/exam-site/files/
- 列印品質：checked 219、unchecked 256（含失敗未取得檔案者）、poor 1（大墩108上期中包內1份PDF掃描ppi過低）
- 檢查方式：magic bytes、pdfinfo 頁數/尺寸、pdftotext 文字擷取、pdfimages ppi；checked＝可開啟、頁數>0、文字可擷取或影像≥120ppi；掃描型/Word未轉PDF/無法確認者 unchecked，逐筆 printNote 註明

## 各來源
| 來源 | 成功/總數 | 備註 |
|---|---|---|
| 永安國小（高雄） | 142/142 | 全PDF、73MiB、無答案檔、最大單檔4.1MB |
| 大墩國小（臺中） | 33/35 | 全科ZIP包、答案14筆；2筆Drive資料夾404/空 |
| 中山國小（臺北） | 20/20 | 答案17筆；3筆來源僅答案卷檔已註明 |
| 莒光國小（新北） | 16/17 | 答案10筆；1筆條目無附件；2個答案圖片檔截斷未入包已註明 |
| 明義國小（花蓮） | 10/10 | A3原卷註明A4縮放 |
| 吉安國小（花蓮） | 6/6 | A3原卷註明A4縮放 |
| 東光國小（基隆） | 5/5 | |
| 三重國小（新北） | 4/5 | 全科ZIP；115上期中資料夾空 |
| 水利國小（屏東） | 4/4 | 3–6年級共用合併檔15頁，pages為本年級頁數、printNote註明應印頁段 |
| 安和國小（新北） | 2/2 | |
| 深美國小（基隆） | 1/1 | |
| 獅湖國小（高雄） | 0/182 | 來源站 affairs.kh.edu.tw 自本機網路逾時（見下） |
| 崇德國小（高雄） | 0/44 | 同上 |
| 和順國小（臺南） | 0/1 | 官網模組不存在、要求OpenID登入 |
| 歸仁國小（臺南） | 0/1 | 內嵌Drive資料夾需登入（401） |
| 建功國小（新竹） | 0/1 | 學習扶助篩選測驗、無單一對應檔 |

## 失敗主因：高雄 affairs 站網路不通（226筆）
affairs.kh.edu.tw 與 www.kh.edu.tw 自本機出口全部20秒逾時、HTTP 000；同時間其他網站正常，研判該站對本機出口IP有防火牆/地區限制（推測未證實）。搜尋快取顯示檔案仍在，非連結失效。建議改由即時瀏覽器任務或台灣網路環境重跑這226筆（17個清單頁、結構單純）。快取顯示獅湖114-1二年級國語期末卷11.12MB，超過10MB門檻。

## 單檔過大（>10MB，14筆，皆全科ZIP）
大墩國小全科包為主，最大86.4MB（111上期末）；另三重114上期中11.9MB。逐筆 printNote 已標示。上架（推GitHub）前建議評估：GitHub單檔100MB上限雖未超，但總量858MB推送與Pages流量沉重，建議拆包（逐年級科目PDF）或改放使用者主機/Drive公開連結。

## 映射檔
data/downloads-map-a.json（高雄affairs）、-b（永安）、-c（北部+臺中）、-d（東部+南部其他），每筆含 id/downloadUrl/answerUrl/pages/fileFormat/fileSize/printQuality/printNote/status/failReason。
