# WP 台灣週報 · 第 17 期

**出刊日：** 2026-12-14

本週重點：WordPress 7.2「Vince」已在 12/8 正式發布，請先在測試站更新，再看外掛與佈景是否相容。WooCommerce 同週推出 11.3.2，修補 9.8.7 到 11.3.1 的安全問題，受影響商店請盡快更新。台灣這兩週有新竹、彩虹、桃園與台北尾牙四場小聚。

---

## 本週熱點

### WordPress 7.2「Vince」正式發布

12/8 釋出的 7.2 帶來新預設佈景 Ipsum、編輯器可調寬度、可收合的側欄面板，以及更完整的響應式控制。媒體上傳在支援的瀏覽器改在使用者端處理，媒體庫、新增媒體頁與精選圖片視窗都適用；Firefox 與 Safari 仍走伺服器。從媒體庫選進文章的圖片，在手動儲存或發布時也會掛到該篇文章。

開發者要留意幾項可能默默壞掉的變更：修訂版與自動儲存的 REST 回應只回傳已登記給修訂版的 meta；留言端點接受更多排序欄位，自訂欄位要先登記；路由的 `permission_callback` 在 7.2 可省略，但舊版不行。Abilities API 新增輸入正規化方法。升級前請在測試站跑一遍結帳、表單與自訂欄位。

