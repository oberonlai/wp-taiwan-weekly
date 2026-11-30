# WP 台灣週報 · 第 14 期

**出刊日：** 2026-11-30

本週重點：一位外掛開發者的 WordPress.org 帳號疑似被盜，旗下 6 個外掛（含一個 WooCommerce 訂單同步外掛）被塞進可遠端操控網站的後門。好在 WordPress.org 今年加上的「新版發布等待期」與自動審查及時攔下，這些版本沒有透過自動更新送到網站上，6 個外掛也已全部下架。WordPress 7.2 推出 RC3，正式版仍是 12/8，RC4 排在 12/1；官方也整理了 PHP 8.6 對外掛的影響，有自訂串流包裝器或還在用 `spl_object_hash()` 的開發者要注意。正體中文的 7.2 翻譯已經全部完成。台灣這邊，RY Tools 把金流通知的封鎖門檻從 10 次降為 6 次。資安方面，W3 Total Cache、Schema & Structured Data、Database for Contact Form 7 等外掛都有高風險漏洞要更新。活動有今晚的台北小聚與 12/19 新竹小聚。

---

## 本週熱點

### 6 個外掛被植入後門，WordPress.org 在推送前攔下

Wordfence 11/24（台北時間）發表分析：11/22（美東時間）下午約兩個小時內，同一位開發者（WP connect）名下的 6 個外掛，從開發者自己的 WordPress.org 帳號連續送出新版本。每一版都只多了同一個檔案 `includes/airwp-online.php`，偽裝成「分析與自動更新模組」，實際上是後門：每次有人瀏覽網站就會回報網站資訊給外部主機，並執行對方傳回來的 PHP 程式；還能執行系統指令、讀寫刪除檔案、匯出整個資料庫和所有使用者的密碼雜湊，甚至另外放一個網頁後門，外掛刪掉之後仍然存在。

受影響的外掛與版本：

- Air WP Sync（Airtable to WordPress）2.9.1～2.9.4
- WP Sync for Notion 1.7.4
- Add-on Brevo for Gravity Forms 2.6.3
- Add-On for Contact Form 7 to Airtable 2.5.4
- Add-On for Contact Form 7 to Notion 1.6.4
- Orders Sync to Airtable for WooCommerce 1.0.2

好消息是，這些版本**沒有被推送到網站**。WordPress.org 今年 6 月推出的「Protect The Shire」計畫，讓每個新版本要先等一段時間才會進入自動更新，同時有名為 Gandalf 的自動審查程式檢查程式碼；這次兩道關卡都擋下了這批版本，6 個外掛也在當天晚上全部下架。外掛團隊表示，開發者回報帳號遭盜用。這個事件已登錄為 CVE-2026-135202（CVSS 9.8）。

建議動作：有用這 6 個外掛的網站，先確認目前版本是不是上面列的版本。如果是，就把網站當作已被入侵處理：只刪外掛不夠，要檢查 `wp_options` 裡 `airwp_` 開頭的設定、WP-Cron 裡的 `airwp_tick`／`airwp_persist_tick`、上傳目錄裡有沒有多出來的 `.php` 檔，並更換所有管理員密碼與 `wp-config.php` 的安全金鑰。版本不在名單上的網站沒有中招，但外掛已下架、暫時不會有更新，要開始評估替代方案。

