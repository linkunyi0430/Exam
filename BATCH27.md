# BATCH27（2026-12-31，本機累積）

只在本機 `~/workspace/exam-site` 累積，未推 GitHub、未上傳 Drive。
未改 `index.html`／UI，未更新更新狀態日期（`data/meta.json` 未動，
推送時才同步更新 meta 與頁面「更新狀態」日期）。推送等使用者 cue。
合併前備份：`~/workspace/goals/goal-2/hidden_files/batch-2026-12-31/exams-before-batch27.json`

## 本批實際新增 8 筆

本機上架數 8,796 → 8,804 份（總筆數 8,852、封存 48 份不顯示）。
新筆 id 為 `batch27-001`～`batch27-008`，`status` 皆正確標 `published`。

- 清單 `rows_ani_increment.txt` 8 筆：南投縣名間國小 114 學年度
  下學期數學，三、四、五、六年級期中考與期末考各 4 筆，皆附答案
  （`hasAnswer` true，試卷與答案皆直達 PDF）。出版社清單明示：
  康軒 6、南一 2。
- 去重：試卷／答案 URL 與既有全站比對重複 0 筆；語意鍵
  （縣市＋校名＋學年度＋學期＋年級＋科目＋考試別）重複 0 筆
  （既有名間為 113 上期中 4 筆與 114 上期中／期末 8 筆，本批為 114 下）。
- 來源依規則顯示「網路公開資料收集」（`sourceName` 填該字樣、
  `sourceType` 為民間彙整，不顯示彙整站名稱）。

## 稽核

- status 無空白：published 8,804、archived 48，合計 8,852。
- 本批 8 筆 id 與 downloadUrl 互不重複、且不與既有重複；
  全站既有重複 id 1 組與 published 重複 downloadUrl 1 組為舊資料，
  本批未新增。
- maiyajiaoan 0 筆、何嘉仁出版社 0 筆、科目「英文」0 筆（一律「英語」）。
- 出版社（全站總筆數口徑）：康軒 2,084、南一 1,561、翰林 1,252、
  未標示 3,955。

## 下一步

1. 等使用者 cue 後一批推 GitHub 並備份 Drive，推送時同步更新
   `data/meta.json` 日期與頁面「更新狀態」日期。