→ [WordPress 7.2 “Vince”](https://wordpress.org/news/2026/12/vince/)
→ [給開發者的 12 月整理](https://developer.wordpress.org/news/2026/12/whats-new-for-developers-december-2026/)

### 主機相容：PHP 8.2 支援 12/31 結束

主機團隊整理 7.2 的伺服器相容性。官方建議 PHP 8.3 以上；PHP 8.2 的安全支援在 2026-12-31 結束，之後只剩社群安全回報。7.2 需要 HTTPS。主機若還沒提供 8.3，升級核心前先問主機商。

→ [WordPress 7.2 Server Compatibility](https://make.wordpress.org/hosting/2026/12/09/wordpress-7-2-server-compatibility/)

### AI 外掛 1.6.0 與 Abilities Composer

AI 外掛 1.6.0 可依使用者描述的工作建議後台頁面，而且只建議對方本來就有權限的畫面。同一週釋出的 Abilities Composer 是給外掛用的 PHP 套件，用來組合 Abilities API 的能力，不是使用者要另外安裝的外掛。

→ [What’s new in AI 1.6.0](https://make.wordpress.org/ai/2026/12/08/whats-new-in-ai-1-6-0/)
→ [Abilities Composer](https://make.wordpress.org/ai/2026/12/09/introducing-the-wordpress-abilities-composer-package/)

### Gutenberg 24.6

12/9 釋出的 Gutenberg 24.6 把更多區塊元件改寫成 TypeScript，過程中修掉 Embed 區塊的幾個問題。`@wordpress/create-block` 新增 `--typescript`，可直接產出 `.ts`／`.tsx` 與設定檔。

→ [What’s new in Gutenberg 24.6](https://make.wordpress.org/core/2026/12/10/whats-new-in-gutenberg-24-6-9-december/)

---

## WooCommerce／電商

### WooCommerce 11.3.2 安全更新

12/10 釋出的 11.3.2 修補影響 9.8.7 到 11.3.1 的安全問題。官方說明這些問題可能讓人未經授權讀取商店資料，或未經授權變更商店。請對照自己的版本，更新到對應的修正版，不要等畫面上出現異狀。同一版也修正結帳區塊在購物者工作階段中途改變時載入失敗，以及 Store API 在 PHP 8.5 的棄用警告。

→ [安全更新說明](https://developer.woocommerce.com/2026/12/10/security-update-for-woocommerce-9-8-7-11-3-1/)
→ [11.3.2 發行說明](https://developer.woocommerce.com/2026/12/10/woocommerce-11-3-2/)

### 綠界外掛 1.1.2612081

綠界 WooCommerce 外掛於 12/9 釋出 1.1.2612081，官方說明為安全性修正：加強物流狀態驗證，並強化訂單備註的安全性。有接綠界物流的商店建議更新。

→ [發行說明](https://github.com/ECPay/Woocommerce_ECPAY/releases/tag/1.1.2612081)

### woomp v3.5.39

12/13 釋出的 v3.5.39 修正電子發票部分欄位沒送出時，PHP log 出現 `Undefined array key` 的警告。發票開立與作廢行為不變，存進訂單的資料也不變。有開 `WP_DEBUG` 或會看 PHP log 的站台可更新。

→ [v3.5.39](https://github.com/zenbuapps/woomp/releases/tag/v3.5.39)

---

## 台灣站務與活動

### 新竹小聚（12/19 週六 14:00–17:00）

大邵談一人公司的失聯判斷與交接：網站與主機可以備份，人突然失聯時客戶、帳號與流程怎麼交接。地點 FOXLOVE COFFEE（新竹市北區林森路 281 號）。

→ [活動頁](https://www.meetup.com/hsinchu-wordpress-meetup/events/317495214/)

### 台北彩虹小聚（12/21 週一 18:30）

Harry 范綱栓以一人經營的時事 Podcast《妖你聽新聞》為例，談小眾定位、用 AI 撐住更新，以及哪些成長實驗有用。地點台灣性別平等教育協會（台北市中正區羅斯福路三段 218-2 號 3 樓），名額 25 人。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317700992/)

### 桃園小聚 #64（12/26 週六 14:00）

年度壓軸，每人 10 分鐘自由分享今年的專案、新工具與明年方向。有交換禮物（自由參加，約 200–300 元）與 17:30 起的共餐。地點南島走廊（桃園市中壢區新生路 256 號），場地免費。

→ [活動頁](https://www.meetup.com/taoyuan-wordpress-meetup/events/317393412/)

### 台北小聚尾牙（12/30 週三 19:00–22:00）

年底聚會，自由交流，沒有指定講題。地點言文字（台北市中正區重慶南路一段 11 號），名額 50 人。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317777062/)

---

## 在地工作室部落格

### 犬哥網站：GEO 網站健檢

犬哥把 AI 搜尋是否會提到你的品牌，拆成可檢查的順序：先確認 AI 爬蟲進得來，再看 Schema 與品牌實體是否清楚，最後才是被引用的機會。SEO 排名在首頁，不代表生成式搜尋會提到你。

→ [GEO 網站健檢怎麼做](https://frankknow.com/geo-audit/)

---

## 主機商觀點

### Kinsta：WordPress 7.2 新功能整理

Kinsta（主機商）整理 7.2 的編輯器、設計工具與開發者 API，並說明媒體改在瀏覽器處理的範圍：媒體庫格狀檢視、新增媒體頁與媒體視窗都納入；Firefox、Safari、非圖片檔，以及自訂器、網站圖示、傳統編輯器仍走伺服器。動畫 GIF／WebP 的縮圖在瀏覽器可保留動畫，太大則改存第一幀靜態圖。文中亦推廣其主機環境，功能描述請以官方發行說明為準。

→ [What’s New in WordPress 7.2](https://kinsta.com/blog/wordpress-7-2/)

---

## 職缺（近 7 日）

### 104｜數位行銷專員（玩構網路科技）

高雄市前金區；月薪 3.2 萬–4 萬元；經歷不拘、專科。職稱為整合行銷數位行銷專員，工作含 SEO／GEO 內容佈局與網站專案，需熟悉 WordPress 與 Elementor。公司規模 1–10 人，頁面更新日期 12/09。

→ [職缺](https://www.104.com.tw/job/8kom7)

---

*《WP 台灣週報》獨立研究一手來源出刊。線上目錄：https://oberonlai.github.io/wp-taiwan-weekly/*
