# WP 台灣週報 · 第 15 期

**出刊日：** 2026-12-07

本週重點：外掛廠商 ExtendThemes 用來在後台顯示促銷通知的伺服器被動了手腳，旗下 Kubio 等外掛會把惡意程式碼帶進 wp-admin，管理員一打開後台就被建立隱藏管理員帳號，WordPress.org 已在 12/6 關閉 8 個相關外掛。WP Rocket 11/19 修補的遠端執行程式碼漏洞，從 11/25 起遭到大規模攻擊，更新之外還得檢查有沒有被留下檔案。WordPress 7.2 推出 RC4、RC5，正式版就在明天（12/8）晚上 11 點（台北時間）。台灣這邊，RY Tools 加強了記錄檔下載與刪除的權限檢查，也拿掉上一版留下的測試程式碼。WooCommerce 11.4 進入 Beta，12/14 當週推出，結帳可以設定成不預選付款方式。活動有 12/17 台南、12/19 新竹與 12/21 台北彩虹小聚。

---

## 本週熱點

### ExtendThemes 通知被植入惡意程式：Kubio 等 8 個外掛已被關閉

Wordfence 12/6 晚間（台北時間）發出警告：外掛與佈景主題廠商 ExtendThemes 的外掛，會定期向廠商自己的伺服器抓「促銷通知」顯示在後台，但顯示前沒有過濾內容。攻擊者控制了廠商的兩個通知來源，塞進一段惡意程式碼。只要有管理員登入後台、看到這則通知，瀏覽器就會在背景替攻擊者建立新的管理員帳號、上傳一個名為「WP Object Cache Extension」的假外掛，再建立第二個隱藏的管理員帳號：註冊日期被改得比所有使用者都早，還會寫入一個 mu-plugin，讓這個帳號不會出現在後台使用者清單裡。帳號密碼會回傳給攻擊者。

整個過程不需要修改外掛檔案，也不需要外掛更新，用的是管理員自己的瀏覽器和登入狀態，所以伺服器記錄看起來就像正常操作。Wordfence 實際觀察到惡意程式透過 **Kubio AI Page Builder**（8 萬多個安裝）執行；另外 4 個舊外掛雖然也抓到同一則通知，但因為日期欄位錯誤沒有顯示，不過漏洞本身一樣存在。

受影響的外掛：

- Kubio AI Page Builder 2.9.5 以前
- Colibri Page Builder 1.0.392 以前
- Mesmerize Companion 1.6.179 以前
- One Page Express Companion 1.6.55 以前
- Materialis Companion 1.3.61 以前
- SiteLeads 1.3.0 以前
- iConvert Email Marketer 1.2.1 以前
- iConvert Promoter 1.3.0 以前

WordPress.org 外掛團隊已在 12/6 暫時關閉這 8 個外掛，等待完整審查，目前無法從官方下載修正版。

建議動作：有裝上述外掛的網站，先直接在資料庫查 `wp_users` 和 `wp_usermeta` 有沒有不認識的管理員（隱藏帳號在後台看不到，也不要相信註冊日期）；檢查 `wp-content/plugins/wp-object-cache-ext/` 資料夾（就算沒啟用也算）、`wp-content/mu-plugins/` 裡有沒有多出來的檔案，以及 `wp_options` 裡有沒有 `_wp_` 開頭、`_hd` 結尾的設定。修正版出來之前，可以用 `pre_http_request` 篩選器擋掉廠商的通知網址並刪除快取的通知資料；做不到就先停用外掛。發現入侵跡象，就把網站當作已被入侵處理，清除後更換所有管理員密碼、登出所有工作階段，並重新產生 `wp-config.php` 的安全金鑰。

