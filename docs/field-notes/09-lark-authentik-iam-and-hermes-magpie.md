# 09 · LarkSuite × Authentik × Hermes Agent × Magpie：身分、IAM 與 LLM 共用金鑰架構

當公司同時有多位同事使用網頁工作台與本機桌面 Agent（如 **OSSLab Hermes Desktop**）時，最常失控的是兩件事：**帳號權限各管各的**，以及 **LLM API 金鑰散落在員工電腦上**。

OSSLab 的做法是把 **Lark Suite（企業帳號）**、**Authentik（SSO 與 IAM 授權中心）**、**OSSLab Hermes Hub（中央桌面入口與代理）** 與 **Magpie（統一 LLM 閘道與共用／個人金鑰）** 接成同一條「身分 → 授權 → 模型服務」控制鏈。

---

## 1. 整體關聯架構（畫出各範圍邊界）

```mermaid
flowchart TB
    subgraph ID["1. 帳號與 IAM 授權層（LarkSuite + Authentik）"]
        Lark["Lark Suite 企業帳號（唯一起點，無獨立密碼）"]
        AK["Authentik IdP / IAM（OIDC · PKCE · 授權群組）"]
        Edge["邊界分流：Web 走 CF Access · 桌面與 API 走本體 OIDC + 核准網路"]
    end

    subgraph HUB["2. 中央桌面入口與模式隔離（OSSLab Hermes Hub）"]
        Desktop["OSSLab Hermes Desktop（公司版桌面端）"]
        HubAuth["Hub 身分對照與裝置授權（認人 + 認裝置）"]
        CorpMode["公司模式：公司知識／Skills／受控工具／會話稽核"]
        PrivMode["私人模式：獨立本機目錄與憑證（不入公司庫、不載公司工具）"]
    end

    subgraph LLM["3. LLM 服務與金鑰控管層（Magpie）"]
        CorpKey["共用公司 Magpie Key（強制 L1/L2 可逆去敏 + 預算上限）"]
        PrivKey["員工個人 Magpie Key（同一週期額度跨端合計）"]
        Providers["上游訂閱帳號 · API · 地端 GPU 推論節點"]
    end

    Lark -->|"企業身分驗證"| AK
    AK -->|"OIDC 群組授權"| Edge
    Edge -->|"PKCE 登入換發短期裝置憑證"| Desktop
    Desktop <-->|"依身分與模式驗證請求"| HubAuth
    HubAuth --> CorpMode
    HubAuth --> PrivMode
    CorpMode -->|"公司與辦公請求"| CorpKey
    PrivMode -->|"隔離的私人模型白名單"| PrivKey
    CorpKey -->|"去敏後送雲端 / 直通地端"| Providers
    PrivKey -->|"受控模型與週期扣額"| Providers
```

---

## 2. 為什麼是 LarkSuite ＋ Authentik，而不只做單純的 SSO

| 層級 | 元件 | 解決什麼問題 |
| --- | --- | --- |
| **企業帳號源頭** | **Lark Suite** | 同事入職即持有企業帳號與唯一識別，日常在 Lark 收發訊息與信箱；離職停用企業帳號即切斷源頭。 |
| **SSO 與 IAM 權限** | **Authentik** | 把 Lark 身分轉為標準 OIDC 憑證，並用 **授權群組** 決定誰能登入哪個服務（能登入公司 SSO 不代表有權開通 Hermes Desktop 或維運系統）。 |
| **雙軌接入邊界** | **CF Access vs 本體 OIDC** | 純瀏覽器 Web 工具可用 Cloudflare Access 做外層攔截；需要長期連線或 API client 的服務（如 **OSSLab Hermes Desktop**、終端／密碼工具）改走 **應用本體 OIDC（PKCE）＋ 核准網路路徑**，避免 cookie 閘打斷用戶端。 |

---

## 3. OSSLab Hermes Agent 怎麼共用與切分 Magpie Key

員工的桌面端**永遠不直接保管上游 LLM 供應商的 OAuth 憑證或原始 API Key**，只持有經 Authentik → Lark 核發的**短期裝置授權**：

1. **公司模式（共用公司 Magpie Key + 強制去敏）**
   - 所有受管員工的 **OSSLab Hermes Desktop 公司模式**、Lark bot 與辦公自動化通道，在伺服器端透過 Hub 代理共同使用 **受控的公司 Magpie Key**。
   - 送往外部雲端模型的對話與文件內容，先經 Magpie 執行可逆去敏（遮罩結構化個資與客戶詞表，回覆於地端還原）；若改選內網地端模型，流量不出內網、零遮罩延遲。
   - 登入時由 Hub 自動替裝置配發可撤銷的獨立稽核識別（區分「哪位員工、哪台電腦」），讓會話與工具紀錄可追溯。
2. **私人模式與通用用戶端（同一人共用個人 Magpie Key）**
   - 同事在同一個 Hermes Desktop 畫面可一鍵切換為私人模式，沿用同一組 **Lark → Authentik** 身分完成授權。
   - 私人模式的本機目錄、歷史對話與憑證命名空間完全獨立，**不載入公司工具、不讀寫公司資料、也不送進公司會話稽核**。
   - 背後由管理員依員工清單配發專屬的 **個人 Magpie Key**，並可跨核准的模型用戶端共用同一份週期預算（上游仍可共用公司既有訂閱池，帳務與限額在 Magpie 分開計量）。

---

## 4. 一鍵離職與撤權連動

因為 **Lark 身分、Authentik 群組、Hermes Hub 裝置授權與 Magpie Key** 全部串在同一個身分識別上，人員異動時不需要逐台電腦收金鑰：

1. 在 **Authentik** 停用帳號或移出授權群組。
2. 在 **Hermes Hub** 撤銷該員工的所有裝置憑證（同時中斷並鎖定對應的稽核寫入角色，保留歷史紀錄供稽核）。
3. 在 **Magpie** 停用或輪替該員工的個人 Gateway Key，任何通用用戶端立即無法再呼叫推論服務。

回到總覽：[〈OSSLab-agent 完整架構〉](../../README.md) · 上一篇：[〈08 · Multica 與 Magpie〉](08-multica-and-magpie-architecture.md)
