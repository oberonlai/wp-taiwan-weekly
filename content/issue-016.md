# WP 台灣週報 · 第 16 期

**出刊日：** 2026-12-07

本週重點：WordPress 7.2 已進到 RC5，正式版預定明天 12/8 發布，台北時間 12/9 凌晨 0:00 有直播。WP-CLI 釋出史上最大的一版 3.0.0，最低 PHP 要求提高。電商方面，Square for WooCommerce 修補兩個可讓訂單少付甚至免付的嚴重漏洞，用到的店家請立即更新；WooCommerce 11.4 beta 已開放測試，預定 12/14 當週釋出。社群上則有 SiteGround 用戶回報帳號 ID 為 88888 的幽靈管理員入侵事件。

---

## 本週熱點

### WordPress 7.2 RC4、RC5 接連釋出，正式版仍是 12/8

RC4 在 12/1 釋出，RC5 在 12/4 釋出。RC4 的修正集中在編輯體驗：Rich Text 復原行為、iOS 游標位置、區塊醒目提示、媒體預覽與翻譯更新管理；同時恢復經典佈景主題的預設編輯器樣式，並強化 Notes 與表情回應的權限，也處理了 Abilities API 與 Entity Fields API 的問題。官方提醒不要在正式站安裝 RC，外掛與佈景主題作者請完成最後測試，把 readme 的「Tested up to」改成 7.2。

7.2 預定 12/8 發布，直播在台北時間 12/9 凌晨 0:00。核心團隊另外在 12/3 公開徵求 7.2.x 的發布負責人。

