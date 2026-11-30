# WP 台灣週報 · 第 15 期

**出刊日：** 2026-11-30

本週重點：WordPress 7.2 推出 RC3，正式版仍預定 12/8；核心團隊確認 7.2 完整相容 PHP 8.6，並提醒外掛作者檢查四個變動。依 WordPress.org 的 PHP 統計，PHP 8.2 以下合計約占 53%，而 8.2 的安全支援將在 12/31 結束。台灣金流外掛 RY Tools 新增防偽造通知機制；活動方面，台北今晚有小聚，新竹與桃園的 12 月場次已開放報名。

---

## 本週熱點

### WordPress 7.2 RC3 出爐，正式版維持 12/8

7.2 RC3 於 11/24 釋出。RC2 沒有單獨發布，因為 7.1.5 的安全修正同步併入了 7.2 RC2。RC3 的內容以修正為主：客戶端媒體處理、導覽選單項目數量過期、HTML 與修訂中繼資料處理、郵件標頭強化、字型上傳相容性，以及大型網站上隨機內容轉址的效能。外掛與佈景主題作者請在這個階段收尾測試，並把 readme 的「Tested up to」改成 7.2。

7.2 預定 12/8 釋出，官方也宣布當天 UTC 16:00（台北時間 12/9 凌晨 0:00）有 YouTube 直播。新功能包括新預設佈景主題 Ipsum、網站內的 `/random` 隨機文章入口、Notes 的表情符號回應，以及重新設計的後台圖示。