→ [原文（Wordfence）](https://www.wordfence.com/blog/2026/12/extendthemes-supply-chain-compromise/)
→ [原文（Kubio 外掛頁）](https://wordpress.org/plugins/kubio/)

### WP Rocket 漏洞遭大規模利用：更新到 3.24.2 之後，還要檢查被留下的檔案

快取外掛 WP Rocket 的 CVE-2026-125812（CVSS 9.8）讓未登入的攻擊者，可以叫網站從攻擊者的伺服器下載檔案並存成 PHP，接著直接執行。受影響的是 **3.15～3.24.1**，而且有開「CSS 背景圖片延遲載入（LazyLoad for CSS background images）」或「本機託管 Google 字型（Self-host Google Fonts）」其中一項的網站；這兩個選項預設是關的，但做過效能調校的網站很常打開。

WP Rocket 在 11/19 推出 3.24.2 修補。資安公司 Patchstack 觀察到第一次攻擊出現在 11/25 晚間（台北時間），隔天就變成自動化的大規模攻擊，單日擋下數萬次。攻擊都打向 `/wp-admin/admin-ajax.php`、`action=rocket_beacon` 這個 WP Rocket 用來收集頁面量測資料的端點。

建議動作：馬上更新到 3.24.2 以上；授權過期、暫時不能更新的，到「WP Rocket → 頁面最佳化 → 圖片與媒體」把上面兩個選項關掉。**更新不會清掉已經被放進來的檔案**，有跑過舊版的網站請檢查 `wp-content/cache/background-css/`、`wp-content/uploads/`、`wp-content/wp-rocket-config/` 和 `wp-content/` 根目錄有沒有不該出現的 `.php` 檔（例如 `wp-media-*.php`），並在存取記錄裡搜尋 `rocket_beacon`，留意網站主機有沒有連到 `nip.io`、`trycloudflare.com` 等陌生位址。

→ [原文（WP Rocket 安全公告）](https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/)
→ [原文（Patchstack 攻擊分析）](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/)

### WordPress 7.2 明晚正式推出：RC4、RC5 收尾，7.2.x 維護版開始徵人

7.2 RC4 於 12/1 深夜（台北時間）推出，修正 Rich Text 復原、iOS 上的游標位置、媒體預覽與翻譯更新管理等問題，替傳統佈景主題恢復預設編輯器樣式，並強化 Notes 與表情回應的權限檢查。12/4 深夜再推出 RC5，比 RC4 多了 25 項修正，包括新預設佈景主題 Ipsum、`/random/` 隨機文章網址的邊界情況、以 HTML 編輯區塊時的選取問題等。RC5 也是 7.2 的字串最終凍結點，正體中文翻譯目前維持 100%。

正式版時程沒變：**12/8（二）晚上 11 點**（台北時間）推出，發布直播在 12/9 凌晨 0 點。

核心團隊這週也公布一項新做法：每次 Beta、RC 都會自動把外掛目錄最熱門的外掛逐一裝進測試版 WordPress，啟用後檢查前台與登入頁有沒有出現致命錯誤。對 RC4 測了前 250 名外掛（PHP 8.5、MySQL 9.7），約 4 分鐘跑完，全部通過。起因是 7.1 推出時，有個熱門外掛在部分網站出現致命錯誤。這只能抓到「網站直接掛掉」這類問題，功能是否正常仍要靠外掛作者與使用者自己測。

另外，官方正在徵求 7.2.x 維護版的發布負責人，12/11 前報名；7.2.1 何時推出，會依回報問題的嚴重程度與數量決定。

建議動作：正式站升級前先完整備份，最好先在測試站跑一次；外掛、佈景主題作者請把 readme 的「Tested up to」更新到 7.2。

→ [原文（RC4）](https://wordpress.org/news/2026/12/wordpress-7-2-release-candidate-4/)
→ [原文（RC5）](https://make.wordpress.org/core/2026/12/04/wordpress-7-2-release-candidate-5/)
→ [原文（熱門外掛相容性自動測試）](https://make.wordpress.org/core/2026/12/03/testing-popular-plugins-against-new-versions-of-wordpress/)
→ [原文（徵求 7.2.x 發布負責人）](https://make.wordpress.org/core/2026/12/03/call-for-wordpress-7-2-x-release-managers/)
→ [正體中文翻譯進度](https://translate.wordpress.org/locale/zh-tw/default/wp/dev/)

---

## WooCommerce／電商

### RY Tools 2026.12.1／2026.12.2：記錄檔權限再加強，移除測試程式碼

RY Tools for WooCommerce 12/1、12/2 連續推出兩版。2026.12.1 強化了記錄檔頁面：這個頁面原本就只有管理員能進入，新版在下載與刪除金流、物流記錄檔時再多檢查一次「匯出」權限，也補強了檔案路徑的判斷。2026.12.2 則移除了上一版不小心留下的測試程式碼。另外，外掛要求的 RY Tools Pro 最低版本提高到 2026.12.1，同時有裝付費版 Pro 的店家，兩個要一起更新。

→ [原文（RY Tools 外掛頁）](https://wordpress.org/plugins/ry-woocommerce-tools/#developers)

### WooCommerce 11.4 Beta：結帳可以不預選付款方式，12/14 當週推出

WooCommerce 11.4 Beta 1 於 12/1 推出，正式版排在 12/14 當週。商家比較有感的變化：

- **商品篩選放進任何商品集合**：把「Product Filters」區塊放進「Product Collection」區塊裡就能篩選，首頁也能用；同一頁多個集合可以各自篩選。原本篩選區塊放在集合外面的頁面，要移進去。
- **多選下拉篩選**：顏色、尺寸、分類、庫存狀態可以改成下拉選單，一次勾選多個。
- **全站每頁商品數**：區塊佈景主題可以在網站編輯器的商品目錄範本統一設定。
- **購物車與結帳按鈕套用全域按鈕樣式**：已經自訂按鈕 CSS 的商店，外觀可能會變，請先在測試站確認。
- **不預選付款方式**：新的 `woocommerce_default_payment_method` 篩選器可以讓結帳頁一開始不選任何付款方式，或預選指定方式（例如轉帳），沒有後台設定；不用這個篩選器的商店照舊。
- **HPOS 訂單資料健康檢查**：網站健康狀態會提醒訂單 meta 資料表異常膨脹。
- **AI 購物設定**：新的設定頁會檢查商品可見度、退換貨與隱私頁面，並可產生 `llms.txt`，讓 AI 代理找到商品與商店政策。

開發者要注意：11.4 內建 MPN（製造商零件編號）欄位，`_mpn` 改成內部屬性，用 `get_meta( '_mpn' )` 會出現 `doing_it_wrong` 警告，請改用 `get_mpn()`／`set_mpn()`；區塊結帳的草稿訂單不再觸發訂單 Webhook；購物車與結帳的大部分內層區塊改成實際顯示時才載入，掛在 `woocommerce_blocks_{區塊名}_block_registration` 的初始化程式要提早到 `init`（購物車、結帳、迷你購物車三個主區塊不受影響）。

→ [原文（WooCommerce 11.4 開發者重點）](https://developer.woocommerce.com/2026/12/01/woocommerce-11-4-pre-release/)
→ [原文（MPN 支援）](https://developer.woocommerce.com/2026/12/01/mpn-in-woocommerce-11-4/)
→ [原文（區塊整合掛鉤時機調整）](https://developer.woocommerce.com/2026/12/03/block-integration-hook-timing-11-4/)

### Square for WooCommerce 安全更新：可能少付甚至零元結帳

WooCommerce 官方 12/3 公告，Square for WooCommerce（約 8 萬個安裝）有兩個嚴重問題：開啟 Apple Pay／Google Pay 的商店，顧客可以讓訂單總額變成 0 元直接下單；Cash App Pay 與部分版本的信用卡付款，則可能只被扣一點錢、訂單卻顯示已付款，可下載商品會立刻交付。請更新到 5.5.4；必須留在 5.4.x 的，要自己到外掛頁「進階」下載 5.4.4 手動安裝，自動更新不會提供這個版本。更新不會修正過去的訂單，建議清查金額為 0、沒有交易編號卻已在處理中或完成的訂單。

→ [原文（WooCommerce 開發者部落格）](https://developer.woocommerce.com/2026/12/02/security-fix-square/)

### 電商相關外掛漏洞

- **Extra Product Options & Add-Ons for WooCommerce**（ThemeComplete 付費外掛）7.6.2 以前（CVE-2026-136988，CVSS 8.1）：搭配 WooCommerce Bookings 計算費用的路徑會略過檔案類型檢查，未登入者可以上傳 `.php` 檔；官方 7.6.3（12/3）已強化上傳驗證，目前最新 7.6.3.2。
- **FireBox**（WooCommerce 彈出視窗與購物車挽回，約 6 千個安裝）3.1.17 以前（CVE-2026-142640，CVSS 9.8）：短代碼參數可被拿來呼叫任意 WordPress 函式，未登入者能接管管理員帳號；請更新到最新版（目前 3.1.19）。

→ [原文（Extra Product Options）](https://www.cve.org/CVERecord?id=CVE-2026-136988)
→ [原文（Extra Product Options 更新紀錄）](https://epo.themecomplete.com/changelog/)
→ [原文（FireBox）](https://www.cve.org/CVERecord?id=CVE-2026-142640)

### WooCommerce 官方改推 WordPress Studio 當本機開發環境

WooCommerce 開發者文件改為推薦用 WordPress Studio 架本機商店。官方提供幾組商店藍圖（Blueprint），一行 `studio create --blueprint ...` 就能建出附示範商品的測試店；Studio 的命令列工具內建 WP-CLI 與 WC-CLI，可以直接建立測試顧客、優惠券。代理商也能做自己的藍圖，預先裝好常用外掛與設定。

→ [原文（WooCommerce 開發者部落格）](https://developer.woocommerce.com/2026/12/03/local-woocommerce-wordpress-studio/)

---

## 資安

### 其他高風險漏洞

- **Essential Widgets**（約 1 萬個安裝）3.2.1 以前（CVE-2026-142685，CVSS 9.8）：標籤雲短代碼的參數會被當成函式執行，未登入者可以接管管理員帳號；請更新到 3.2.2。
- **ActivityPub**（約 6 千個安裝）9.4.4 以前（CVE-2026-131965，CVSS 9.8）：快取留言裡的遠端媒體時沒有確實檢查，未登入者可以讓 PHP 檔被存進上傳目錄，主機允許上傳目錄執行 PHP 時就可能被遠端執行程式；請更新到最新版（目前 9.5.0）。
- **WP Remote Users Sync**（約 5 千個安裝）2.3.0 以前（CVE-2026-124997，CVSS 9.8）：多站同步密碼時只比對帳號名稱，來源站的訂閱者可以把目標站同名管理員的密碼改掉；請更新到最新版（目前 2.4.1）。

→ [原文（Essential Widgets）](https://www.cve.org/CVERecord?id=CVE-2026-142685)
→ [原文（ActivityPub）](https://www.cve.org/CVERecord?id=CVE-2026-131965)
→ [原文（WP Remote Users Sync）](https://www.cve.org/CVERecord?id=CVE-2026-124997)

---

## 外掛動態

### WP-CLI 3.0：2.0 之後首個大版本，升級前先看相容性

WP-CLI 3.0.0 於 12/2 推出，是 2.0 之後第一個大版本，合併了 1,444 個修改。要注意的改變：最低需求提高到 PHP 7.2.24；之後跨大版本更新要加 `--major`（`wp cli update --major`）；用 Git、SVN 管理的外掛與佈景主題，`wp plugin update` 預設不再覆蓋；不再強制把 PHP 記憶體上限設為無限制；`wp search-replace` 解序列化資料時預設只允許 `stdClass`，避免物件注入；`wp plugin status`／`wp theme status` 改為棄用。另外新增 SQLite 支援與大型網站的串流輸出。同日推出的 3.0.1 修正了 `~/.wp-cli/packages/` 裡有舊套件時，`wp plugin list` 等指令會出錯的問題。

建議動作：自動化腳本有用到 WP-CLI 的（備份、部署、排程），先在測試環境升級並跑一次。

→ [原文（WP-CLI 3.0.0）](https://make.wordpress.org/cli/2026/12/01/wp-cli-v3-0-0-release-notes/)
→ [原文（WP-CLI 3.0.1）](https://make.wordpress.org/cli/2026/12/01/wp-cli-v3-0-1-release-notes/)

### Yoast SEO 29.0：可以只留側欄、拿掉內容下方的 SEO 區塊

Yoast SEO 29.0 於 12/2 推出，新增區塊編輯器的「只用側欄」模式：開啟後不再顯示內容下方的 SEO 區塊，SEO 設定照樣儲存。預設關閉，開發者用 `wpseo_disable_metabox_in_block_editor` 篩選器開啟。另外 XML 網站地圖加上樣式、讓 AI 代理可以讀寫作者彙整頁的 SEO 資料，並修正幾個權限檢查問題（例如沒有設定權限的使用者可以關掉設定提醒）。

→ [原文（Yoast SEO 更新紀錄）](https://wordpress.org/plugins/wordpress-seo/#developers)

### WPForms Lite 2.0.5.3：AI 可寫入表單的功能改為預設開啟

WPForms Lite 2.0.5.3 於 12/3 推出，Abilities API 裡「寫入表單」的能力改成預設開啟，也就是透過 MCP 連進網站的 AI 工具，可以建立或修改表單。不需要的網站可以到「WPForms → 工具 → AI MCP」關閉。

→ [原文（WPForms 更新紀錄）](https://wordpress.org/plugins/wpforms-lite/#developers)

---

## 台灣站務與活動

### 台南小聚：第一次做 AI 影片就上手（12/17 週四）

12/17（四）19:00–21:00，三皇三家歸仁店（臺南市歸仁區中山路三段 28 號）。主題是「第一次做 AI 影片就上手」，講者到現場揭曉，報名滿 6 人才開課。18:00 起可以先到現場吃飯；低消一人一份點心或飲料。從外縣市搭高鐵到台南站的，報名時告知主辦，18:30 可一起搭車到會場。會後也歡迎接案者自我介紹，或帶著 WordPress 卡關的問題來問。

→ [活動頁](https://www.meetup.com/kaohsiung-wordpress-meetup/events/317669572/)

### 新竹小聚：一人公司如何建立失聯判斷與交接機制（12/19 週六）

12/19（六）14:00–17:00，FOXLOVE COFFEE（新竹市林森路 281 號，近新竹火車站），免費參加，低消一杯飲料。講者大邵分享一人公司、一人工作室萬一突然失聯，客戶的網站、帳號和流程要怎麼交接。流程包括自我介紹、主題講座、5 分鐘閃電講（可現場報名）與自由交流，會後聚餐自由參加。

→ [活動頁](https://www.meetup.com/hsinchu-wordpress-meetup/events/317495214/)

### 台北彩虹小聚：一人經營的小眾 Podcast，做了哪些成長實驗（12/21 週一）

12/21（一）18:30–21:30，台灣性別平等教育協會（臺北市中正區羅斯福路三段 218-2 號 3 樓），免費入場、現場有點心。講者 Harry（范綱栓）白天是資深前端工程師，下班經營從酷兒視角聊台灣時事的 Podcast《妖你聽新聞》，已更新 60 多集。分享內容包括小眾定位、一個人怎麼撐住錄音、逐字稿與剪輯（以及用 AI 省時間）、IG 短影音與 YouTube 導流、業配，以及時事節目怎麼避免誹謗、說錯怎麼更正。之後有 5 分鐘閃電講（現場報名）與自由交流。彩虹小聚歡迎所有人參加。

→ [活動頁](https://www.meetup.com/taipei-wordpress/events/317700992/)

### WordCamp Asia 2027 徵求大會主持人（12/11 截止）

WordCamp Asia 2027（2027/4/9–11，馬來西亞檳城）正在徵求主持人，工作包括介紹講者、控制議程時間、宣布大會事項、技術狀況時炒熱場子。不需要專業主持經驗，但要能用清楚的英文面對大型、多元的觀眾，並能配合彩排。入選者可獲得免費大會門票。報名到 12/11，主辦預計 12 月第二週公布志工與主持人名單。

→ [原文（徵求主持人）](https://asia.wordcamp.org/2027/call-for-emcees/)

---

## 在地工作室與教學部落格

### 傑哥架站教室：Bricks 搭配 ACF 做「員工」「作品集」自訂文章類型

員工介紹、作品集、活動這類資料欄位和一般文章不同，這篇示範用 ACF 新增「員工」文章類型（代稱 `staff`，打開存檔頁與 REST API），再建一組欄位群組：照片、職稱、簡介、聯絡方式、排序數字，並把顯示條件設成只出現在員工編輯畫面。Bricks 端用 `{acf_欄位名稱}` 取資料做員工內頁，聯絡方式用元素條件「有資料才顯示」，沒填的人就不會留下空白；列表頁、關於我們的團隊區塊與內頁底部「其他夥伴」共用一張卡片元件，依排序欄位（`meta_value_num`）排列。作者的看法是：資料放 ACF、版面交給 Bricks，之後就算換掉頁面編輯器，資料結構也還在。

→ [原文](https://jclassroom.net/bricks-acf-custom-post-type/)

### 金城事務所：從波波黛莉搬到 WordPress，能搬什麼、不能搬什麼

作者實際查了一個在 PopDaily（波波黛莉）寫了 440 篇的創作者帳號：文章標題與內文、發佈日期、分類、標籤和照片都搬得走，搬不走的是 301 轉址（共用平台不讓創作者碰主機設定）、瀏覽數與粉絲，以及平台自己塞進文章的廣告與推薦區塊。流程分五步：盤點文章網址、整批抓取資料、下載照片重新上傳並換掉內文網址、把文章互連的舊網址改成新網址、新站確認無誤後再處理舊帳號。因為做不了轉址，作者建議舊帳號不再經營、能關就關，避免同一篇文章在搜尋結果裡和新站互搶；平台能否刪帳號，請讀者自行確認最新規定。文末有作者的搬家服務介紹。

→ [原文](https://iseeu.tw/popdaily-migration/)

---

## 主機商觀點

### TAKI Cloud：主機放台灣還是國外？用 GA4 與 Search Console 數據判斷（廠商立場）

台灣主機商 TAKI Cloud 12/4 整理的判斷方法：看三個指標——GA4 近 90 天的使用者與轉換國家、Search Console 的點擊國家，以及用台灣節點在晚上 8～11 點尖峰時段實測 TTFB，三項中兩項指向台灣就選台灣主機。文中提醒：主機位置本身不是 Google 的排名因素，但跨國延遲會拖慢 Core Web Vitals 與結帳；CDN 只能加速已快取的靜態檔案，購物車、結帳、會員這類動態頁面還是要回源站處理。TTFB 的判讀區間（200 毫秒以下健康、500 毫秒以上多半是機房距離或資源問題）是該公司的維運經驗值，文末推廣自家主機與搬家服務。

→ [原文](https://www.taki.com.tw/blog/taiwan-vs-overseas-hosting/)

### Kinsta：AI 幾秒就能改好網站，誰來決定上線？（廠商立場）

Kinsta 12/3 的文章談接案團隊讓 AI 代理改網站時，怎麼分級把關：只讀取資訊（例如比對外掛版本）可以自動執行；存草稿、改測試站、開 Pull Request 發通知讓負責人檢查；發布頁面、更新正式站外掛要等有權限的人核准；刪除會員資料、調整使用者權限則要由負責那些資料的人明確同意。核准也要寫清楚「核准的是哪一版修改、上測試站還是正式站」，不要只說一句「可以」。文中舉例：AI 修好會員續約外掛的程式、測試也通過，卻沒測付款失敗後 7 天的寬限期，這種情況就需要熟悉業務規則的人來看。

→ [原文](https://kinsta.com/blog/ai-wordpress-changes/)

---

## 影音

### WPBeginner：WordPress 7.2 有哪些新功能（約 20 分鐘）

WPBeginner 12/4 上架的 7.2 新功能導覽，依序介紹後台改用的新圖示與速度、儀表板調整、翻譯與應用程式密碼、佈景主題與樣式編輯、Notes 註記的篩選與搜尋、區塊顯示控制、圖庫區塊新設定與雙色調濾鏡、瀏覽器端圖片壓縮與 GIF 處理，以及 `/random` 隨機文章網址；也提到原本規劃、最後沒進 7.2 的「建議模式」。適合想在升級前先看一遍介面變化的人。影片說明欄附有 WPBeginner 合作產品的推廣連結。

→ [影片](https://www.youtube.com/watch?v=EE2uVVixYnI)

---

## 社群熱議

### Reddit r/WordPress：資料庫裡冒出 ID 88888 的「幽靈管理員」

一位 SiteGround 用戶的網站被裝了假外掛「WP SiteGround Control」，在每一頁塞進隱藏的賭博連結長達一個月。他追查發現，攻擊者用一個叫 `wpadmin`、使用者 ID 固定為 88888 的帳號第一次就登入成功，90 秒內上傳外掛、在 mu-plugins 放副本後登出；這個帳號前一天的備份裡還不存在，代表是直接寫進資料庫，但網站存取記錄、SSH 與主機後台都查不到入口。留言裡至少還有三位 SiteGround 用戶遇到一模一樣的手法（11/17、11/27、12 月初）。SiteGround 官方帳號回覆強調帳號隔離，其系統管理員之後也查不出入口，並表示其他主機也出現過相同帳號，推測是更早的入侵留下的東西，幾週後才被啟動。檢查方式：找 `wpadmin` 帳號、用 `SHOW CREATE TABLE wp_users;` 看 AUTO_INCREMENT 是否已到 88889 以上、檢查 mu-plugins 與 drop-in 檔案；清理時要一併更換資料庫密碼與安全金鑰。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1ycayoh/a_ghost_admin_id_88888_appeared_in_my_wordpress/)

### Reddit r/WordPress：客戶網站越來越多，外掛該自動更新還是手動？

發文者每天花很多時間手動更新客戶網站，想知道大家怎麼分配。回覆中的做法：只讓安全更新自動跑，其他先在測試站檢查；依版本號分流，小版本與安全版自動更新、每次一個外掛並先做快照，更新後自動確認登入頁能開、錯誤記錄乾淨，大版本則由人核准；頁面編輯器這類大型外掛挑離峰時間手動更新；也有人在更新後自動跑結帳流程的端對端測試，或用 MainWP 一次集中處理。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1y98noc/automatic_v_manual_updates/)

### Reddit r/WordPress：自訂程式碼放子佈景主題、程式碼片段外掛，還是自己的小外掛？

發文者比較三種做法：子佈景主題的 `functions.php` 簡單，但客戶換佈景主題就不見；Code Snippets 這類外掛開關方便，但不好做版本控制；自己寫的「網站專用外掛」不受換佈景主題影響，也能用 Git 管理。他的原則是：和外觀有關的（範本覆寫、版面微調、CSS）放子佈景主題，和網站運作有關的（結帳調整、自訂欄位、WooCommerce 掛鉤、串接）放自己的小外掛，這樣改版時才不會連商業邏輯一起壞掉。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1yap3oh/child_theme_code_snippets_plugin_or_a_custom/)

### Reddit r/WordPress：不再更新的舊網站，轉成靜態檔保存

一位瑞典大學老師有 18 個從 2008 年起每年一站、早就沒人編輯的 WordPress 網站，於是寫了開源工具 wp-static-archive（MIT 授權），把它們轉成靜態 HTML 保存，保留原本的網址、留言、媒體與轉址，還會修好壞掉的嵌入內容（Flash 影片轉成 HTML5 影片、Google 地圖換成 OpenStreetMap、字型改為本機載入）。轉完後 18 站首頁的 JavaScript 檔從 216 個降到 19 個。工具需要 SSH 存取原站主機，部署目前支援 Nginx，設計上搭配程式碼 AI 代理協助處理各站的特殊狀況。

→ [討論串](https://www.reddit.com/r/Wordpress/comments/1ydu3zq/i_retired_18_legacy_wordpress_installations/)

### Reddit r/woocommerce：改用區塊結帳後，自訂欄位可能默默沒存

發文者提醒：區塊結帳走的是 Store API，傳統的 `woocommerce_checkout_process`、`woocommerce_checkout_update_order_meta` 等掛鉤不會觸發，很多舊程式碼片段、B2B 外掛與在地金流外掛的欄位驗證就這樣被跳過，而且不會報錯——測試訂單照樣成功，統一編號、配送備註卻沒存進訂單。自我檢查：在無痕視窗打開結帳頁，看網路請求有沒有打 `/wp-json/wc/store/v1/checkout`；再打開最近 5 筆真實訂單，確認每個自訂欄位都有存到訂單與確認信。留言補充：有人看過 B2B 商店 11 天、23 筆訂單的統編欄位全是空的；有些 PDF 發票外掛直接讀舊的 postmeta，後台看得到統編、發票卻印不出來；測試時也要做「統編空白應被擋下」的反向測試。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1ybwc5l/if_you_switched_to_woocommerce_block_checkout/)

### Reddit r/woocommerce：已付款的訂單，60 分鐘後被自動取消？

發文者檢查幾個金流外掛的付款通知（Webhook）處理程式，發現同一個問題：向金流驗證時遇到短暫逾時或錯誤，程式仍回傳 HTTP 200。金流以為商店已收到通知就不再重送，如果顧客付完款就關掉分頁，訂單會一直停在「等待付款」，直到 WooCommerce 的「保留庫存」時間一到就被自動取消，但卡其實已經扣款。建議到金流後台的通知記錄，查訂單建立時間前後的 200 回應，而不是只找失敗的 500。留言補充：自己維護的金流程式遇到暫時性錯誤應回 503，讓金流重試；也可以在自動取消前，先向金流的查詢 API 確認一次交易狀態。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1ydndy7/heads_up_if_you_see_paid_woo_orders/)

### Reddit r/woocommerce：AI 購物代理已經能在一般 Woo 商店結帳，什麼會擋住它？

發文者整理 WooCommerce 官方說法：只要商店接受信用卡，AI 購物代理就能像一般顧客一樣走標準結帳流程，常見做法是用一次性虛擬卡、填訪客結帳表單；會擋住它的是驗證碼、強制註冊帳號，以及付款與防詐檢查，官方也建議不要為了 AI 代理關掉防詐。留言多數認為沒人會為了還很少見的代理流量放鬆防護，否則測卡機器人一小時就能讓商店損失慘重；但也有人指出，現有的頻率限制與驗證碼分不出測卡機器人和替真人買東西的代理，未來可能需要可驗證的代理身分。

→ [討論串](https://www.reddit.com/r/woocommerce/comments/1yauwt7/ai_agents_can_already_check_out_on_a_normal_woo/)

---

## 職缺（近 7 日）

本期職缺來自 104 與 1111，集中在台北、台中與新竹，有 WordPress 網頁設計師與前端設計職，也有把 WordPress 架站、SEO 或後台內容編輯併入行銷與設計工作的職缺。

### 104｜WordPress 網頁設計師（默聲創意）
台北內湖，具部分遠端工作制度；月薪 45,000～52,000 元。職稱就是 WordPress 網頁設計師，負責網站開發設計案。（更新日期 12/04）

→ [職缺](https://www.104.com.tw/job/8l2oe)

### 104｜SEO 數位行銷工程師（好樂購家具）
台中北屯；月薪 42,000～45,000 元。職稱標明 WordPress 專家，主要負責 WordPress 網站的 SEO 優化。（更新日期 12/04）

→ [職缺](https://www.104.com.tw/job/8zn18)

### 104｜行銷網頁設計（映陽科技）
台北松山；待遇面議（經常性薪資 4 萬元以上）。需熟悉 WordPress 架站流程，能獨立完成整個網站的建置。（更新日期 12/07）

→ [職缺](https://www.104.com.tw/job/8vd8i)

### 104｜網頁視覺設計師／UI 設計師（普特絲科技）
台北大安；月薪 38,000～48,000 元。需具備 WordPress 版型、外掛運用與設定的網頁設計經驗。（更新日期 12/04）

→ [職缺](https://www.104.com.tw/job/96uoz)

### 104｜網站、行銷、FB 文字編輯（台灣愛露營科技）
台中北屯；月薪 29,500 元以上。負責露營主題內容編輯，必須熟悉 WordPress 網站後台操作。（更新日期 12/07）

→ [職缺](https://www.104.com.tw/job/7t6wy)

### 1111｜WordPress 網頁設計師（陽信開發）
新竹東區；月薪 35,000 元以上，不考慮外包或接案。負責 WordPress 架站、版型與外掛除錯，需有購物車、金流與會員系統製作經驗。（更新日期 12/06）

→ [職缺](https://www.1111.com.tw/job/132835238)

### 1111｜台中班－網頁設計師（伊美教育機構）
台中中區；月薪 32,000～40,000 元。負責公司 WordPress 網站的設計與維護。（更新日期 12/06）

→ [職缺](https://www.1111.com.tw/job/130449558)

### 1111｜前端網頁設計師（奧斯曼數位行銷）
台北松山；面議（經常性薪資 4 萬元以上）。前端網站開發，需求條件第一項就是熟悉 WordPress，另需 Illustrator、Photoshop、XD。（更新日期 12/05）

→ [職缺](https://www.1111.com.tw/job/130212021)

### 1111｜美編人員／網站小編／設計人員（遠龍國際旅行社）
台北中山；月薪 35,000～40,000 元。工作以 WordPress 架站與 WooCommerce 商店為主，兼做美編與網站內容。（更新日期 12/03）

→ [職缺](https://www.1111.com.tw/job/98704682)

---

*《WP 台灣週報》獨立研究一手來源出刊。線上目錄：https://oberonlai.github.io/wp-taiwan-weekly/*
