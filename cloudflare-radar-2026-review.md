# Cloudflare 網路上 60% HTML 請求來自 Bot，約四分之三斷網源於電力、戰爭與政府命令：2026 年度回顧深度導讀

> **一句話先抓住重點**：Cloudflare 在 2026 年 12 月 16 日發布年度網路回顧《A year in milliseconds》。在這座全球邊緣網路上，HTML 請求已有約 60% 來自自動化程式（Bot），連往 Cloudflare 的人類 HTTPS 連線近 73% 已使用後量子加密；而在全年記錄的 137 起網路中斷裡，有 102 起源自電力故障、地緣政治衝突或政府斷網命令，遠多於網路本身的問題。

---

## 前言：當「全球網路年報」變成一張基礎設施體檢表

每年 12 月，Cloudflare Radar 都會把過去一年以毫秒為單位的網路流量攤開來看。過去這類年度報告常被當成「世足賽哪一秒流量最高」「今年大家都在搜尋什麼」的趣味盤點；但翻完 [2026 年這份部落格報告](https://blog.cloudflare.com/radar-2026-year-in-review/)（以及官方同步公開的[完整文字版數據報告](https://radar.cloudflare.com/year-in-review/2026.md)），自動化流量、連線方式與加密協定都有明顯變化。

在流量穩定的網站上，自動化請求成長 94%，人類請求成長 27%；低軌衛星 Starlink 在 14 個國家與地區躍居第一大網路；為防範未來量子電腦解密而設計的後量子金鑰協議，已用於近 73% 連往 Cloudflare 的人類 HTTPS 連線。

![2026 網際網路四大結構性轉折總覽](images/overview-cf2026-shifts.svg)

---

## 先認識 6 個名詞

看數字之前，先花兩分鐘認識這 6 個名詞，後面會一直遇到：

- **BGP（Border Gateway Protocol，邊界閘道協定）**：全球各大網路之間互報「要連到這段 IP 位址可以走我這裡」的導航協定。因為設計年代建立在彼此信任上，若某個網路錯誤或惡意宣告別人的位址，就會發生「路由洩漏」或「路由劫持」。
- **RPKI／ROA（路由來源授權）**：RPKI 是 IP 位址的數位產權系統，ROA 則是位址持有者簽發的「授權書」，聲明哪個自治系統（AS）有權宣告這段位址。有發 ROA 只代表有授權書可查，接收路由的業者仍須實際執行驗證（ROV）並拒收無效路由。
- **ASPA（自治系統供應商授權）**：ROA 只能檢查「起點對不對」，檢查不到路徑如何抵達。ASPA 讓客戶 AS 以簽署物件列出授權的上游供應商，供 AS 路徑驗證、協助偵測部分路由洩漏；2025 年 10 月至 2026 年 10 月間由不到 100 個成長至約 4,500 個，仍處早期階段。
- **X25519MLKEM768（混合式後量子金鑰協議）**：將傳統演算法（X25519）與後量子金鑰封裝機制（ML-KEM，[NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)；TLS 1.3 混合規範已於 2026 年 8 月發布為 [RFC 10024](https://www.rfc-editor.org/info/rfc10024/)）結合。混合設計旨在於其中一種組件仍安全、且協定及實作符合安全假設時維持金鑰機密性，用來對抗「先竊取、後解密（Harvest Now, Decrypt Later）」威脅。
- **Verified bots（已驗證機器人）**：會向 Cloudflare 網路表明身分的爬蟲與代理。「已驗證」只是身分概念，不代表網站必須允許它抓取。
- **AI Gateway**：應用程式呼叫各家 AI 模型前的統一閘口（Cloudflare 產品），用於路由、控管與觀測模型請求；報告中的模型占比僅反映經由 AI Gateway 的成功請求，不等於整體 AI 市場市占率。

> **[互動指標儀表板：2026 Cloudflare Radar 關鍵數字與統計口徑]** — 點擊切換分類，對照核心數據與「分母／觀測邊界」。

---

## 一、人類的網路足跡：世界盃、日全食與逐時區跨過的《GTA VI》

Bot 再多，碰上決賽、日全食或遊戲首發，流量圖上還是看得出大家同時在做什麼：

- **FIFA 世界盃決賽**：在 48 個參賽國家（資料將英格蘭與蘇格蘭合併為英國，實際追蹤 47 個國家與地區）中，決賽期間超出平日水準的流量增量，相當於全球人類流量的 4%。

![2026 FIFA 世界盃賽事期間全球流量變化（Cloudflare Radar）](images/orig-1-wc.webp)

- **日全食帶來的集體抬頭**：當月亮遮住太陽、人們走出戶外仰望天空的短短幾分鐘裡，冰島網路流量最多下降 47%，西班牙下降 36%，葡萄牙下降 29%。

![2026 年日全食路徑各國流量短暫下降（Cloudflare Radar）](images/orig-2-eclipse.webp)

- **《GTA VI》的午夜時區接力賽**：發售日當天，在觀察的 24 個時區中，有 13 個的 Rockstar 網域查詢在當地午夜達到高峰；PlayStation 下載伺服器的查詢則提前數小時攀升，可能是預載，但 Cloudflare 表示單憑 DNS 資料無法確認。

![《GTA VI》發售日隨各時區午夜推進的網域查詢量波峰（Cloudflare Radar）](images/orig-3-gta.webp)

---

## 二、代理化網路：當 Bot 占了 60% HTML 請求，網站該調整什麼？

這份報告最核心的結構變化，在於 Cloudflare 部落格指出其網路上 2026 年 **HTML 請求約 60% 來自機器人**（完整文字版截至 12 月 10 日的 7 天快照則為 59.8%）。在流量穩定的網站上，涵蓋所有內容類型的人類請求年增 27%，自動化請求成長高達 **94%**（對比 1 月 12 日當週均日）——人類流量仍在成長，只是 Bot 增加得更快。

拆開細項來看：

- **爬蟲用途洗牌**：到 11 月為止，搜尋爬蟲占「已驗證機器人請求」約 19%（文字版 18.5%），AI 訓練爬蟲約 18%（17.5%）；Googlebot 因兼具多重用途另列 13.1%，整體 Google 占比則從 1 月的 37% 降至 11 月的 26%。
- **AI 代理（AI Agents）興起**：代表人類行動的 AI 代理在技術上計為自動化流量。Anthropic 的 Claude 在 9 月超越 ChatGPT，第四季（文字版統計 10–11 月，並含少量其他偵測訊號）平均占 AI 代理請求的 50%（文字版 50.2%），ChatGPT 占 21.5%。
- **AI Gateway 模型趨勢**：透過 Cloudflare AI Gateway 發出的成功請求中，OpenAI 占約 41%、Google 占約 29%，而 `jev`、`gpt-6-luna` 與 `deepseek-v4-flash` 都在上線兩天內達到 100 萬次請求，前兩者並在五週內進入每週前五名。

### 【資安與架構推論】Bot 過半對網站營運的 4 個衝擊

原文沒有討論 WAF、快取或定價，以下四點是從上述數據延伸的工程推論：

1. **防禦目標從「是不是人」轉成「是誰、為何而來、是否允許」**：過去常以是否為瀏覽器流量一刀切；現在全擋可能一併封鎖搜尋曝光與代表使用者辦事的 AI 代理。
2. **WAF 規則面臨合法格式請求洪流**：許多 AI 爬蟲使用格式合法的一般 HTTP 請求，未必會觸發 SQL injection 或 XSS 規則；WAF 需搭配 bot 識別、速率限制與資源授權。
3. **快取命中率可能被長尾掃描稀釋**：人類流量通常集中在熱門頁面；爬蟲若大量讀取冷門頁面，可能拉低命中率、增加來源伺服器負載。實務上可考慮將人類與 Bot 的快取命中率分開監控。
4. **頻寬與運算成本可能與受眾脫鉤**：自動化請求成長 94%，不代表讀者或廣告轉換同步成長，頻寬與運算成本卻可能增加。

---

## 三、協定防禦縱深：近 73% 後量子加密 × 70% ROA 路由涵蓋率

網際網路最關鍵的安全進展發生在使用者看不見的底層協定：

![三層防禦縱深對照：路由層 RPKI/ASPA、傳輸層後量子金鑰協議與應用層 Bot 分級](images/bot-and-security-layers.svg)

這組數字必須拆成兩層來讀，才不會誤以為「已經全部安全了」：

- **路由層保護「流量往哪裡去」**：將公開 BGP 路由收集器觀測到的路由比對 RPKI 資料，已有 **70%（7/10）的 IPv4 路由受到 ROA 授權涵蓋**（高於年初的不到六成）；2025 年 10 月至 2026 年 10 月間，**ASPA 物件數從不到 100 個成長至約 4,500 個**（約 50 倍）。【編者補充】有發 ROA 不等於所有網路都已執行 ROV 並拒收無效路由，也不保證能驗證完整路徑或阻止所有劫持；ASPA 目前仍屬早期。
- **傳輸層保護「密文裡裝什麼」**：部落格報告指出，2026 年間連往 Cloudflare 的人類 HTTPS **連線**，使用 `X25519MLKEM768` 混合式後量子金鑰協商的比例從約 60% 升至近 **73%**（完整文字版則精確統計為人類 HTTPS **請求**，1 月 5 日為 59%、11 月 30 日為 73%；另被掃描客戶來源伺服器支援率由 9% 升至 30%）。不過，這 73% 只管到金鑰協商；網站拿來證明「我是我」的數位憑證，目前還是靠傳統機制。為因應 AI 加速密碼學研究的風險，Cloudflare 已將全面後量子化（含身分驗證）的目標從 2029 年提前至 **2027 年**。

---

## 四、約四分之三的斷網源於電力、戰爭與政府命令；Starlink 在 14 個國家與地區居首

翻開這份報告的網路拓撲與中斷章節，有幾組關鍵數字：

![2026 年 IPv4 HTTP 請求流量集中度分佈（Cloudflare Radar）](images/orig-4-ipv4.webp)

- **半數 IPv4 HTTP 請求高度集中**：向 Cloudflare 發出的 IPv4 HTTP 請求中，有一半來自僅 **96 個網路**，分布於約 2 萬個 `/20` 區塊；統計包含 bot 與雲端服務。
- **約 12% 國家第一大網路易主，Starlink 在 14 個國家與地區居首**：SpaceX 的 Starlink 進入 **114 個國家與地區前五大網路供應商**（年初為 84 個），並在 14 個國家與地區依人類 HTTP 請求占比躍居第一——例如福克蘭群島占 70%、聖赫倫那占 52%、中非共和國占 46%（納入條件為固定網站集合及依 APNIC 估計至少占當地 1% 用戶的網路）。9–11 月的 Cloudflare Speed Test 結果顯示，在本地網路最慢的三分之一國家裡，25 國中有 21 國是 Starlink 下載較快；但在最快的三分之一國家裡，26 國全數仍是本地網路較快。Cloudflare 的解讀是，衛星網路正在「**填補缺口，而非取代**」既有網路。
- **137 起中斷中，102 起（約 74%）源自電力、戰爭或政府命令**：

![2026 年網路中斷事件歸因分佈（Cloudflare Radar）](images/orig-5-disruptions.webp)

  其中電網與電廠故障占 30 起（波及 23 國，含 24 起全國性中斷），另有 11 起電力中斷由風暴、颱風、地震與洪水造成；政府下令斷網達 40 起（伊朗民眾全年累計離線 110 天，分為 23 天與 87 天兩段）。報告還記錄到：**伊朗攻擊 AWS 資料中心，導致其阿聯雲端區域受影響長達 31 天**。

![2026 網路中斷歸因與 Starlink 韌性權衡](images/outages-and-starlink-resilience.svg)

### 【架構推論】為什麼這類中斷更難靠網路備援解決？

原文未比較光纖中斷數據，以下為本文推論：單純電信商或海纜故障時，若有可用且容量足夠的替代路徑，流量可能繞路；但全國性電網停電會同時打掉多家電信商、基地台與機房，買兩家不同電信商不等於有兩套獨立備援。而戰爭與政府命令不僅無法靠加派工程人員修復，連同一個雲端區域內的備援設計都可能受實體破壞影響。Starlink 雖可作為不同連線技術的備援，仍須評估供電、當地執照與單一境外商業供應商的集中風險——**已有地面網路時可作備援；但當低軌衛星成為主力網路時，反而要替它準備備援。**

---

## 五、外部媒體與社群觀察（2026 年 12 月 16–18 日查證）

本次找到的幾篇轉述與評論，分別提醒讀者留意樣本代表性和跨年分類差異；目前查得的社群投稿尚無實質討論。

- **整體數據不代表單一網站現況**：網站經營工具提供者 [Promptly Found（12-16）](https://promptlyfound.com/news/claude-overtakes-chatgpt-among-ai-agents-in-the-cloudflare-radar-2026-review) 提醒，「整體數據無法告訴你到底有哪些流量打到你自己的網站」，調整 `robots.txt` 或防火牆前應先檢查自身紀錄（非獨立流量量測）。
- **跨年分類口徑不宜直接當成長曲線**：主機服務商 [Hostry Engineering（12-17）](https://hostry.com/blog/cloudflare-radar-2026-bots-html-requests/) 細讀完整報告文字版後指出，2025 與 2026 年對機器人流量的分類方式不同，不應直接串連成同一條年增序列；並表示截至 12 月 17 日未找到外部機構對這些比例的獨立複算。
- **標題與正文口徑差異**：[TNGlobal（12-17）](https://technode.global/2026/12/17/bots-sent-60-of-html-requests-on-cloudflare-in-2026/) 精確把 60% 限定在 Cloudflare 網路的 HTML 網頁請求；[Tech Critter（12-17）](https://www.tech-critter.com/cloudflare-2026-year-in-review-internet-trends-ai-bots/) 標題寫了較寬泛的「60% of web traffic」，轉述時應以正文 HTML 請求為準。另有 iTWire 頁面對原文進行全文轉載／投稿，不作獨立新聞報導採計。
- **查證範圍說明**：截至 2026 年 12 月 18 日（當日尚未結束，搜尋與社群索引可能不完整，未找到不等於不存在），[Hacker News](https://hn.algolia.com/api/v1/items/50929589) 上查得的特定投稿尚無實質正負評討論；ZDNET 雖有第三方書目線索但原站受存取限制未能驗讀全文；Ars Technica、The Register、TechCrunch、BleepingComputer、台灣 iThome、Reddit 與 Lobsters 於本次檢索範圍內尚未見可核實之專文或貼文。

---

## 六、讀這份報告時不能漏看的 6 個統計口徑邊界

把 Cloudflare Radar 數據放進簡報或決策之前，請務必加上這 6 條口徑括號：

1. **這是 Cloudflare 的觀測視角，不是全球網際網路普查**：60% 是 Cloudflare 網路的 HTML 請求、近 73% 是連到 Cloudflare 的人類 HTTPS 連線（文字版 11 月 30 日則為人類 HTTPS 請求 73%），不包含內網、VPN、點對點或企業來源站內部連線。
2. **「60% Bot」與「94% 成長」分母不同**：前者只算 HTML 請求；後者則是流量穩定網站上、涵蓋所有內容類型的請求數變化（對比 1 月 12 日當週均日）。
3. **自動化不等於惡意攻擊**：這 60% 裡包含搜尋爬蟲、AI 訓練爬蟲與代表人類行動的 AI 代理，部落格文章並未提供「惡意攻擊 Bot」的單獨比例。
4. **已驗證機器人只是子集合，Googlebot 另計**：約 19% 搜尋爬蟲與約 18% AI 訓練爬蟲的分母是「已驗證機器人請求」，且 Googlebot 因兼具多重用途另列 13.1%，不能以為已含在搜尋爬蟲裡。
5. **Starlink 排名不是使用者數市占率**：一個多裝置的光纖家庭發出的 HTTP 請求數，會遠高於單一行動使用者；Starlink 的「第一」代表該地人類 HTTP 請求占比最高，且測速比較僅涵蓋 9 至 11 月。
6. **網路中斷不等於雲端或 SaaS 當機**：Microsoft 365 或銀行系統無法使用時，底層網路往往仍在線；137 起只計 Radar 彙整的中斷事件，且約 74%（102 起）為事件**次數占比**，非影響人數或斷線總時數占比。

---

## 七、延伸閱讀與完整參考來源

- **完整繁體中文全譯版**：[以毫秒計量的一年：Cloudflare 2026 Radar 年度回顧（100% 逐段全譯）](translation-zh.html)
- **Cloudflare Blog 原文（2026-12-16）**：https://blog.cloudflare.com/radar-2026-year-in-review/
- **Cloudflare Radar 2026 互動年報總站與文字版**：https://radar.cloudflare.com/year-in-review/2026 ｜ https://radar.cloudflare.com/year-in-review/2026.md
- **技術標準與背景**：[RFC 10024（TLS 1.3 混合後量子金鑰協商）](https://www.rfc-editor.org/info/rfc10024/) ｜ [NIST FIPS 203（ML-KEM）](https://csrc.nist.gov/pubs/fips/203/final) ｜ [APNIC 2026 路由安全紀錄](https://blog.apnic.net/2026/03/12/apnic-routing-security-sig-at-apricot-2026-social-engineering-rpki-aspa-ta-constraints/) ｜ [MANRS 路由安全案例](https://manrs.org/2026/09/latest-bgp-hijack-targets-hosting-software-vendor/)
- **媒體與社群參考**：[TNGlobal](https://technode.global/2026/12/17/bots-sent-60-of-html-requests-on-cloudflare-in-2026/) ｜ [Tech Critter](https://www.tech-critter.com/cloudflare-2026-year-in-review-internet-trends-ai-bots/) ｜ [Promptly Found](https://promptlyfound.com/news/claude-overtakes-chatgpt-among-ai-agents-in-the-cloudflare-radar-2026-review) ｜ [Hostry Engineering](https://hostry.com/blog/cloudflare-radar-2026-bots-html-requests/) ｜ [Hacker News](https://hn.algolia.com/api/v1/items/50929589)