→ [原文（7.2 RC3）](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/)
→ [原文（7.2 發布直播公告）](https://wordpress.org/news/2026/11/7-2-release-celebration/)

### WordPress 7.2 完整相容 PHP 8.6，外掛作者要檢查四件事

PHP 8.6 於 11/19 發布。核心團隊在 11/23 說明：目前已知的相容問題都已解決，7.2 自 Beta 5 起完整相容 PHP 8.6，最低支援的 PHP 版本維持 7.4，過去的「beta 支援」標示也已取消。核心相容不等於外掛相容，外掛與佈景主題作者需要檢查：

- **TrueType 字型 MIME：** PHP 8.6 會把 `.ttf` 回報為 `font/ttf`，原本是 `font/sfnt`。程式若只檢查 `font/sfnt`，要一併接受 `font/ttf`。
- **自訂 stream wrapper：** PHP 8.6 在串流沖刷失敗時，`fclose()`、`file_put_contents()`、`copy()` 會回傳 false；沒有實作 `stream_flush()` 的 wrapper（例如部分遠端儲存外掛）可能儲存圖片失敗，需補上該方法，無事可做時回傳 true。
- **GD 圖片翻轉：** 用負數尺寸呼叫 `imagecopyresampled()` 來翻轉圖片，在 PHP 8.6 會得到全黑圖片，應改用 `imageflip()`。
- **`spl_object_hash()`：** PHP 8.6 已將它列為棄用；官方粗略掃描外掛目錄，約有 2,300 多個外掛、近 9,000 處使用，建議改用 `spl_object_id()`（回傳整數，若程式拿來當字串比對要一併調整）。

測試套件也要留意：對舊版 WordPress 分支不會回補 PHP 8.6 支援，跑 PHP 8.6 測試請搭配 7.2 以上。

→ [原文（Make Core：WordPress and PHP 8.6）](https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/)

### PHP 8.2 以下的站台合計約 53%，8.2 安全支援 12/31 結束

WordPress.org 公開的 PHP 版本統計顯示：8.3 占約 28.3%、8.2 占約 22.1%、8.4 占約 11.3%、8.5 占約 7.1%、8.6 約 0.1%。仍在 7.4 的有約 13.9%，8.1 約 8.8%，8.0 約 3.2%。依 PHP 官方的支援時程，8.2 的安全支援到 12/31 為止，8.4 的主動支援也在 12/31 結束、改為只收重大安全修正。把統計裡 8.2 及更舊版本相加約 53%，表示年底後有一半以上的站台會落在不再有安全修補的版本。

上週的 PHP-FPM 漏洞（CVE-2026-129289）對舊版本沒有修補版，是升級的現實理由。建議向主機商確認方案是否能切到 8.3 以上，並先在測試站確認外掛相容。

→ [原文（WordPress.org PHP 版本統計）](https://api.wordpress.org/stats/php/1.0/)
→ [原文（PHP 官方支援時程）](https://www.php.net/supported-versions.php)

### WordPress 7.2 新增三個唯讀的核心 Abilities

7.2 在 Abilities API 加入 `core/content-query`（查內容）、`core/users-query`（查使用者）與 `core/settings-get`（讀設定），是核心為「讓 WordPress 能被 AI 代理操作」鋪的基礎，目前都是唯讀。幾個重點：

- 內容與使用者查詢採精確比對，沒有文字搜尋；每頁預設 10 筆，最多 100 筆。
- 欄位依權限回傳：只有能編輯該篇文章的人才拿得到原始標題與內文；電子郵件與角色只會回給本人與可編輯該使用者的人。
- 自訂文章類型與外掛設定要自己加上 `show_in_abilities`（預設為 false，不會從 `public` 或 `show_in_rest` 繼承）才會對外開放；官方特別提醒，存放 API 金鑰這類機密的設定不要開。

→ [原文（Make Core：7.2 的核心 Abilities）](https://make.wordpress.org/core/2026/11/24/core-abilities-for-content-users-and-settings-in-wordpress-7-2/)

### Gutenberg 24.5：Grid 可指定位置、樣式修訂並排比較

Gutenberg 24.5 於 11/25 釋出，約 400 個合併的 PR。主要變化：Grid 版面可把區塊放在指定的欄與列，區塊移動工具支援四個方向，拖曳角落可一次調整跨欄跨列；樣式修訂可和目前樣式並排比較（視覺或程式碼兩種模式）；一則 Note 可涵蓋跨多個區塊的段落；文字顏色與螢光標示色在工具列分成兩個選項。

→ [原文（What's new in Gutenberg 24.5）](https://make.wordpress.org/core/2026/11/26/whats-new-in-gutenberg-24-5-25-november/)

### Contact Form 7 6.2.6：第一個通過 WordPress 7.2 測試的版本

Contact Form 7 在 11/23 釋出 6.2.6，官方說明這是小幅更新，並且是首個標示 WordPress 7.2 相容測試的版本。依外掛目錄資料，目前需要 WordPress 7.1 以上與 PHP 8.3 以上，主機還在 8.2 以下的站台要先升級 PHP 才能更新。

→ [原文（Contact Form 7 6.2.6）](https://contactform7.com/2026/11/23/contact-form-7-626/)

---

## WooCommerce／電商

### RY Tools for WooCommerce：新增第三方通知的異常偵測封鎖

台灣常用的綠界／藍新／速買配整合外掛 RY Tools for WooCommerce 在 11/24 釋出 2026.11.24，更新紀錄寫明新增「第三方主動通知的異常偵測封鎖機制」，也就是金流與物流的回傳通知若出現異常會被擋下。這和 9 月的付款通知內容驗證強化、以及 woomp 在 11/13 的金流回呼來源驗證，屬於同一波針對偽造付款通知的加固。外掛要求 PHP 8.2 以上、WordPress 7.0 以上；用到的站台請先在測試環境走一次實際付款流程，確認正常通知沒有被誤擋。

→ [原文（RY Tools for WooCommerce 外掛頁）](https://wordpress.org/plugins/ry-woocommerce-tools/)

---

## 台灣站務與活動

### WordPress 台北小聚 @ 可能存在的遊樂園 CollaPlay（11/30 週一 19:00）

Taipei WordPress Meetup 的 11 月例行小聚，地點在台北市萬華區武昌街二段 83 之 6 號 3 樓。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317535370/)

### WordPress 新竹小聚：個人即企業，一人公司如何建立失聯判斷與交接機制（12/19 週六 14:00）

地點在新竹市林森路 281 號 FOXLOVE COFFEE，免費參加、需低消一杯飲料。主講人大邵談一人公司與接案者如果突然失聯，客戶與帳號、流程要怎麼交接；現場另有 5 分鐘閃電講。

→ [活動頁](https://www.meetup.com/hsinchu-wordpress-meetup/events/317495214/)

### WordPress 桃園咖啡小聚 #64 年度壓軸場（12/26 週六 14:00）

地點在桃園的南島走廊，場地費 100 元，含下午茶與晚餐。每人 10 分鐘年度分享，並有交換禮物（預算 300～500 元，自由參加）與 17:30 的年度共餐。

→ [活動頁](https://www.meetup.com/taoyuan-wordpress-meetup/events/317393367/)

---

## 在地工作室與教學部落格

### 犬哥網站：AI 搜尋曝光怎麼追蹤？

犬哥 11/26 的文章把 AI 搜尋曝光拆成「被提及、被引用、被點擊」三件事，並分四層追蹤：曝光（Search Console 的生成式 AI 報表、Bing AI Performance）、提及與引用（用固定問題組抽樣）、導流（GA4 的 AI Assistant 管道）、商業成果（品牌詞搜尋與有效詢問）。文章提醒，Search Console 的 AI 報表只有曝光、沒有專屬的點擊數，各層數字不能相加，人工小樣本的結果只適合當趨勢參考。

→ [原文](https://frankknow.com/tracking-ai-search-visibility/)

---

## 主機商觀點

### Kinsta：Black Friday 期間 WooCommerce 結帳出問題時怎麼處理（廠商立場）

Kinsta 11/24 的文章以「客戶被扣款卻沒收到訂單確認」為例，整理出事時的處理順序：指定一個人負責正式站的變更、記錄最早的失敗時間與錯誤訊息、保留記錄檔再決定是否還原備份，並在請客戶重新付款前，先比對金流後台與 WooCommerce 的訂單。文章提醒，直接還原早上的備份可能讓之後進來的訂單紀錄消失。這是主機商的內容行銷文章，立場為其部落格的實務建議，僅供參考。

→ [原文](https://kinsta.com/blog/woocommerce-black-friday/)

---

## 社群熱議

### r/Wordpress：外掛市場是不是已經死了？

一位開發了四年外掛的使用者表示，外掛上架數月只有 10 個安裝，CodeCanyon 與 WordPress.org 的流量都在下滑，並自問在大家都用 AI 寫外掛的時代，繼續做外掛是否值得。貼文發出約 8 小時時已有 119 則留言，是本週該版熱門貼文之一。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1y8jxvk/)

---

## 職缺（近 7 日）

### 104｜行銷企劃（健立生醫）

台北市松山區；月薪 45,000～65,000 元；需 1 年以上經驗。工作包含品牌官網營運維護（含 SEO、GEO），需熟悉 WordPress 後台與 Elementor 編輯，並負責行銷企劃、廣告文案與數據分析。（更新日期 11/30）

→ [職缺](https://www.104.com.tw/job/8x74p)

### 104｜WordPress 網頁設計師（小犬科技）

新北市中和區；月薪 36,000～52,000 元；經歷與學歷不拘，歡迎 UI／視覺設計轉職。主要用 Elementor 製作客戶網站、維護與處理網站問題，並支援公司平面設計；有 WordPress AI 架站經驗加分。（更新日期 11/29）

→ [職缺](https://www.104.com.tw/job/8t1iw)

---

*《WP 台灣週報》獨立研究一手來源出刊。線上目錄：https://oberonlai.github.io/wp-taiwan-weekly/*
