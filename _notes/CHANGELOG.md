# 網站改版紀錄（內部文件，放在 _notes/，GitHub Pages 不會公開提供；不是網站內容）
# / Change log — www.prontto.com.tw

最後更新 Last updated: 2026-11-28 (Asia/Taipei)

> 給日後接手的人或 AI（例如 DeepSeek）：這份文件說明「改了什麼、為什麼改、怎麼做的」。
> For any future human or AI maintainer: what changed, why, and how.

## 為什麼改 Why
網站負責人 Willie（意大利 ENI／Versalis 台灣代理商）認為舊版（由千問辦公製作，意大利國旗三色整片使用）很醜，
且電腦與手機的縮放不舒服，要求整體重新設計，並加入意大利元素與國旗色。
所有內容修改都是 Willie 在 2026-11-28 對話中逐項口頭提出的要求，不是自行更動。

## 怎麼做 How
- 設計工具：Hallmark（https://github.com/Nutlope/hallmark），一套給 AI 用的網頁設計規範與檢查工具；
  使用 Rim 風格為基礎，改為深炭藍底＋暖白區塊，意大利綠 #009246／白／紅 #CE2B37 只當細條與重點色。
- 檢查：`sloplint --render`（Hallmark 內建）在 8 種螢幕寬度檢查，0 FAIL；`--kept` 確認舊版全部 7 個連結、9 個標題都保留。
- 新 logo：自繪 SVG 字標「VOC」＋綠白紅細條（img/logo-voc.svg、img/favicon.svg）。刻意不使用 ENI 六腳狗或 Versalis 標誌。舊 logo.png 保留未刪。
- 新樣式套用在 index.html、en.html、th.html（中／英／泰）：home.css（頁面）＋tokens.css、base.css（設計變數與基礎）。
  隱私／條款頁（法律文件）原本沿用舊的 style.css；2026-11-28 已改用新設計（home.css 的 .legal-page 區塊），條文文字未改（見文末）。style.css 已無頁面使用，保留未刪。泰文頁加用 Noto Sans Thai 字型。
- 照片（Wikimedia Commons，已下載到 img/）：Porto Marghera 空拍（Marc Ryckaert, CC BY-SA 4.0）、
  威尼斯大運河（Wolfgang Moroder, CC BY-SA 3.0）、高雄港貨櫃碼頭（tommy.lan, CC BY-SA 2.0）。
  授權要求標示作者；依 Willie 要求以接近底色的小字放在頁尾，未放地點說明文字。完整出處見 img/CREDITS.txt。

## 內容修改清單（均為 Willie 要求）What content changed
1. 原廠：Versalis、LVE（南韓合資工廠）；新增「生產據點：意大利、歐洲其他地區，以及南韓 LVE 合資工廠」。
2. 全站「化工原料」改為「石化原料」（我們賣的是石化原料）。
3. 主要產品：合成橡膠、熱塑性橡膠、EVA、LDPE、VLDPE。
4. 「與意大利的連結」新增並加粗：貨款由客戶依原廠付款條件直接支付予原廠，款項不經本公司帳戶；
   本公司為原廠代理，非貿易商，專責報價、訂單協調與售後服務。資料表新增「付款方式」。
5. 交貨條件：全部為 CIF，自產地至亞洲主要港口（Asia main port）；業務項目文字與資料表「交貨條件」已更新。
6. 電子信箱：先改為 willie@prontto.com.tw，後依 Willie 要求改為 claire@prontto.com.tw（全站含隱私／條款頁，見文末）。
7. 不顯示照片拍攝地點說明；頂部副標縮為一句，完整原文移到「關於我們」；刪除小標「Versalis ・ An ENI Group Company ・ 台灣代理商」（內容併入資料表）。

## 不可更動 Do NOT change
- privacy*.html、terms*.html（隱私政策、服務條款，中／英／泰）是必要的法律文件。
  這次只替換信箱，其餘文字與原版逐字相同（已用 diff 驗證）。日後除非 Willie 明確要求，不得改寫。
- 頁尾「本網站內容僅供一般資訊參考，不構成報價或合約。」免責聲明。
- 不得加入未經 Willie 提供的數字、客戶、認證或證言。

## 待辦 Pending
- 請 Willie 確認 claire@prontto.com.tw 是否正確（Willie 沒有親口給地址，是從公司信箱慣例與舊資料推定）。
- 頁面仍有「進口」字樣（如「整櫃進口與批次追溯」）；CIF 條件下進口由客戶辦理，待 Willie 決定是否調整。
- 照片授權：CC BY-SA 須標示作者；建議日後換成公有領域／CC0 照片。Willie 2026-11-28 另要求找 Ravenna 廠區空拍照。