→ [原文（7.2 RC4）](https://wordpress.org/news/2026/12/wordpress-7-2-release-candidate-4/)
→ [原文（7.2 RC5）](https://make.wordpress.org/core/2026/12/04/wordpress-7-2-release-candidate-5/)

### WP-CLI 3.0.0：史上最大版本，最低 PHP 提高到 7.2.24

WP-CLI 在 12/1 發布 v3.0.0，是自 v2.0.0 以來的第一個主版本：99 位貢獻者、合併 1,444 個 PR。主要變化包括：

- 最低 PHP 版本提高到 7.2.24，不再支援 PHP 5.6 到 7.2.23。
- 內建四個新的指令套件，並提供一級的 SQLite 支援與大型網站的串流輸出。
- `wp package` 不再嵌入 Composer。
- 之後跨主版本更新需要加上 `wp cli update --major`。

這是主版本升級，官方列有破壞性變更清單，用在自動部署腳本的人升級前請先看過。

→ [原文（WP-CLI v3.0.0 Release Notes）](https://make.wordpress.org/core/2026/12/01/xpost-wp-cli-v3-0-0-release-notes/)

---

## WooCommerce／電商

### Square for WooCommerce 兩個嚴重漏洞：請更新到 5.5.4 或 5.4.4

WooCommerce 官方在 12/2 發布安全公告。兩個問題都出在結帳時核對金額的環節，由 Automattic 內部掃描發現：

- **Apple Pay／Google Pay：** 買家可讓訂單總額變成 0 而免費下單。5.5.4 與 5.4.4 之前的所有版本、且啟用數位錢包的店家都受影響。
- **信用卡與 Cash App Pay：** 攻擊者可讓 Square 只扣小額就把訂單標為已付款。Cash App Pay 在上述版本前都受影響；信用卡閘道則是 5.3.0 之前與 5.3.2 之後的版本受影響（5.3.0、5.3.1 不受影響）。

兩種情況下，可下載商品都可能被立即交付。官方提供 5.5.x 與 5.4.x 兩條線的修補版，方便在年終旺季不必做大版本升級。更新不需要改設定，已儲存的卡片、訂閱與 Square 連線都不受影響。

→ [原文（Security fix for Square for WooCommerce）](https://developer.woocommerce.com/2026/12/02/security-fix-square/)

### WooCommerce 11.4 beta 開放測試，預定 12/14 當週釋出

官方在 12/1 公布 11.4 的開發者重點：

- **商品集合可加篩選：** 在 Product Collection 區塊內放 Product Filters 區塊，篩選只作用在該集合；一頁可有多個集合各自篩選。以前在商店頁以外的頁面，篩選可能顯示錯誤商品或沒作用。已有頁面如果把篩選放在集合外面，要搬進集合內。
- **多選下拉篩選：** 屬性、分類或庫存狀態可用下拉選單多選，保留色票、商品數量與鍵盤操作。
- 另有 MCP abilities 與「代理式電商」準備，以及 Cart／Checkout 按鈕支援全域樣式。

→ [原文（WooCommerce 11.4: What's coming for developers）](https://developer.woocommerce.com/2026/12/01/woocommerce-11-4-pre-release/)

---

## 台灣站務與活動

### WordPress 台北彩虹小聚：一人經營的小眾 Podcast（12/21 週一 18:30）

地點在台北市中正區羅斯福路三段 218-2 號 3 樓（台灣性別平等教育協會）。講者 Harry 以他經營的時事 Podcast《妖你聽新聞》為例，談定位、一個人如何撐住更新、用 AI 工具省時間、短影音導流與業配，以及時事節目的風險管理。免費入場，附閃電講與交流，目前仍有名額。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317700992/)

### WordPress 新竹小聚：個人即企業，一人公司如何建立失聯判斷與交接機制（12/19 週六 14:00）

地點在新竹市林森路 281 號 FOXLOVE COFFEE，免費參加、需低消一杯飲料。主講人大邵談一人公司與接案者突然失聯時，客戶、帳號與流程要如何交接，另有 5 分鐘閃電講。

→ [活動頁](https://www.meetup.com/hsinchu-wordpress-meetup/events/317495214/)

### WordPress 桃園咖啡小聚 #64 年度壓軸場（12/26 週六 14:00）

地點在桃園的南島走廊，場地費 100 元，含下午茶與晚餐。每人 10 分鐘年度分享，並有交換禮物與 17:30 的年度共餐。

→ [活動頁](https://www.meetup.com/taoyuan-wordpress-meetup/events/317393367/)

---

## 在地工作室與教學部落格

### 犬哥網站：網站需求規格書怎麼寫？

犬哥 12/3 的文章說明需求規格書是 RFP 的核心內容，RFP 還要加上廠商資格與評選方式；一般企業官網不一定要寫正式 RFP，需求明確時用規格書或詢價就夠。文章列出必備的八項內容：專案背景與目標、目標受眾與情境、範圍與網站架構、功能需求與優先級、內容與資料準備、後台與維運、主機資安與技術需求，以及時程預算與提案要求。重點是把需求寫到廠商能照同一標準提案，並在開工前就寫清楚驗收標準與變更管理，避免日後驗收爭議。

→ [原文](https://frankknow.com/website-requirements/)

---

## 社群熱議

### r/Wordpress：SiteGround 站台出現 ID 88888 的幽靈管理員

一位 SiteGround 共享主機用戶表示，11/4 有人以 `wpadmin` 帳號一次登入成功，90 秒內上傳並啟用偽裝成「WP SiteGround Control」的外掛、在 mu-plugins 放副本後登出，並在每頁藏入賭博連結約一個月。該帳號的使用者 ID 固定為 88888，代表是直接寫入資料庫。發文者查過存取記錄、SSH、後台登入與檔案校驗都沒有線索；貼文更新指出至少還有三位 SiteGround 客戶遇到相同攻擊，SiteGround 的系統管理員也沒找到入口，並提到其他主機商也有類似帳號的回報。目前貼文有 88 則留言。

自查建議：檢查是否有 `wpadmin` 使用者或 users 表的 AUTO_INCREMENT 大於等於 88889、是否有 `wp-siteground-control.php`，並更換資料庫密碼與 salts。這是用戶自述與社群討論，並非官方公告。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1ycayoh/a_ghost_admin_id_88888_appeared_in_my_wordpress/)

---

## 職缺（近 7 日）

### 104｜行銷網頁設計（映陽科技）

台北市松山區；待遇面議（經常性薪資 4 萬元以上）；需 1 年以上經驗、大學。負責品牌網站與活動頁的前端設計與建置，需能獨立用 WordPress 完成整站，熟悉 HTML／CSS／JavaScript，具 SEO、GA 與 Google Tag Manager 經驗，並協助行銷活動規劃。（更新日期 12/07）

→ [職缺](https://www.104.com.tw/job/8vd8i)

---

*《WP 台灣週報》獨立研究一手來源出刊。線上目錄：https://oberonlai.github.io/wp-taiwan-weekly/*
