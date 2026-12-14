# WP 台灣週報 · 第 16 期

**出刊日：** 2026-12-14

本週重點：WordPress 7.2「Vince」在 12/9 凌晨（台北時間）正式推出，帶來新預設佈景主題 Ipsum、Notes 表情回應與 PHP 8.6 支援；開發者部落格也整理了升級時可能默默壞掉的地方。WooCommerce 12/11 發布安全公告，9.8.7～11.3.1 都受影響，請盡快更新到 11.3.2 或各版修補包。上期的 ExtendThemes／Kubio 事件，廠商公布了曝險時段與檢查工具，部分外掛已重新開放。台灣這邊，綠界官方 WooCommerce 外掛補強物流通知驗證、最低要求提高到 WooCommerce 11.3.1；統一金流 PAYUNi 外掛會在自動取消未付款訂單前先查一次交易狀態。活動有高雄、台南、新竹、台北彩虹、桃園年度壓軸與台北尾牙，一路排到 12/30。

---

## 本週熱點

### WordPress 7.2「Vince」正式推出：新預設佈景主題 Ipsum、PHP 8.6 支援

WordPress 7.2 在 12/9 凌晨（台北時間）正式推出，代號「Vince」，紀念爵士鋼琴家 Vince Guaraldi。正式版前一晚（12/7 深夜）還多推了一版 RC6，之後進入程式碼凍結。

一般使用者比較有感的變化：

- **新預設佈景主題 Ipsum**：不再沿用「Twenty 年份」命名，走極簡路線，附版面配置、樣式變化與區塊版面。
- **Notes 加入表情回應**：在編輯器裡回饋時，可以直接按表情表示同意或收到，不用再多留一則訊息。
- **後台圖示改版**：管理介面換上一套新的圖示，風格和編輯器一致。
- **隨機文章**：在網址後加上 `/?random` 會隨機帶到一篇已發布文章，也可以限定分類、標籤或作者。
- **設計工具**：全域樣式可以直接設定文字輸入框、下拉選單與按鈕，讓搜尋、留言與外掛表單外觀一致；文字可以套用漸層與文字陰影；圖庫可一鍵切換成網格，手機上滑動切換圖片更順。
- **後台變快**：腳本與樣式改為個別載入，瀏覽器快取更有效，並會預先載入你接下來可能開啟的畫面；瀏覽器端的圖片縮放、壓縮與轉檔，也擴大到媒體庫上傳。
- **無障礙**：Windows 高對比模式的鍵盤焦點更清楚、管理工具列鍵盤操作改善，並可關閉中繼資料方塊的拖曳排序，避免在觸控裝置上誤動。

開發者方面，新增 Entity Fields／Entity Actions API，Abilities API、Interactivity API、HTML API 持續擴充，並正式支援 PHP 8.6。這一版由來自 71 個國家、超過 800 位貢獻者完成。

WordPress 主機團隊同步發布 7.2 的伺服器相容性建議：新安裝建議使用 **PHP 8.4 或 8.5**、**MySQL 8.4**、**MariaDB 10.11／11.4／11.8**；7.2 雖然支援 PHP 8.6，但它才推出約三週，外掛與主機工具還沒跟上，暫不列入建議。PHP 8.6 也把 `mb_ereg*()`、`mb_split()` 等 mbstring 正規表示式函式列為棄用，還在用的外掛、佈景主題會開始出現棄用提示。另外，部分主機上傳 `.ttf` 字型會失敗的問題，7.2 已修正。

7.2.1 目前還沒有公布日期；官方先前說明會依回報問題的嚴重程度與數量決定。正體中文翻譯維持 100%。

建議動作：正式站升級前先完整備份，最好先在測試站跑一次；有自訂表單或按鈕 CSS 的網站，升級後檢查外觀有沒有被全域樣式影響。