→ [原文（Wordfence 分析）](https://www.wordfence.com/blog/2026/11/supply-chain-compromise-backdoors-six-wp-connect-plugins-blocked-by-wordpress-orgs-release-hold/)
→ [原文（CVE-2026-135202）](https://www.cve.org/CVERecord?id=CVE-2026-135202)
→ [原文（Protect The Shire 計畫）](https://wordpress.org/news/2026/06/pts/)

### WordPress 7.2 RC3：正式版仍是 12/8，正體中文翻譯完成

7.2 RC3 於 11/24 深夜（台北時間）推出。這版修正了瀏覽器端圖片處理、選單項目計數過時、HTML 與修訂版資料處理等問題，也強化了 Email 標頭處理、字型上傳相容性，以及大型網站使用 `/random/` 隨機文章網址的效能。依照 11/25 開發者會議的公告，**RC4 排在 12/1**（台北時間 12/1 晚上 11 點），正式版仍是 **12/8**（台北時間 12/8 晚上 11 點），時程沒有變動。官方也將在 12/8 16:00 UTC（台北時間 12/9 凌晨 0 點）於 YouTube 直播 7.2 發布，由貢獻者示範新功能、回答問題。

外掛與佈景主題作者：官方建議在 RC 階段完成測試，並把外掛的「Tested up to」更新到 7.2。這兩週新公布、與擴充開發比較相關的開發者說明有：

- **編輯器側欄改用 DataForm 打造**：文章編輯器與網站編輯器右側的設定欄，現在和「快速編輯」使用同一套欄位。`PluginDocumentSettingPanel` 等既有擴充方式照常運作，但 6.6 起已棄用的 `__experimentalPluginPostExcerpt` 插槽不再顯示，因為摘要變成欄位、不再是面板。
- **Entity Fields／Entity Actions API**：外掛用 PHP 註冊一次欄位或操作，就會同時出現在網站編輯器的頁面列表、快速編輯與文章側欄，不用再操作 DOM 去加欄位。
- **三個新的核心 Ability**：`core/content-query`、`core/users-query`、`core/settings-get`，讓 AI 代理等工具透過 Abilities API 讀取文章、使用者與網站設定（皆為唯讀，並依目前使用者權限回傳）。

正體中文方面，7.2 的前台、後台與多站台字串翻譯都已達 100%，正式版推出時就能直接使用完整的中文介面。

另外，下一版 7.3 已確定會替修訂版比對加上上限：超大文章比對兩個修訂版時，過去可能要跑幾十秒甚至記憶體不足，之後超過上限就改用較簡單的顯示方式，幾乎瞬間完成；需要時可用 `revision_text_diff_options` 篩選器調整。

→ [原文（RC3）](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/)
→ [原文（7.2 發布直播）](https://wordpress.org/news/2026/11/7-2-release-celebration/)
→ [原文（11/25 開發者會議議程，含 RC4 時程）](https://make.wordpress.org/core/2026/11/25/dev-chat-agenda-nov-25-2026/)
→ [原文（側欄改用 DataForm）](https://make.wordpress.org/core/2026/11/24/the-editor-inspector-is-now-built-with-dataform/)
→ [原文（Entity Fields／Actions API）](https://make.wordpress.org/core/2026/11/24/extending-the-inspector-and-site-editor-screens-in-wordpress-7-2/)
→ [原文（核心 Abilities）](https://make.wordpress.org/core/2026/11/24/core-abilities-for-content-users-and-settings-in-wordpress-7-2/)
→ [原文（7.3 修訂版比對上限）](https://make.wordpress.org/core/2026/11/25/revision-diffs-now-stop-before-they-time-out/)
→ [正體中文翻譯進度](https://translate.wordpress.org/locale/zh-tw/default/wp/dev/)

### WordPress 與 PHP 8.6：外掛開發者要檢查的幾件事

PHP 8.6 於 11/19 推出，WordPress 核心團隊 11/24 整理了相容性說明：7.2 從 Beta 5 起就完全相容 PHP 8.6，最低需求仍是 PHP 7.4。一般站長暫時不必急著升級 PHP，但外掛、佈景主題開發者要注意這些變化：

- **自訂串流包裝器必須有 `stream_flush()`**：在 PHP 8.6，沒有這個方法的包裝器，`fclose()`、`file_put_contents()`、`copy()` 都會回傳失敗。像是把媒體直接寫到 S3 等遠端儲存的外掛，圖片明明寫進去了，卻會出現 `image_save_error`。沒東西要清的話，讓它回傳 `true` 即可。
- **TrueType 字型的 MIME 類型**：`.ttf` 會被辨識成 `font/ttf`，而不是過去的 `font/sfnt`；有自己檢查 MIME 類型的程式要兩種都接受。
- **GD 圖片翻轉**：PHP 8.6 的 GD 用舊方法翻轉圖片會變成一片黑，連帶影響 EXIF 方向需要翻轉的 JPEG。7.2 已改用 `imageflip()`；自己寫圖片處理的外掛也要跟著改。
- **`spl_object_hash()` 已棄用**：官方粗略掃描外掛目錄，有 2,300 多個外掛、近 9,000 處在用，建議改成 `spl_object_id()`（注意回傳的是整數，不是字串）。

建議動作：開發者在 PHP 8.6、開啟 `WP_DEBUG` 與 `WP_DEBUG_LOG` 的環境下跑一次自己的外掛與佈景主題；PHP 8.6 的支援不會回補到舊版 WordPress，測試請搭配 7.2 以上。

→ [原文（WordPress and PHP 8.6）](https://make.wordpress.org/core/2026/11/23/wordpress-and-php-8-6/)

---

## WooCommerce／電商

### RY Tools 2026.11.24：金流通知失敗 6 次就封鎖

RY Tools for WooCommerce 11/24 推出 2026.11.24。上期介紹的「第三方主動通知異常偵測封鎖機制」門檻變得更嚴：同一家金流的通知在一段時間內驗證失敗 **6 次**（原本 10 次），就會在預設 1 小時內擋下這家金流的所有通知。這版也替速買配（SmilePay）加入查詢交易狀態的功能。另外，外掛要求的 RY Tools Pro 最低版本提高到 2026.11.24，同時有裝付費版 Pro 的店家，兩個要一起更新。

建議動作：門檻降低後，有人亂打通知網址時會更快觸發封鎖，封鎖期間正常付款的通知也會被擋。收到封鎖通知信時，請到金流後台核對該時段的交易，把已付款卻停在「待付款」的訂單手動改成「處理中」。

→ [原文（RY Tools 外掛頁）](https://wordpress.org/plugins/ry-woocommerce-tools/#developers)

### 電商相關外掛漏洞

- **Product Input Fields for WooCommerce**（約 4 千個安裝）2.1.0 以前（CVE-2026-104998，CVSS 9.8）：商品若設了「檔案」類型的輸入欄位並開啟縮圖，未登入者可以上傳可執行的檔案，進而遠端執行程式；請更新到 2.2.0。
- **WPC Linked Variation**（約 3 千個安裝）4.6.1 以前（CVE-2026-136128，CVSS 8.7）：投稿者等級的帳號可以埋入惡意腳本，等管理員或編輯打開編輯畫面時執行，進而取得管理員權限；請更新到 4.6.1。

→ [原文（Product Input Fields）](https://www.cve.org/CVERecord?id=CVE-2026-104998)
→ [原文（WPC Linked Variation）](https://www.cve.org/CVERecord?id=CVE-2026-136128)

---

## 資安

### 機器產生的假外掛：把網站變成惡意 JavaScript 發送站

Wordfence 11/25（台北時間）分析一種惡意程式：它是一整個由名稱產生器拼出來的假外掛，資料夾、函式、REST 路徑都是 `trijavascriptly`、`ultravueal` 這類「前綴＋技術名詞＋字尾」的怪名字，三分之二的程式碼是用來混淆的填充文字。它會對未登入的訪客執行攻擊者控制的 JavaScript（可用來導向惡意網站、假更新提示、釣魚畫面等），對已登入的使用者則保持安靜，所以站長自己登入看時很難發現。Wordfence 從兩次事件處理中取得樣本，判斷多半是先拿到管理員帳號，再以管理員身分安裝這個外掛。

建議動作：檢查外掛清單裡有沒有名稱看不懂的外掛（文中列出的資料夾包括 `platformist-quadendpointer`、`framework-triappment` 等），或在網站的 `/wp-json/` 首頁看看有沒有「怪名字＋6 個亂碼字元/v1」格式的 REST 路徑。另外再檢查一次管理員帳號清單，關閉不需要的管理員權限。

→ [原文（Wordfence）](https://www.wordfence.com/blog/2026/11/machine-generated-fake-plugin-turns-wordpress-sites-into-javascript-delivery-points/)

### 其他高風險漏洞

- **W3 Total Cache**（約 80 萬個安裝）2.11.0 以前（CVE-2026-119071，CVSS 8.1）：作者等級以上的帳號可以永久刪除媒體庫裡的任何附件；請更新到 2.11.1。新版也修正頁面快取的幾個問題，例如會設定 Cookie 的回應與帶 HTTP 驗證標頭的請求，不再進入共用快取。
- **Schema & Structured Data for WP & AMP**（約 10 萬個安裝）1.68 以前（CVE-2026-113774，CVSS 8.8）：未登入者可以透過評論表單把惡意資料存進網站，等管理員之後執行「匯出所有設定」時觸發物件注入；請更新到最新版（目前 1.71.1）。
- **Database for Contact Form 7, WPforms, Elementor forms**（約 6 萬個安裝）1.5.5 以前（CVE-2026-115867，CVSS 9.8）：未登入者可以上傳可執行的檔案；外掛自己放的 `.htaccess` 在 Nginx、部分 LiteSpeed 設定下無效。請更新到最新版（目前 1.5.7）。
- **Simple Membership**（約 4 萬個安裝）4.8.9 以前（CVE-2026-133951，CVSS 9.1）：簽章用的密鑰產生方式可被推算，攻擊者可以在免費註冊表單直接註冊到付費會員等級；請更新到 4.9.0 以上（目前 4.9.1）。
- **WordPress File Upload**（約 1 萬個安裝）5.3.1 以前（CVE-2026-134173，CVSS 9.1）：在特定個人資料與 Email 通知設定下，未登入者可以刪除伺服器上的任意檔案；請更新到 5.3.2。
- **miniOrange Secure MCP Server**（約 1 萬個安裝）1.5.8 以前（CVE-2026-131688，CVSS 8.1）：持有任一有效 MCP 權杖（包括權限受限的連線測試權杖）的人，可以繞過權限限制，讓自己的帳號直接變成管理員；有讓 AI 工具透過 MCP 連進網站的，請更新到最新版（目前 1.5.11）。

→ [原文（W3 Total Cache）](https://www.cve.org/CVERecord?id=CVE-2026-119071)
→ [原文（Schema & Structured Data）](https://www.cve.org/CVERecord?id=CVE-2026-113774)
→ [原文（Database for Contact Form 7）](https://www.cve.org/CVERecord?id=CVE-2026-115867)
→ [原文（Simple Membership）](https://www.cve.org/CVERecord?id=CVE-2026-133951)
→ [原文（WordPress File Upload）](https://www.cve.org/CVERecord?id=CVE-2026-134173)
→ [原文（miniOrange Secure MCP Server）](https://www.cve.org/CVERecord?id=CVE-2026-131688)

---

## 外掛動態

### Contact Form 7 6.2.6：首個測試過 7.2 的版本

Contact Form 7 6.2.6 於 11/23 推出，是第一個標示測試過 WordPress 7.2 的版本。這版強化了 Brevo 整合的權限檢查與 Referer 標頭驗證，改善編輯器與勾選框自由輸入欄位的無障礙標籤，字數計算改用 `input` 事件並先去掉頭尾空白；另外新增一項設定檢查，會提醒 Stripe 整合偏離官方建議做法的表單。需要 WordPress 7.1 以上。

→ [原文（CF7 6.2.6）](https://contactform7.com/2026/11/23/contact-form-7-626/)

### Elementor 4.4.2：修正 AI 相關功能造成的頁面錯誤

Elementor 4.4.2 於 11/24 推出，修正兩個跟 4.4 新功能有關的問題：開啟「產生網站 Markdown」時，訪客可能看到快取的 Markdown 內容而不是正常頁面；開啟 Agent Ready 時，已登入的使用者在內容更新後可能被意外導到登入頁。有開這兩項功能的網站建議更新。

→ [原文（Elementor 更新紀錄）](https://wordpress.org/plugins/elementor/#developers)

### LiteSpeed Cache 7.9.4：物件快取與 .htaccess 修正

LiteSpeed Cache 7.9.4 於 11/25 推出：Redis 連線錯誤不再留下錯誤處理器，Memcached 清除失敗會在下一個請求重試，後端恢復連線後會補做一次清除；停用外掛時會連同標記一起移除 LiteSpeed 寫入 `.htaccess` 的區塊，也不會誤刪使用者自己的規則。另外，儲存 Elementor 佈景主題建構器模板會重新清除全站快取，使用舊版 Domain Key 的網站則需要手動啟用 QUIC.cloud。

→ [原文（LiteSpeed Cache 更新紀錄）](https://wordpress.org/plugins/litespeed-cache/#developers)

### Gutenberg 24.5 正式版

上期介紹的 Gutenberg 24.5 於 11/26 推出正式版，共合併 400 多個修改。除了格線區塊的指定位置與拖曳調整大小、樣式修訂版並排比較、跨區塊的 Notes 註記、文字顏色與醒目提示分開等功能之外，正式版還有：圖片區塊支援框線樣式、全域樣式新增文字換行設定、Template Part 可以放進文章範本（Post Template）裡，以及區塊發生錯誤時多了「複製錯誤」按鈕，方便回報問題。

→ [原文（What's new in Gutenberg 24.5）](https://make.wordpress.org/core/2026/11/26/whats-new-in-gutenberg-24-5-25-november/)

---

## 台灣站務與活動

### 台北小聚：你的瀏覽器就是 AI，Chrome 內建 AI 實戰（今晚 11/30 週一）

11/30（一）19:00 起，可能存在的遊樂園 CollaPlay（台北市萬華區武昌街二段 83 之 6 號）。講者李冠緯（李小胖）介紹 Chrome 內建 AI 的 Prompt、Translator、Summarizer 等 API，現場示範用 JavaScript 呼叫瀏覽器裡的 AI 做翻譯、內容生成與結構化資料處理，也會談硬體限制、繁體中文支援，以及怎麼搭配雲端 AI 控制成本。之後有閃電講與交流。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317535370/)

### 新竹小聚：一人公司如何建立失聯判斷與交接機制（12/19 週六）

12/19（六）14:00–17:00，FOXLOVE COFFEE（新竹市林森路 281 號，近新竹火車站），免費參加，低消一杯飲料。講者大邵分享一人公司、一人工作室萬一突然失聯，客戶的網站、帳號和流程要怎麼交接。流程包括自我介紹、主題講座、5 分鐘閃電講（可現場報名）與自由交流，會後聚餐自由參加。

→ [活動頁](https://www.meetup.com/hsinchu-wordpress-meetup/events/317495214/)

### WordCamp Asia 2027 徵求吉祥物 Wapuu 設計（12/8 截止）

WordCamp Asia 2027（馬來西亞檳城）正在徵求今年的官方吉祥物 Wapuu 設計，主題是檳城的娘惹（Peranakan）文化，例如服飾、花磚圖樣、食物與建築。不需要設計背景，個人或團隊都能投稿、可以投多件，官方不建議用 AI 生成最終作品。投稿到 12/8 截止，1/9 公布結果，入選作品會用在大會周邊與印刷品上，著作權仍歸原作者。

→ [原文（徵稿說明）](https://asia.wordcamp.org/2027/call-for-wapuu/)

---

## 在地工作室與教學部落格

### 傑哥架站教室：把文章卡片做成 Bricks 元件，四個地方同步更新

接續上期的 Single／Archive 模板，這篇把同一張文章卡片做成 Bricks 的元件（Component），放到分類頁、文章列表頁、首頁「最新消息」和文章底部「相關文章」，之後只要改一次設計就會全部同步。重點是「元件屬性」：把查詢迴圈與標題標籤開放出來，讓每個位置各自設定，例如首頁只列最新 3 篇、標題用 h3，相關文章則是同分類、排除目前這篇。判斷要不要做成元件的原則是：同一個設計出現在兩個以上的地方，而且之後很可能會改。

→ [原文](https://jclassroom.net/bricks-component-post-card/)

### 金城事務所：追蹤碼、聯盟按鈕別再塞進廣告外掛

作者碰到一個網站在廣告外掛裡塞了六、七十段程式碼，真正的廣告沒幾段。文章整理兩類外掛的分工：廣告外掛（如 Ad Inserter、Advanced Ads）管「文章裡的版位」，程式碼片段外掛（如 Code Snippets、WPCode）管「整個網站」。把追蹤碼放錯地方的後果包括：只會出現在文章頁、首頁和分類頁追蹤不到；文章原始碼混進無關程式碼；幾十段混在一起很難管理；換掉廣告外掛時，表格和聯盟按鈕會一起消失。建議做法是：聯盟按鈕與固定表格做成短代碼，全站追蹤碼放進程式碼片段外掛，文章已經很多時，再用程式碼片段外掛把短代碼自動插到固定位置。

→ [原文](https://iseeu.tw/ad-plugin-vs-code-snippets/)

---

## 主機商觀點

### Kinsta：黑五期間 WooCommerce 出狀況時怎麼處理（廠商立場）

Kinsta 11/24 整理了大促期間商店出問題時的處理順序：先指定一個人負責所有正式站的變更，記下最早出問題的時間與錯誤訊息，在查清楚之前暫停不相關的更新，並在重設或還原之前先把記錄檔存下來。文中特別提醒：顧客看到錯誤，不代表沒有扣款，要先核對金流後台，再決定能不能請顧客重新付款；不要急著把資料庫還原到早上的備份，否則之後進來的訂單紀錄會消失；需要暫停結帳時，也要讓金流的付款通知繼續進得來，已經在付款中的訂單才能正確更新。文中部分步驟以 Kinsta 自家後台與 APM 工具為例。

→ [原文](https://kinsta.com/blog/woocommerce-black-friday/)

---

## 影音

### WordCamp Sofia 2026：在 12 美元的 VPS 上壓力測試並擴展 WordPress

WordPress 官方頻道 11/28 上架的 WordCamp Sofia 2026 講座（約 26 分鐘）。講者在一台每月 12 美元的 VPS 上對 WordPress 做壓力測試，用 Grafana 儀表板看出瓶頸，再改成「混合靜態」的架構，並比較優化前後的表現，附有 GitHub 範例專案。適合自己管 VPS、想知道小主機能撐多少流量的人。

→ [影片](https://www.youtube.com/watch?v=iu17ol005Fs)

---

## 社群熱議

### Reddit r/WordPress：網站交給不懂技術的客戶，怎麼避免第一週就被弄壞？

一位幫在地小店做網站的開發者發問：交站後客戶想自己改文字、換照片，卻在同一週不小心拖動區塊弄壞首頁版面。回覆整理出幾種做法：替版面區塊開啟鎖定（禁止移動與刪除），或用「僅限內容編輯」只開放文字與圖片；給客戶「編輯」而不是「管理員」帳號；交站前做一份完整備份；錄一段操作影片；並在合約裡寫清楚，因操作失誤造成的版面修復要另外計費。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1y8hecf/how_do_you_hand_over_a_wordpress_site_to_a/)

### Reddit r/WordPress：漏洞找得越多，WordPress 越安全？

發文者認為，最近資安更新頻繁雖然很累，但每修掉一個漏洞，下一個被找到的機率就更低，WordPress 最終會變得更安全；而 Linux、PHP、Nginx 等熱門軟體也都面臨一樣的處境。留言有人附和，也有人反駁：修補本身也可能引入新的錯誤，開發者被時程追著跑時，最先被犧牲的往往是完整的回歸測試；還有人認為過去不是漏洞少，而是找不到。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1y5nbgi/the_more_vulnerabilities_are_found_in_wp_the/)

### Reddit r/WordPress：官方外掛目錄搜不到正確外掛？有人做了重新排序工具

發文者抱怨在官方外掛目錄輸入完整外掛名稱，結果常常不在第一個，於是做了一個只負責重新排序搜尋結果的工具 wpdir.org，也提供小外掛讓後台的外掛搜尋套用同樣的排序。有網友實測 12 次搜尋，確認輸入完整名稱時會排第一，但也回報搜「yoast」時 Yoast Duplicate Post 排在 Yoast SEO 前面；作者隨後公開排序規則並修正。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1y4r29c/i_have_fixed_the_wordpress_plugin_and_theme_search/)

### Reddit r/woocommerce：用 Cloudflare 免費方案擋機器人、垃圾訂單與測卡

一位做了十多年 WooCommerce 的開發者分享，在 Cloudflare 免費方案設定 5 條安全規則加 1 條快取規則：登入頁與 `xmlrpc.php` 加上自動驗證；擋偽裝成很舊版本瀏覽器的流量；對 HTTP/1.x 流量發出驗證，但放行 WP-Cron、AJAX、REST API、金流回呼（wc-api）與訂單完成頁；對非銷售國家存取購物車、結帳與 Store API 發出驗證；另外讓金流 Webhook 與監控服務先行通過。留言補充：robots.txt 擋不住惡意爬蟲，對 `?filter_`、`?orderby=` 這類篩選網址設規則才真的能減輕主機負擔。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1y47m60/how_to_protect_a_woocommerce_store_against_bots/)

### Reddit r/woocommerce：後台變慢？先看「排程動作」

WooCommerce 的信件、Webhook、訂閱續扣和很多外掛的背景工作都透過 Action Scheduler 執行。失敗或卡住的工作會讓資料表越長越大、後台越來越慢。檢查方式：到「WooCommerce → 狀態 → 排程動作」看「待處理」和「失敗」的數量，先看是哪個掛鉤名稱一再失敗，找出有問題的外掛再清，否則清完又會長回來。已完成的動作預設保留 30 天後刪除，失敗的則不會自動清。忙碌的商店可以關掉 WP-Cron、改用伺服器排程；留言提醒，關掉 WP-Cron 不會停掉 Action Scheduler 的非同步執行器，可用 `action_scheduler_allow_async_request_runner` 篩選器關閉，改用 `wp action-scheduler run` 定時執行。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1y63tob/slow_woocommerce_admin_check_your_scheduled/)

### Reddit r/woocommerce：Meta for WooCommerce 同步商品目錄吃光 CPU？

發文者指出，官方 Meta for WooCommerce 外掛目前評分偏低，不少評論提到儲存商品或匯入 CSV 時，商品目錄同步讓 CPU 飆到 100%，想知道大家是保留官方外掛、只停用自動同步，還是改用商品 Feed 外掛並另外處理 Pixel 與轉換 API。有人回覆主要問題不是外掛同步，而是 Meta 的爬蟲大量造訪；也有人在客戶站查到元兇是 Action Scheduler 裡大量失敗的 `wc_facebook_regenerate_feed` 工作。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1y5auqi/has_meta_for_woocommerce_catalog_sync_spiked_cpu/)

---

## 職缺（近 7 日）

本期職缺來自 104 與 1111，分布在雙北、新竹與宜蘭，有 WordPress 網頁設計與 PHP 開發職，也有不少把 WordPress 官網維運併入行銷、內容或行政工作的職缺。

### 104｜WordPress 網頁設計師（小犬科技）
新北中和；月薪 36,000～52,000 元。以 WordPress 網頁設計為主，歡迎 UI 或視覺設計背景轉職。（更新日期 11/29）

→ [職缺](https://www.104.com.tw/job/8t1iw)

### 104｜PHP 後端工程師（樂活多媒體）
宜蘭，混合辦公；月薪 38,000～45,000 元。客製化系統開發並以 AI 輔助，也接受 WordPress 客製化、外掛開發或 WooCommerce 整合的工作。（更新日期 11/30）

→ [職缺](https://www.104.com.tw/job/4od9t)

### 104｜WORDPRESS網站管理行銷人員（炫煬國際行銷）
新北中和；月薪 36,000 元以上。負責 WordPress 網站管理並搭配行銷工作。（更新日期 11/26）

→ [職缺](https://www.104.com.tw/job/879me)

### 104｜內容行銷企劃（麗寶生醫）
台北中山；月薪 36,000～45,000 元。內容行銷企劃，工作項目包含協助 WordPress／WooCommerce 後台的基本操作。（更新日期 11/24）

→ [職缺](https://www.104.com.tw/job/94tic)

### 104｜資訊助理（新竹縣流浪動物珍愛協會）
新竹竹北；月薪 33,000～40,000 元。協會資訊行政工作，內容包含 WordPress 網站管理。（更新日期 11/29）

→ [職缺](https://www.104.com.tw/job/8yn18)

### 104｜官網上架文章照片（藝瓦室內裝修）
時薪 196～200 元。負責官網文章與照片上架，需熟悉 WordPress 等 CMS 操作、基礎 HTML 與 Canva／Photoshop。（更新日期 11/29）

→ [職缺](https://www.104.com.tw/job/942qv)

### 1111｜網站前端設計師（政久興業）
台北內湖；面議（經常性薪資 4 萬元以上）。需熟悉 WordPress 平台與外掛，能獨立架設與維護網站，要求 3 年以上經驗。（更新日期 11/26）

→ [職缺](https://www.1111.com.tw/job/133049293)

### 1111｜SEO行銷助理（政久興業）
台北內湖；面議（經常性薪資 4 萬元以上）。負責 SEO 與行銷，需對 Wix、Shopify 或 WordPress 有基本了解，並具建站與 SEO 經驗。（更新日期 11/26）

→ [職缺](https://www.1111.com.tw/job/133049286)

---

*《WP 台灣週報》獨立研究一手來源出刊。線上目錄：https://oberonlai.github.io/wp-taiwan-weekly/*
