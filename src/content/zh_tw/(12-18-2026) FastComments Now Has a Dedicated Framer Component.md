[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments 現已擁有專屬的 Framer 元件[/postlink]

{{#unless isPost}}
FastComments 現在是 Framer Marketplace 上的免費元件。將它拖曳到頁面或 CMS 範本，在屬性面板中設定您的 Tenant ID，然後發布。元件會根據評論串的大小自動調整，且不需要貼上任何程式碼。
{{/unless}}

{{#isPost}}

### 最新功能

FastComments 現在提供原生的 Framer 程式碼元件，可在 Framer 網站上加入評論。它名為 `FastComments`，並在 <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a> 上列為免費元件。您將它加入專案，拖曳到頁面，並在屬性面板中設定。無需程式碼。

在此之前，於 Framer 網站安裝 FastComments 必須將 HTML 片段貼到 Embed 區塊。Framer 的 Embed 區塊高度固定且不會自動調整大小，這也是為何我們先前的指南建議使用 Streaming Chat 小工具，因為它同樣是固定高度。此元件則會根據評論串的大小自動調整。

### 開始使用

1. 開啟 <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace 上的 FastComments</a> 並將其加入您的專案。您也可以複製其元件 URL，貼到畫布上。  
2. 將元件拖曳到頁面，或放在 CMS 集合頁面範本上，讓每篇文章或 CMS 項目自動擁有自己的評論串。  
3. 在屬性面板中設定 **Tenant ID**。您可以在 <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">此處</a> 找到您的 ID。  
4. 將您網站的網域新增至帳號，請至 <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">此處</a>。  
5. 發布。

Framer 編輯器中的畫布會顯示靜態佔位符。即時小工具會在預覽模式及已發布的網站上運行，請在那裡檢查您的成果。

### 屬性面板

所有設定皆在屬性面板中完成：

- **Tenant ID**：您的 FastComments 租戶 ID。  
- **Widget**：Comments 或 Streaming Chat。  
- **Thread**：Per Page（使用頁面路徑）或 Custom ID（會新增 **Thread ID** 欄位）。  
- **Region**：US 或 EU。EU 會將您的資料儲存在歐盟。  
- **Dark BG**：將小工具切換為淺色文字，適用於深色區塊。  
- **Locale**：例如 `de_de`。

### 您將獲得

評論即時更新，無需重新整理頁面。AI 初步審核會將垃圾訊息與濫用行為放入短暫的審查佇列。沒有廣告，我們也不會販售受眾資料。方案起價為每月 $0.99。

### 文件說明

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer 安裝指南</a> 介紹了設定步驟。元件原始碼以 MIT 授權於 <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a> 開放。

### 試用

在已發布的 Framer 網站上有一個 <a href="https://sociable-yucca-405238.framer.app/" target="_blank">即時範例</a>，若您想在安裝前先看到實際運作，可前往查看。

### 結論

如果您的網站是使用 Framer 建置，請從 Marketplace 加入元件，設定您的 Tenant ID，然後發布。和往常一樣，若您在使用過程中遇到任何問題，請在下方告訴我們。

敬祝！

{{/isPost}}