## 還原 Revert
舊版完整保留在 git 歷史中；本次之前的最後一個 commit 即為千問辦公製作的舊版。

## 2026-11-28 (later) / 後續更新
- EN: en.html and th.html rebuilt in the new design with all content corrections. / 英文、泰文版已改為新設計並套用全部內容修正。
- Contact email changed from willie@prontto.com.tw to claire@prontto.com.tw on all pages (index/en/th and the email line only of privacy/terms), at the owner's request so mail from unknown senders reaches Claire, not him. Legal text untouched. Address taken from Claire's company mailbox as it appears in the owner's notes and git history; owner to correct if different.
  聯絡信箱改為 claire@prontto.com.tw（應站長要求：陌生來信由 Claire 處理）。法律頁僅改信箱一行。
- 2026-11-28 contact details / 聯絡資料更正：Willie reported that phone and fax are the same number (02) 2883-6089, the tax ID 50764847 must appear, and the address is now 4F., No. 250, Sec. 4, Chongqing N. Rd., Shilin Dist., Taipei City 111, Taiwan. Added an address row to the contact section and a tax ID line to the footer on index/en/th (Thai page uses the English address); new styles `.contact-list .addr` and `.taxid` in home.css. Phone unchanged, no fax added. Legal pages (privacy*/terms*) unchanged.
  Willie 於 2026-11-28 告知：電話與傳真同一支 (02) 2883-6089；統一編號 50764847 必須標示；地址改為臺北市士林區重慶北路四段250號4樓（111）。三語首頁聯絡區新增「地址」列、頁尾新增統一編號一行；電話不變、不加傳真；隱私／條款頁未更動。
- 2026-11-28 legal pages / 法律頁改版：the owner pointed out that the privacy and terms pages (privacy*.html, terms*.html, zh/en/th) had not been updated with the rest of the site. They now use the new design (same head, header, language switcher and footer as the home pages; new `.legal-page` block at the end of home.css) and the contact clause 8 shows the new address and tax ID. The wording of all clauses, titles and the effective-date line is unchanged (verified by a text diff of h1/h2/h3/p against main: the only additions are the address and tax ID lines).
  Willie 指出隱私政策與服務條款頁沒有跟著改版。六頁現已套用新設計（頁首、語言切換、頁尾與首頁一致），第 8 條聯絡資訊新增地址與統一編號兩行；其餘條文、標題與生效日期逐字未變（已用文字比對驗證）。
- 2026-11-28 legal typography / 法律頁排版：the owner was not happy with the layout of the privacy and terms pages. New layout: page head (eyebrow with company name and "Legal", title as h1, quiet effective-date line, hairline, one tricolore accent), a sticky table of contents on desktop (>= 1100px) and a compact list above the clauses on smaller screens, clauses in one reading column (about 60-70 Latin characters / 40 Chinese characters per line), contact clause on separate lines. CSS rewritten in the `.legal-page` block of home.css only. Clause wording unchanged (text diff against main: identical; only the title element changed from h2 to h1).
  Willie 對隱私／條款頁排版不滿意，已重新排版：頁首區塊、桌機版左側固定目錄、單欄閱讀寬度、第 8 條聯絡資料分行；條文文字逐字未變（文字比對與 main 相同，僅標題由 h2 改為 h1）。
- 2026-12-08 indexability / 索引修正：Search Console emailed a new reason that https://prontto.com.tw/ could not be indexed (page with redirect), first detected 2026-11-28. Cause: the GitHub Pages custom domain was www.prontto.com.tw, so the bare domain only redirected, and its TLS certificate did not cover prontto.com.tw (browsers showed a name-mismatch warning). Fixed by moving the custom domain to prontto.com.tw (www now 301-redirects to it), enabling Enforce HTTPS, adding robots.txt and a nine-URL sitemap.xml, and adding rel=canonical plus hreflang (zh-Hant / en / th / x-default) site-wide. No visible page content changed.
  Search Console 通知裸網域 https://prontto.com.tw/ 因「頁面會重新導向」無法建立索引（首次偵測 2026-11-28）。原因是 Pages 自訂網域設在 www，裸網域只會轉址且憑證不含 prontto.com.tw（瀏覽器會報憑證名稱不符）。處理：自訂網域改為 prontto.com.tw（www 301 轉入）、開啟 Enforce HTTPS、新增 robots.txt 與九個網址的 sitemap.xml、全站加上 rel=canonical 與 hreflang（zh-Hant／en／th／x-default）。頁面可見內容未改動。
