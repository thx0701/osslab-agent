# 06 · 隱私脫敏 gateway 架構：以 Magpie 整合雙軌路由、L1／L2 去敏與地端直通

> **現況**：本篇為 OSSLab 目前線上實際運作的隱私脫敏架構。早期曾先後驗證過 LiteLLM＋Presidio 與自建 FastAPI privacy sidecar＋Redis 雙庫方案；目前已全數收斂至單一 **Magpie**（[yetone/magpie](https://github.com/yetone/magpie)）閘道，統一承載模型路由、雙軌金鑰、台灣個資／ERP 客戶詞表去敏與地端模型直通。

核心原則只有一條：**涉及外部雲端模型的辦公與客服流量，真值留在閘道以左（地端），雲端只看見 placeholder；對內網地端模型則直接免去敏直通。**

---

## 1. 現有真實架構圖（分範圍與雙軌分流）

```mermaid
flowchart TB
    subgraph SRC["1. 呼叫端（依風險分兩把主力 Gateway Key）"]
        Dev["開發與架構主線（Multica / Paseo / 系統除錯）"]
        Office["辦公與客服線（Lark Bot / 客服工作台 / Hermes 公司模式）"]
    end

    subgraph GW["2. Magpie 統一閘道層（單一 Go 服務 + 單趟 Trie 去敏補丁）"]
        RawKey["開發主線 Key（關閉去敏 · 0ms 零延遲）"]
        RedKey["辦公去敏 Key（強制開啟 L1 + L2 可逆去敏）"]
        L1["L1：內建秘鑰規則 + 台灣結構化個資 Regex（身分證 / 手機 / 市話 / 統編 / 銀行帳號）"]
        L2["L2：ERP（Odoo）活躍客戶／公司精確詞表 + Never-Mask 白名單（每日定時同步）"]
        Restore["出線串流 Placeholder 還原（支援 SSE / tool arguments）"]
    end

    subgraph DST["3. 模型出口（雲端去敏 vs 地端直通）"]
        Local["地端 GPU 推論節點（如雙 DGX Spark / GB10 · unmasked=yes）"]
        Cloud["外部雲端模型（訂閱 OAuth / API · 只見 placeholder）"]
    end

    Dev --> RawKey
    Office --> RedKey
    RedKey -->|"目標為地端模型：自動跳過去敏"| Local
    RedKey -->|"目標為雲端模型"| L1
    L1 --> L2
    L2 -->|"送出脫敏 payload"| Cloud
    Cloud -->|"回傳 placeholder"| Restore
    Restore -->|"還原真值回到本機工具與對話"| Office
    RawKey --> Local
    RawKey --> Cloud
```

---

## 2. 現行架構的三個關鍵機制

### 1) 雙軌 Key 分流，不讓開發與辦公互拖

| 軌線 | 去敏開關 | 適用入口 | 設計原因 |
| --- | --- | --- | --- |
| **開發主線 Key** | **關**（0ms 零延遲） | Multica、Paseo 等開發與審查代理 | 開發請求大量包含程式碼識別字、路徑與技術規格，開去敏容易誤遮且多餘 |
| **辦公與客服 Key** | **開**（L1＋L2 強制去敏） | Lark 辦公助理、客服系統、Hermes Desktop 公司模式 | 對話與工具呼叫會帶入客戶姓名、電話、信箱與 ERP 資料，必須先遮罩才上雲 |

### 2) L1＋L2 混合去敏＋單趟 Trie 效能補丁

- **L1（規則與結構化台灣個資）**：沿用 Magpie 內建秘鑰／憑證偵測，加上 5 條台灣自訂規則（身分證字號、手機 `09...`、市話、帶語境前綴的統一編號與銀行帳號），並刻意避開緊鄰其他數字的長號碼，以免誤遮電商商品 ID。
- **L2（ERP 精確詞表每日同步）**：以唯讀排程每日從 ERP（Odoo）客戶主檔同步活躍個人與公司名稱進 `redactWords`，搭配物流／電商／硬體品牌與泛稱 **Never-Mask 白名單**，避免「測試」「出貨」「有限」這類常見詞被過度替換。
- **單趟 Trie 補丁（`#7227`）**：未修補前，大型 `redactWords` 詞表會退化為逐詞掃描，長對話每輪多出數秒延遲；套用單趟 Trie 掃描補丁後，即使載入千筆以上客戶詞表仍維持低延遲。
- **不使用 `word-guard` 做去敏**：社群 middleware `word-guard` 屬於破壞性替換（全部換成 `***`、無映射表無法還原，且不掃描 tool results），僅適合純敏感詞封鎖；真正需要還原真值的辦公流量一律走 Magpie 內建 `redaction` 引擎。

### 3) 地端推論免去敏直通（`unmasked=yes`）

內網地端推論節點（如雙 DGX Spark／GB10）統一標記 `unmasked=yes`。當辦公去敏 Key 的請求被路由至地端模型時，閘道會直接走 `unredactedRoute` 跳過遮罩與還原——**資料全程不出內網、0 遮罩延遲，也避免 placeholder 影響推理語意**；同一把 Key 切換到外部雲端模型時仍自動恢復強制去敏。

---

## 3. 為什麼從早期的多元件方案收斂到 Magpie

早期我們曾測試 **LiteLLM＋Presidio**（當時遇到串流與 `tool_calls` 還原缺陷），也實際上線過 **自建 FastAPI privacy sidecar＋Presidio＋雙 Redis（vault／dictionary）＋dictionary-sync＋CLIProxyAPI**。自建 sidecar 在 round-trip 準確度與合約測試上表現穩定，但需要同時維護 5 個以上獨立服務與容器網路，還要另行處理多模型訂閱切換與預算追蹤。

收斂到 **Magpie** 單一閘道後，多模型協定轉譯（OpenAI／Anthropic／Gemini）、訂閱帳號與額度管理、routing groups 與 L1／L2 可逆去敏全數集中在同一個 Go 服務內，維運面大幅簡化。

---

## 4. 真實使用優缺點分享

### 優點

1. **維運收斂成單一服務**：不再需要同時管 sidecar、兩顆 Redis、獨立 OAuth proxy 與另一套模型路由層，升級與除錯路徑集中。
2. **開發與辦公分軌互不干擾**：開發線享有 0ms 延遲與完整程式碼上下文；辦公線強制套用去敏，不用讓同事手動切換不同工具。
3. **地端模型自動免去敏**：設定 `unmasked=yes` 後，同一把辦公 Key 打地端 GPU 直接原文推論、打雲端自動遮罩，兼顧速度、品質與合規。
4. **ERP 精確字典比通用中文 NER 更貼近實務**：台灣客戶常出現簡稱、行號與中英夾雜抬頭，直接同步 ERP 客戶主檔＋白名單比純統計 NER 更可控、誤殺更少。
5. **支援串流回填與預算控管**：內建引擎會緩衝跨 chunk 被切半的 placeholder 並即時還原，同時能在同一處綁定每日成本上限與帳號輪替。

### 缺點與實務限制

1. **缺乏通用中文 NER，未入庫的陌生人名與自由格式地址會漏**：現行靠內建秘鑰規則＋Regex＋ERP 客戶詞表；還沒建進 ERP 的潛在客戶名稱或未帶明顯前綴的散落地址，只要不在詞表內就遮不到。
2. **所有 placeholder 往返都仰賴模型「照抄」**：若雲端模型在回覆或工具參數中自行改寫、翻譯或拆散 placeholder，還原就會失敗或殘留代號。
3. **詞表效能高度依賴 `#7227` 單趟補丁**：若該補丁尚未併入上游主線、升級時又漏掉重套，大規模 `redactWords` 會在長對話瞬間退化為數秒級延遲，升級時必須連同效能測試一起驗證。
4. **圖片、掃描 PDF 與語音附件不在文字去敏範圍**：若客戶直接傳證件照或掃描件，文字閘道無法遮罩（須在前段流程阻擋或先做本機 OCR 後再進閘道）。
5. **Middleware 看到的仍是去敏前內容**：若在 Magpie 外掛自訂 JS middleware，middleware 執行順序在 redaction 之前，開發客製紀錄時須小心避免把原文寫進外部 log。
6. **高並行與網路邊界須額外防護**：閘道本機埠不適合直接裸露給跨機無驗證呼叫，跨主機入口須外包驗 Key 代理；高並行批次巡檢也需控制同時連線數，避免觸發上游帳號排隊異常。

---

上一篇：[〈05 · LarkSuite 作為 AI agent channel 的三方 review〉](05-larksuite-as-ai-agent-channel-review.md)

下一篇：[〈07 · 桌面工作台、Office 與 Computer Use〉](07-desktop-workspaces-and-computer-use.md)