→ [原文（WordPress 7.2 發布公告）](https://wordpress.org/news/2026/12/vince/)
→ [原文（WordPress 7.2 伺服器相容性）](https://make.wordpress.org/hosting/handbook/compatibility/version/7-2/)
→ [正體中文翻譯進度](https://translate.wordpress.org/locale/zh-tw/default/wp/dev/)

### 升級 7.2 前，外掛與佈景主題開發者要檢查的地方

WordPress 開發者部落格的 12 月整理，列出 7.2 裡幾個「可能在你沒注意時壞掉」的改變：

- **Interactivity API 三項棄用改為移除**：唯一 ID 要用三個連字號（`data-wp-watch---log`），兩個連字號的寫法會被略過，`data-wp-on` 類的指令則會把後綴當成事件名稱，處理函式永遠不會執行；在指令裡用 `!` 否定一個函式不再呼叫它；`data-wp-ignore` 被移除。
- **REST API 回應格式改變**：修訂版與自動儲存只回傳有註冊給修訂版的 meta（可用 `wp_post_revision_meta_keys` 加入）；留言端點的 `status` 參數現在一律是陣列，拿字串比對會失敗。
- **媒體上傳路徑改變**：在 Chromium 137 以上的瀏覽器，媒體庫上傳改走 `/wp/v2/media` → `/sideload` → `/finalize`，`$_POST['action']` 不再是 `upload-attachment`、也不會定義 `DOING_AJAX`。靠這些判斷上傳的外掛會漏抓；想恢復 7.1 行為，可用 `wp_client_side_media_processing_enabled` 篩選器回傳 false。多站網路的每個縮圖尺寸現在都會計入上傳配額。
- **其他小改變**：本機環境沒定義 `WP_DEBUG` 時預設為 true；網站目錄裡有 `.git` 檔（例如 Git worktree、submodule）會被視為版本控制，**不再自動更新**，可用 `automatic_updates_is_vcs_checkout` 篩選器覆寫；`COMPRESS_SCRIPTS`、`COMPRESS_CSS`、`ENFORCE_GZIP` 不再有作用；`@wordpress/components` 不再內建 Emotion。

建議動作：有打包 `@wordpress/*` 套件的外掛請重新建置；會判斷上傳請求、讀取修訂版 meta 或用到 Interactivity API 的程式，先在 7.2 測試站確認。

→ [原文（WordPress 開發者部落格）](https://developer.wordpress.org/news/2026/12/whats-new-for-developers-december-2026/)

### ExtendThemes／Kubio 事件後續：曝險時段確定，Kubio 仍下架

上期報導的 ExtendThemes 外掛通知被植入惡意程式事件，廠商已公布事件說明：攻擊者入侵 Kubio 用來推送後台通知的伺服器，從 **12/6 清晨 4:25 到 12/7 晚上 10:18（台北時間）** 之間送出惡意通知。這段時間內，只要有管理員登入過使用 Kubio 的網站後台，網站就算曝險；Kubio PRO 也一樣。廠商已關掉整個通知系統，WordPress.org 也替 Kubio 推送了自動更新，擋下這則惡意通知。

不過**更新外掛不會清掉已被建立的帳號與檔案**。廠商提供一個免費的檢查外掛，可以找出攻擊留下的帳號與檔案；有發現的話，建議還原 12/6 清晨 4:00（台北時間）以前的備份，再更新 Kubio、更換所有管理員密碼，沒有備份就用檢查外掛清除後再做一次完整掃描。

外掛目錄方面，One Page Express Companion 1.6.58 與 iConvert Email Marketer 1.2.2 已重新開放下載，兩者都拿掉了遠端通知功能；Kubio、Colibri Page Builder、Mesmerize Companion、Materialis Companion、SiteLeads、iConvert Promoter 到 12/14 仍是關閉狀態（官方標示為等待完整審查的暫時關閉）。Wordfence 也補充，有 Colibri Page Builder PRO 用戶回報 1.0.432-pro 有同樣的通知顯示問題，但尚未經獨立驗證；PRO 版不經 WordPress.org 更新，要向廠商取得修正。

建議動作：有用 One Page Express Companion、iConvert Email Marketer 的，更新到上述版本以上；其他仍關閉的外掛，在廠商推出經確認的修正前，維持停用或擋掉通知網址。曝險時段內登入過後台的 Kubio 網站，務必照上期的方法檢查資料庫裡的隱藏管理員與 `mu-plugins` 檔案。

→ [原文（Kubio 事件說明）](https://kubiobuilder.com/security-incident-dec-5th/)
→ [原文（Wordfence 12/9 更新）](https://www.wordfence.com/blog/2026/12/extendthemes-supply-chain-compromise/)

### Gutenberg 24.6：區塊可以旋轉、縮放，編輯器「建議模式」提案進入實驗

Gutenberg 外掛 24.6 於 12/10 推出，新增「Transform」設計工具，可以旋轉、縮放區塊或在 X／Y 軸位移，而且不影響周圍版面；首波支援群組、標題與影片區塊，預設不顯示，佈景主題有開 `appearanceTools` 或新的 `settings.transform` 才會出現。網站標誌區塊可以加框線與陰影，影片區塊可加框線，文章標題可加文字陰影；圖片燈箱會一起顯示圖說；整個區塊庫也已改寫成 TypeScript。

同一週，核心團隊提案把「建議模式（Suggestion Mode）」放進 Gutenberg 實驗功能：審稿的人修改內容時不會直接生效，而是變成一則建議，作者可以逐一接受或拒絕，概念類似 Google 文件的「建議」與 Word 的追蹤修訂。提案也提到，AI 代理可以用同樣方式提出修改建議，讓作者保有最後決定權。

→ [原文（Gutenberg 24.6）](https://make.wordpress.org/core/2026/12/10/whats-new-in-gutenberg-24-6-9-december/)
→ [原文（建議模式提案）](https://make.wordpress.org/core/2026/12/10/proposal-a-suggestion-mode-experiment/)

### 官方 AI 外掛 1.6.0：在後台跟 AI 對話管理網站

WordPress 官方 AI 外掛 1.6.0 於 12/8 推出，新增兩項實驗功能。**AI Workspace** 是一個專屬的對話畫面，可以問網站相關問題、找文章、找某個設定在後台哪裡，也能請它建立草稿或範本、建議修改文章標題、摘要或內容。它只能用目前使用者的權限讀取內容，要寫入任何東西時會先列出確切的修改內容，按核准才會執行；預設只開放給管理員，對話紀錄也會納入個人資料匯出與清除流程。**Content Gap Suggestions** 則會依 Jetpack Stats 提供的外部搜尋關鍵字，在儀表板提出可以補寫的主題，只產生草稿、需要人工審核才會發布。

→ [原文（AI 1.6.0）](https://make.wordpress.org/ai/2026/12/08/whats-new-in-ai-1-6-0/)

---

## WooCommerce／電商

### WooCommerce 11.3.2 安全更新：9.8.7 以後的版本都受影響

WooCommerce 官方 12/11 凌晨（台北時間）發布安全公告：**9.8.7～11.3.1** 有安全問題，可能讓人未經授權存取商店資料或修改商店，請盡快更新到 **11.3.2**。11.3.2 強化了商店通知與迷你購物車商品資訊的顯示安全，另外修正結帳區塊載入時偶爾出現「購物車在結帳時已變更」錯誤、以及 PHP 8.5 的棄用提示。

必須留在舊版線的商店，官方 12/11 補上各版修補包：9.8.8、9.9.8、10.0.7、10.1.5、10.2.5、10.3.9、10.4.5、10.5.4、10.6.3、10.7.1、10.8.2、10.9.5、11.0.2、11.1.3、11.2.3。官方提醒，就算開了自動更新也要確認實際安裝的版本；未經授權存取資料可能不會留下明顯痕跡，建議到「使用者」檢查有沒有不認識的管理員、到「外掛」檢查有沒有不是自己裝的外掛。

另外，WooCommerce 11.4 在 12/8 推出 Beta 2，正式版仍排在本週（12/14 當週）。

建議動作：代管多個客戶商店的，逐站確認版本，包括對外公開的測試站與開發站。

→ [原文（WooCommerce 安全公告）](https://developer.woocommerce.com/2026/12/10/security-update-for-woocommerce-9-8-7-11-3-1/)
→ [原文（WooCommerce 11.3.2 發布說明）](https://developer.woocommerce.com/2026/12/10/woocommerce-11-3-2/)

### 綠界官方 WooCommerce 外掛 1.1.2612081：物流狀態通知加上驗證，最低要求 WooCommerce 11.3.1

綠界 ECPay Ecommerce for WooCommerce 12/9 推出 1.1.2612081，屬於安全性修正：接收綠界物流貨態回傳時，改為先通過驗證機制再讀取資料，寫進訂單備註的物流訊息也會先做 HTML 跳脫，避免偽造的通知把內容寫進訂單。

要注意的是，這版把**最低 WooCommerce 版本從 8.3.0 提高到 11.3.1**，README 標示的測試環境也更新為 WordPress 7.1、WooCommerce 11.3.1、PHP 8.3。還在用舊版 WooCommerce 的商店，請先升級 WooCommerce（建議直接到上一則的 11.3.2）再更新綠界外掛。

→ [原文（綠界 GitHub 版本發布）](https://github.com/ECPay/Woocommerce_ECPAY/releases/tag/1.1.2612081)
→ [原文（外掛頁）](https://wordpress.org/plugins/ecpay-ecommerce-for-woocommerce/)

### Pay with PAYUNi 1.9.0：自動取消未付款訂單前，先向統一金流查一次

WPBrewer 開發的統一金流（PAYUNi）外掛 1.9.0 於 12/7 推出，處理的正是「顧客付了錢、訂單卻被自動取消」的問題：WooCommerce 的保留庫存時間到、準備取消未付款訂單之前，會先向 PAYUNi 查詢交易狀態，已付款或狀態不明的訂單會保留下來，並加上訂單備註、寄信通知。其他重點：

- 新增 Click to Pay 付款方式，支援退款。
- 新增通知信設定，訂單需要人工確認時寄信給員工。
- 只有 PAYUNi 的背景通知（Notify）能改變訂單狀態；感謝頁、訂單狀態輪詢和後台「查詢」按鈕都不再改狀態；同一張訂單舊的付款嘗試送來的通知，也不會再改動訂單。
- 記錄檔與查詢備註只保留必要欄位，不再記錄卡號資料、Email 與繳費代碼；除錯記錄預設關閉。

建議動作：先前開過除錯記錄的商店，到「WooCommerce → 狀態 → 記錄」刪除舊的 PAYUNi 記錄檔。

→ [原文（Pay with PAYUNi 外掛頁）](https://wordpress.org/plugins/wpbr-payuni-payment/#developers)

### WooCommerce Stripe 11.3.0：待付款訂單自動回補

WooCommerce Stripe 金流 11.3.0 於 12/9 推出，新增自動找回「Stripe 已付款、訂單卻停在待付款」的機制，後台也能手動查詢付款狀態；使用 Adaptive Pricing 的訂單，在 Stripe 仍可能確認付款的期間不會被當成未付款自動取消。另外，有新爭議款時不再寄出「訂單失敗」通知信（可用 `wc_stripe_send_failed_order_email_for_dispute` 篩選器恢復），中斷連結 Stripe 帳號時可以一併撤銷 Connect API 金鑰，快速結帳與區塊結帳的效能也有改善。

→ [原文（Stripe 外掛更新紀錄）](https://wordpress.org/plugins/woocommerce-gateway-stripe/#developers)

### 電商相關外掛漏洞

- **WooCommerce Multilingual & Multicurrency**（WPML 的 WooCommerce 多語系與多幣別外掛，約 10 萬個安裝）5.9.2 以前（CVE-2026-141060，CVSS 9.4）：未登入者可以讓網站執行任意程式碼；12/2 推出的 5.9.2 已修補，目前最新版即 5.9.2。

→ [原文（CVE-2026-141060）](https://www.cve.org/CVERecord?id=CVE-2026-141060)
→ [原文（WPML 版本紀錄）](https://wpml.org/version/wpml-multilingual-multicurrency-for-woocommerce/)

---

## 資安

### 其他高風險漏洞

- **Yoast SEO**（1,000 萬個以上安裝）28.9 以前（CVE-2026-140996，CVSS 8.8）：跨站請求偽造（CSRF），攻擊者要誘使已登入的使用者點連結或開啟特製頁面才能利用；上期介紹的 29.0 已修補。
- **Code Snippets**（100 萬個以上安裝）4.1.0 以前（CVE-2026-120525，CVSS 8.8）：攻擊者只要誘使管理員點下特製連結，就能借管理員身分建立並執行任意 PHP 程式碼；4.1.1 已修補。12/7 推出的 4.2.0 進一步強化：用短代碼或區塊公開顯示片段程式碼時，該片段必須開啟「Show this code publicly」，「執行 PHP」等選項也改成每個片段各自設定，更新後會列出需要檢查的片段。
- **BackWPup**（約 40 萬個安裝）5.7.8 以前（CVE-2026-119633，CVSS 8.8）：訂閱者以上的帳號可以先埋入惡意資料，等管理員用「遷移網址（Migrate URL）」功能還原備份時，在伺服器上執行程式；請更新到 5.7.9 以上。
- **ProfilePress**（約 10 萬個安裝）4.18.1 以前（CVE-2026-131840，CVSS 9.1）：未登入者可以把全站舊版 WP User Avatar 的大頭貼附件連同檔案一次刪光；請更新到 4.18.2 以上。

→ [原文（Yoast SEO）](https://www.cve.org/CVERecord?id=CVE-2026-140996)
→ [原文（Code Snippets）](https://www.cve.org/CVERecord?id=CVE-2026-120525)
→ [原文（BackWPup）](https://www.cve.org/CVERecord?id=CVE-2026-119633)
→ [原文（ProfilePress）](https://www.cve.org/CVERecord?id=CVE-2026-131840)

---

## 外掛動態

### Jetpack 16.5：新版統計頁全面取代舊版，AI 代理可用功能預設開啟

Jetpack 16.5 於 12/10 推出，舊的統計（Stats）頁面正式由新版取代，原本的選單與連結都會開到新版。另一個要注意的改變：Jetpack 的 Abilities（統計、備份、電子報、監控、社群分享、模組與連線狀態等）改成**預設開放給 AI 代理使用**；不想開放的網站，可以用 `jetpack_wp_abilities_enabled` 篩選器回傳 false 關閉。

→ [原文（Jetpack 更新紀錄）](https://wordpress.org/plugins/jetpack/#developers)

### Fluent Forms 7.0：後台全面改版，加強付款與上傳安全

表單外掛 Fluent Forms（約 80 萬個安裝）12/11 推出 7.0.0，後台介面重新設計，速度更快、支援深色模式，嵌入與串接設定可以就地完成；表單編輯新增大綱、快速新增欄位與批次刪除欄位，並可直接切換 CAPTCHA。安全方面強化了 Stripe 結帳驗證與付款金鑰保護，以及表單設定、提交資料、優惠券、上傳與匯入的安全性。這版也修正了搭配舊版 Pro 時，串接設定無法儲存與樣式錯亂的問題。

→ [原文（Fluent Forms 更新紀錄）](https://wordpress.org/plugins/fluentform/#developers)

### ACF 6.8.13：前台表單改用驗證權杖，更新後記得清快取

Advanced Custom Fields 6.8.13 於 12/10 推出，是一次以安全性為主的更新：欄位 JavaScript、連結欄位、彈性內容欄位與 WYSIWYG 欄位都加強了跳脫與防護。影響最大的是前台表單：用 `acf_register_form()` 註冊的表單，送出時必須帶有和表單 ID、目標文章相符的權杖；`acf_form()` 的送出與 AJAX 驗證，也只接受該表單實際顯示或目前使用者可編輯的欄位。

建議動作：官方提醒，頁面有前台 ACF 表單、又有開頁面快取的網站，更新後要清除頁面快取；自訂表單若直接呼叫 `acf/validate_save_post`、沒有使用 `acf_form()` 權杖，可用新的 `acf/form/skip_ajax_grant_check` 篩選器排除。

→ [原文（ACF 更新紀錄）](https://wordpress.org/plugins/advanced-custom-fields/#developers)

---

## 台灣站務與活動

### 高雄小聚：用 Codex 做 WordPress＋n8n 一鍵部署工具（12/15 週二）

12/15（二）19:00–21:00，Second Space RED（高雄市新興區七賢一路 294 號）。主題是用 Codex 做一個 WordPress 和 n8n 的一鍵部署工具。場地費 100 元（可線上付款、LINE Pay 或現場付現）。要先到 Miso 報名取得通知信，18:30–21:00 在大門旁鏡頭前出示信裡的簽到憑證才能進場。也歡迎報名 5～30 分鐘的分享，或帶著 WordPress 問題來問。

→ [活動頁](https://www.meetup.com/kaohsiung-wordpress-meetup/events/317745305/)

### 台南小聚：第一次做 AI 影片就上手（12/17 週四）

12/17（四）19:00–21:00，三皇三家歸仁店（臺南市歸仁區中山路三段 28 號）。講者到現場揭曉，報名滿 6 人才開課。18:00 起可以先到現場吃飯；低消一人一份點心或飲料。搭高鐵到台南站的，報名時告知主辦，18:30 可一起搭車到會場。

→ [活動頁](https://www.meetup.com/kaohsiung-wordpress-meetup/events/317669572/)

### 新竹小聚：一人公司如何建立失聯判斷與交接機制（12/19 週六）

12/19（六）14:00–17:00，FOXLOVE COFFEE（新竹市林森路 281 號，近新竹火車站），免費參加，低消一杯飲料。講者大邵分享一人公司萬一突然失聯，客戶的網站、帳號和流程要怎麼交接。另有 5 分鐘閃電講（可現場報名）與自由交流。

→ [活動頁](https://www.meetup.com/hsinchu-wordpress-meetup/events/317495214/)

### 台北彩虹小聚：一人經營的小眾 Podcast，做了哪些成長實驗（12/21 週一）

12/21（一）18:30–21:30，台灣性別平等教育協會（臺北市中正區羅斯福路三段 218-2 號 3 樓），免費入場、現場有點心。講者 Harry（范綱栓）分享經營 Podcast《妖你聽新聞》的定位、一個人的製作流程與 AI 省時方法、IG 與 YouTube 導流、業配，以及時事節目的風險管理。歡迎所有人參加。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317700992/)

### 桃園小聚 #64 年度壓軸場（12/26 週六）

12/26（六）14:00–20:00，南島走廊（桃園市大園區大成路二段 100 號 1 樓 1-4 室），免費參加。每人可上台 10 分鐘分享今年的專案、學到的工具、接案心得或明年目標（報名時填主題即可），也有主題桌交流；16:30 交換禮物（自由參加，價值 200～300 元），17:30 起年度共餐。

→ [活動頁](https://www.meetup.com/taoyuan-wordpress-meetup/events/317393412/)

### 台北小聚尾牙（12/30 週三）

12/30（三）19:00–21:30，言文字｜台灣人才聚落（臺北市中正區重慶南路一段 11 號）。尾牙加上閃電講大亂鬥，歡迎報名分享；流程包括夥伴主題與學習心得分享、閃電講與互動交流。場地可用餐，請自備水壺、離開時帶走垃圾。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317777062/)

---

## 在地工作室與教學部落格

### 傑哥架站教室：Bricks 區段模板與 404 頁，重複區塊改一次全站跟著變

接續上一篇員工頁，這篇處理兩件事。第一是「區段模板」（Section Template）：首頁和「關於我們」結尾都有一段幾乎一樣的「加入 LINE 好友」區塊，作者在區段上按右鍵存成模板，再用 Template 元素放回各頁面。要注意的是，若用「手動插入」，等於複製一份進頁面，之後改模板不會同步；用 Template 元素放置，改一次模板，所有用到的頁面都會一起變。判斷要不要做成區段模板，作者給三個問題：會出現在兩頁以上、各處內容一模一樣、之後想一次全改。內容相同的大區塊用區段模板，結構相同但內容不同的小單位（例如文章卡片）則用元件。

第二是 404 頁：用 Bricks 的 Error Page 範本做一頁，放「找不到頁面」說明、回首頁按鈕、最新 3 篇文章與 LINE 區塊。作者提醒，404 頁可以自由設計，但狀態碼必須真的回 404，不能是 200，否則 Google 會把它當一般頁面；可以用瀏覽器開發者工具的 Network 分頁檢查。另外，作者建議中小型形象站乾脆關掉站內搜尋，避免有人利用搜尋結果頁塞垃圾字詞或連結。

→ [原文（傑哥架站教室）](https://jclassroom.net/bricks-section-template-404-page/)

### 金城事務所：兩步驟驗證五種方式比較，站長該讓客戶用哪一種？

作者把常見的登入驗證分成兩類：在密碼後面多加一關的（驗證器 App、簡訊驗證碼、Email 驗證碼），以及乾脆不用密碼的（通行密鑰 Passkey、Email 登入連結）。通行密鑰安全性最高，但手機要 iOS 16 或 Android 9 以上，用手機掃電腦 QR Code 時要開藍牙，Linux 和較舊的 Windows 也常跑不起來；驗證器 App 免費、斷網也能用，卡在步驟多，很久才登入一次的人常忘記自己裝過；簡訊不用裝東西，但每一則都要錢，偶爾還會延遲。作者自己近 800 位客戶改用 Email 登入連結（15 分鐘失效、只能用一次），忘記密碼的詢問明顯變少，用 AWS 寄信約每千封 0.1 美元。結論是：客戶多又不常登入就用 Email，客戶手機多半較新可以加開通行密鑰，一個人管站則用驗證器 App 最穩；簡訊不建議用在管理員這類重要帳號。

→ [原文（金城事務所）](https://iseeu.tw/two-step-verification-types/)

### 哈拉設計：WordPress 電商網站的 6 層資安防護

把電商網站比喻成有收銀台的店面，分六層來顧：一、登入：管理員越少越好、不用 admin 當帳號、開兩步驟驗證、限制登入失敗次數，員工改給 WooCommerce 的「商店經理」權限（能處理訂單和商品，但不能裝外掛、改設定）。二、Cloudflare：後台登入頁可只開放台灣連線，但結帳與金流回傳網址不能被擋，否則會出現客人付了錢、訂單卻顯示未付款；被攻擊時也不要直接開最嚴格模式，那會一起擋掉金流通知與 LINE 等串接，應改用針對性的規則。三、更新：至少每月檢查一次，用不到的外掛要刪除而不只是停用，不用破解版。四、金流：讓客人跳到金流公司頁面刷卡，卡號不經過自己的主機；突然湧進大量小額訂單多半是盜刷測卡，結帳頁要加驗證碼。五、每天備份到主機以外的地方，並實際還原過一次。六、裝資安外掛與停機通知。文末附老闆自己 5 分鐘就能做的檢查表，以及自家維護服務介紹。

→ [原文（哈拉設計）](https://dianroot.com/wordpress-ecommerce-security-checklist/)

---

## 主機商觀點

### Kinsta：PHP 8.6 效能實測，從 8.5 升上去幾乎沒差，從 7.4 升差很多（廠商立場）

PHP 8.6 於 11/19 推出，WordPress 7.2 也已正式支援。Kinsta 12/10 公布用 13 套 CMS 與框架實測 PHP 8.2～8.6 的結果，WordPress 與 WooCommerce 另外比到 PHP 7.4。重點：已經在 PHP 8.5 的話，升到 8.6 幾乎沒有效能差異（13 套裡有 11 套差距在 3% 以內）；還在 PHP 7.4 的差距就明顯了。以 WordPress 7.2 首頁為例，每秒可處理的請求從 PHP 7.4 的 58 次提高到 8.6 的 62 次；WooCommerce 11.3.1 商店頁每次請求的記憶體高峰從 16.7 MB 降到 11.7 MB，約少 30%。另外，開啟 PHP 的 JIT 編譯器後，WordPress 每秒請求數多 9～12%、WooCommerce 約 6%，比單純升級 PHP 版本更有感；但 JIT 會多占共享記憶體，效果也取決於佈景主題與外掛的程式，建議先在測試站試。測試只用預設佈景主題與範例資料，沒有涵蓋各站自己的外掛與客製程式。

建議動作：還在 PHP 7.4 的網站，先換到仍在維護的 PHP 8.x 版本，不必等 8.6；PHP 8.6 的安全性支援到 2030/12/31。

→ [原文（Kinsta）](https://kinsta.com/blog/php-benchmarks/)
→ [原文（PHP 支援版本表）](https://www.php.net/supported-versions.php)

### WP Engine：首頁打得開，不代表網站「可用」（廠商立場）

WP Engine 12/12 的文章主張：衡量網站可不可用，不能只看首頁有沒有回應，要看「最重要的那件事」做不做得成——電商是顧客能否結完帳，媒體是讀者能否看到內容、編輯能否發文，B2B 網站是詢問表單有沒有真的送到。常見情況是商品頁正常、結帳錯誤卻一直增加，因為結帳要經過程式、資料庫與第三方金流，任何一個出問題，一般的監控都還是顯示正常。建議事先寫好：關鍵任務是什麼、用什麼訊號判斷它壞了、誰有權暫停部署、限流或回滾；遇到流量暴增時，先確認自動流量真的在拖垮關鍵任務，再用可撤回、針對性的方式限制，並檢查有沒有誤傷真人訪客、自己的串接與搜尋引擎爬蟲；修好後要實際跑一次測試訂單或測試表單，不能只看錯誤率。文中穿插自家快取、防火牆與備援方案的介紹。

→ [原文（WP Engine）](https://wpengine.com/blog/prevent-wordpress-downtime/)

---

## 影音

### 犬哥網站：讓 Claude 透過 MCP 直接操作 WordPress 做形象網站（約 22 分鐘）

犬哥 12/10 的實作影片，示範讓 Claude 透過 MCP 連進 WordPress，直接安裝外掛、做頁面，用 Elementor 搭配 Unlimited Elements 做出一個早午餐店的形象網站首頁，最後再請 AI 建立部落格與「最新消息」頁面和範例文章。影片強調 AI 做完之後，仍然可以進 Elementor 手動改文字、圖片與排版，中段也分享幾個 Elementor 的操作技巧。說明欄列出的 MCP 工具 Novamira，官網寫明可讓 AI 代理在網站上執行 PHP、查詢資料庫、讀寫檔案，權限很大，建議先在測試站練習。說明欄附有主機推廣連結與課程介紹。

→ [影片](https://www.youtube.com/watch?v=Yu2aSKMRKMU)

---

## 社群熱議

### Reddit r/WordPress：2027 年沒有 WordCamp US

有人貼出 Matt Mullenweg 在 WordPress Slack 的訊息截圖：WP Engine 訴訟的審判訂在 2027/10/19，在美國加州北區聯邦地方法院進行，預計 10 天；他說準備辯護會用掉從現在到那時的幾乎所有時間與資源，所以不打算參加任何 WordCamp 或 WordPress 活動，也「沒有規劃」2027 年的 WordCamp US。目前 WordCamp US 2027 的官網仍只寫「early planning stages」，沒有城市與日期。留言大多不認同把活動和個人出席綁在一起，認為 WordCamp US 本來就不只是為了某一個人；也有人提到身邊有人正是因為他出席而不去 WordCamp。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1ygh88z/no_wcus_2027/)
→ [原文（WordCamp US 2027 官網）](https://us.wordcamp.org/2027/)

### Reddit r/WordPress：佈景主題市集對新作者關門，主題還賣得出去嗎？

發文者發現 ThemeForest 不再接受新作者，問大家主題與外掛市場是不是已經沒戲。Envato 官方說明確實寫到目前不開放新作者申請，而且「佈景主題」與「程式碼」類別在這個階段不會重新開放。留言的分歧很明顯：有人改在自己的網站賣主題與外掛，一次付費、終身更新；有人認為小型開發者不靠訂閱很難撐下去；也有人觀察到 AI 生成、針對特定需求的佈景主題與外掛確實在吃掉通用型產品的銷量。一位長期賣外掛的開發者認為市場沒死，只是通用型產品會越來越難賣，寫程式從來不是最難的部分，維護、客服和銷售才是，「通路」會比開發更難。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1yfw3ls/so_all_theme_marketplaces_are_now_dead_do_you/)
→ [原文（Envato：暫停作者申請）](https://help.author.envato.com/hc/en-us/articles/53981083605913-Author-applications-are-paused)

### Reddit r/WordPress：不想馬上升 7.2，7.1 還會有安全更新嗎？

發文者想等別人先試過 7.2 再升級，問 7.1 能撐多久。WordPress.org 的官方說法是：正式支援的只有最新的主版本，舊版本的安全修補是「好意」往回移植，沒有保證、沒有期限，也沒有長期支援版（LTS）。留言建議的做法：保留小版本自動更新，就會繼續收到 7.1.x 的修補而不會被自動升到 7.2；想等的話，等 7.2.1 推出再升級是常見習慣，升級前先備份、在測試站試過。WordPress.org 團隊成員也回覆，7.2 在推出前已經過多個 Beta 與 RC 測試。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1yigm6n/how_long_will_71_be_securityupdated/)
→ [原文（WordPress 支援版本政策）](https://wordpress.org/documentation/article/supported-versions/)

### Reddit r/WordPress：自動載入選項查起來很小，網站健康狀態卻一直警告？

發文者提醒：從 WordPress 6.6 起，每次載入頁面會自動讀取 autoload 欄位為 `yes`、`on`、`auto`、`auto-on` 四種值的選項，而外掛新存的設定若沒指定，多半會存成 `auto`。很多網路上的舊 SQL 語法只查 `autoload = 'yes'`，結果漏掉最大的那幾筆，看起來很乾淨，「網站健康狀態」卻一直警告。查詢時要改成 `WHERE autoload IN ('yes','on','auto','auto-on')`。發文者也說 WP-CLI 的 `wp option list --autoload=on` 有同樣問題，不過這點已在 WP-CLI 3.0 修正，舊版才需要注意。留言補充：找到很大的選項，不要直接改成不自動載入，先備份、確認是哪個外掛的設定，並在測試站試過。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1yf33sn/heads_up_if_your_wp_options_autoload_audit_doesnt/)
→ [原文（wp_autoload_values_to_autoload 函式說明）](https://developer.wordpress.org/reference/functions/wp_autoload_values_to_autoload/)

### Reddit r/WordPress：你用慘痛代價學到的 WordPress 教訓？

70 多則留言，幾個實用的：接手別人的舊站，常常比重做還麻煩，有人說接手的網站大約三分之一最後都重做；換網域或從 http 改 https 時，不要直接在 SQL 匯出檔裡尋找取代，因為很多設定是 PHP 序列化字串、內含字串長度，網址長度一變就會默默壞掉、小工具和自訂設定消失，應改用 `wp search-replace` 並先加 `--dry-run` 看會改到什麼；刪除舊管理員帳號前，記得把文章指派給新帳號；自己寫的函式要故意餵格式錯誤的資料測試。發文者自己的教訓是：更新前就要先備份，不是看到白畫面才想到。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1yiyqm0/whats_the_wordpress_lesson_you_learned_the_hard/)

### Reddit r/woocommerce：黑五結帳沒事，後台卻慢到不行，瓶頸在哪？

發文者的商店平常每月約 1,500 筆訂單，黑五週就有 900 筆。前台靠頁面快取與 Redis 撐住，後台卻很慘：訂單列表要 10 秒以上、批次改狀態逾時、物流外掛產生標籤跑了 20 分鐘。留言的共識是：後台不走頁面快取，每次點擊都直接打到 PHP 與資料庫，所以前台順不代表後台沒事。建議依序檢查：有沒有啟用 HPOS（高效能訂單儲存），已啟用的話相容模式是否還開著（每筆訂單同時寫兩套資料表，批次更新時容易卡住）；打開 MariaDB 慢查詢記錄、用 Query Monitor 找慢的查詢；清理 Action Scheduler 的舊資料與自動載入選項；物流外掛是否一筆一筆處理標籤。也有人提醒，只調高 PHP 的執行時間沒用，Nginx 的 `fastcgi_read_timeout` 預設 60 秒到了照樣回 504；調高 PHP-FPM 的 `pm.max_children` 之前，先比較有沒有跑標籤時的差異，避免記憶體不夠用。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1yfylnf/our_checkout_held_up_over_black_friday_but_the/)

### Reddit r/woocommerce：WooPayments 明年 1 月將自動替商店開啟 Klarna

發文者貼出 WooPayments 寄來的通知：2027/1/13～1/27 之間，會替已更新到 WooPayments 11.4.0 以上、所在國家可用 Klarna 的商店自動開啟 Klarna（可一次付清、延後付款或分期），不想要的商店要自己選擇退出。Woo 12/8 的官方公告也證實，Klarna 成為 WooPayments 的首選彈性付款合作夥伴，2027 年 1 月起會自動提供給超過 14 萬家符合資格的既有商店。留言的不滿主要在「預設開啟、要自己退出」，以及 Klarna 的手續費比刷卡高；也有店家說用 Klarna 的顧客客單價明顯較高。有人提醒 1 月更新外掛後，再回設定頁確認一次。WooPayments 的支援國家目前不含台灣（有香港、日本、新加坡），這則主要給在海外登記公司、使用 WooPayments 的商店參考。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1yfy518/klarna_will_be_activated_automatically_in_january/)
→ [原文（Woo 官方公告）](https://woocommerce.com/posts/woo-klarna-preferred-partner/)
→ [原文（WooPayments 支援國家）](https://woocommerce.com/document/woopayments/compatibility/countries/)

---

## 職缺（近 7 日）

本期職缺來自 104 與 1111，分布在台北、台中與高雄，有以 WordPress 為職稱的網站設計職，也有要求自行建置維護 WordPress 網站的前端設計，以及客製佈景主題與外掛的 PHP 開發職。

### 104｜WordPress 網站設計師（滿兆國際）
台中北區；待遇面議（經常性薪資 4 萬元以上），需具備 UI/UX 設計能力。用 Brizy、Elementor 建置 WordPress 多站點，並負責外掛與後台管理。（更新日期 12/10）

→ [職缺](https://www.104.com.tw/job/98e7w)

### 104｜WordPress 網頁設計／SEO 網路行銷專員（彩睿企業）
高雄新興；月薪 40,000～50,000 元。以 WordPress 架站，需熟悉 WordPress，並能搭配 Elementor Pro 與 Astra 佈景主題製作網站。（更新日期 12/10）

→ [職缺](https://www.104.com.tw/job/7nqbp)

### 104｜網頁美術設計師（UI/UX／WordPress）（慈濟傳播人文志業基金會）
台北北投；月薪 40,000 元以上。需熟悉 WordPress 的設計、前後台架構與維護，包括 Divi 與外掛運用。（更新日期 12/09）

→ [職缺](https://www.104.com.tw/job/8gwu3)

### 1111｜網站前端設計師（政久興業）
台北內湖；面議（經常性薪資 4 萬元以上）。需能獨立建置與維護 WordPress 網站，包括外掛與相關設定。（更新日期 12/11）

→ [職缺](https://www.1111.com.tw/job/133049293)

### 1111｜PHP 程式開發工程師（獨家報導）
台北大安；月薪 29,500～45,000 元。需有 WordPress 客製化經驗，能開發佈景主題與外掛。（更新日期 12/14）

→ [職缺](https://www.1111.com.tw/job/80221905)

---

*《WP 台灣週報》獨立研究一手來源出刊。線上目錄：https://oberonlai.github.io/wp-taiwan-weekly/*
