# 動機信 Landing Page（C／E 版分流）

- 網址：https://onlinecourse.der-shine.com/8steps/
- `8steps/a/`：舊 A 版連結轉址到 `8steps/`（2026/12/01 新增）
- `8steps/` 分流頁：50/50 隨機導到 `/c/` 或 `/e/`；`?v=c` / `?v=d` / `?v=e` 強制指定。之前存過 `a` 的訪客改導到 `e`。
- **c／d／e 三個資料夾放同一份檔案**（E 設計系統），頁面依網址決定版本、只顯示該版本的模組（`data-only`）。改內容時改一份，再複製到三個資料夾。
  - `/e/` E 動機信版（對照組）：診斷 → 兩條路 → 案例 → 課程
  - `/c/` C′ 真人版：E＋馬同學 YouTube 影片（點擊才載入）
  - `/d/` D′ 面試＋獎學金版：「兩條路」換成 611→60→34 漏斗、獎學金案例（羅同學 ESMT €7,000、馬同學 Wageningen）、第 8 章面試四重點；不進隨機分流，面試主題 Reels 用 `?v=d`
- 隨機分流：C′／E 各 50%
- 舊版 C／D 備份在 `../drafts/_archive_舊版CD_2026-12-01/`
- 每頁設定在檔案頂端的 `CONFIG`（試看連結、instantBonus、GA4 ID）
- `/assets/keyvisual_v2.jpg`：主視覺，slogan 改為「叩關你的歐洲」（原檔 keyvisual.jpg 保留）
- `/assets/og_v2.jpg`：分享預覽圖（取代 placeholder og.jpg）
- `/assets/banner_resources.jpg`：「買完課你可以直接開始寫」6 大資源 banner（E 版課程區使用）
- `/assets/review_h.jpg`：H 同學（侯）線上課程好評 留言截圖，頭像已換成「H」，頁面放在文字引言下方（2026/12/01）
- `/assets/banner_interview.jpg`：面試 banner（611→60→34），預留給 D′ 面試版

規格：vault 內 `projects/2026-11_Hahow動機信LandingPage/動機信LandingPage_實作Spec_v1.md`
