# OSSLab-agent：多人 AI Agent、Multica 與 SSO 協同架構

> **狀態：公開架構與部分元件釋出中。** 本頁用一頁整理 OSSLab 目前運作中的 AI Agent 協同架構與各範圍邊界；單機最小通道可直接使用[單機安裝提示](plans/bootstrap-from-prompt.md)。

OSSLab-agent 不是再做一個聊天網站，而是把 **Lark Suite**（日常協作入口）、**Multica**（專案派工與審查）、**Magpie**（模型閘道與個資去敏）、**多 Agent Runtime** 與 **自架基礎設施** 接在同一套身分與權限邊界內。

---

## 第一章 · 架構總覽（五大範圍）

```mermaid
flowchart TB
    subgraph S1["1. 人員入口與企業身分層 (IAM / SSO)"]
        Lark["Lark Suite（企業帳號 · IM / Mail / Docs / Base / Forms）"]
        SSO["Authentik（OIDC / IAM 群組）· CF Access · NetBird"]
    end

    subgraph S2["2. 專案協作與派工層"]
        Multica["Multica（需求 / 工單 / 多 Agent 派工 / 異家審查 / 驗收）"]
    end

    subgraph S3["3. 模型閘道與隱私去敏層（Magpie）"]
        MagpieRaw["開發主線：Magpie 直通（具名模型 / 受控群組）"]
        MagpieRedact["辦公／Hermes Hub 線：共用去敏 Key + 個人週期 Key"]
        LocalLLM["地端推論節點（如雙 DGX Spark / GB10 · 不出內網）"]
    end

    subgraph S4["4. 執行 Runtime 與可控操作面"]
        Bridge["訊息與工作台：cc-connect · lark-cli · Paseo · OSSLab Hermes Hub/Desktop"]
        Harness["多 Agent Harness（Codex / Claude Code / Gemini / OMP / DSH）"]
        Browser["可見瀏覽器：KasmVNC Chrome / BrowseForge（本人解鎖 Vaultwarden）"]
        Ops["受限工具：Termix（非互動 SSH）· RustDesk · GenOffice"]
    end

    subgraph S5["5. 版控、業務與算力底座"]
        Forgejo["Forgejo（程式碼 / Agent 邊界 / PR / 回滾點）"]
        BaseSys["Odoo 18 CE（選配 ERP）· 隔離開發機與 GPU 算力"]
    end

    Lark -->|"日常交辦 / 讀信 / 查表"| Bridge
    Lark <-->|"開單 / 階段通知 / 卡單催促"| Multica
    SSO -.->|"OIDC / PKCE 與群組授權"| Bridge
    SSO -.->|"統一帳號與存取保護"| Ops
    Bridge --> Harness
    Multica -->|"派工 / PR 審查"| Harness
    Harness -->|"程式碼與系統開發"| MagpieRaw
    Harness -->|"含客戶個資請求"| MagpieRedact
    MagpieRaw --> LocalLLM
    MagpieRedact -->|"只送 placeholder"| CloudLLM["外部訂閱 / API 模型（不見真值）"]
    MagpieRaw --> CloudLLM
    Harness --> Browser
    Harness --> Ops
    Harness --> Forgejo
    Harness --> BaseSys
    Browser -.->|"2FA / 驗證碼 / 付款"| Human["真人確認與接手"]
    Multica -.->|"合併 / 正式上線"| Human
```

---

## 第二章 · 各範圍職責與邊界

| 範圍 | 核心元件 | 負責什麼 | 明確邊界（不碰什麼） |
| --- | --- | --- | --- |
| **1. 入口與身分** | Lark Suite、Authentik、Cloudflare Access、NetBird | 團隊唯一對話／信箱／表單入口，以及 OIDC／IAM 群組授權與內外網保護 | 不把帳號密碼分散給各 bot；登入權限不等於 agent 操作權限 |
| **2. 專案與派工** | [Multica](https://github.com/multica-ai/multica) | 保存行銷與開發需求、Issue 拆解、跨 Agent 派工、異家審查與驗收紀錄 | 不取代日常 IM；不繞過人類負責人的合併與對外承諾授權 |
| **3. 模型與去敏** | Magpie、地端推論節點 | 集中管理訂閱／API／地端模型路由、共用公司去敏 Key／個人額度 Key | 雲端模型永遠不見真值；員工桌面端不直接持有上游 LLM 密鑰 |
| **4. 執行與工具** | `cc-connect`、`lark-cli`、Paseo、OSSLab Hermes Desktop／Hub、KasmVNC Chrome、BrowseForge、Termix、GenOffice | 依授權執行讀寫、公司／私人模式隔離、網站操作、受限維運與測試 | Agent 永不取得 Vaultwarden 主密碼與主機 SSH 私鑰；付款與寄信交回人 |
| **5. 版控與底座** | Forgejo、Odoo 18 CE（選配）、開發／GPU 節點 | 記錄程式與 Agent 權限設定、PR／Tag 回滾點、ERP 與地端算力支撐 | 公開 repo 不收錄環境密鑰、瀏覽器 profile、資料庫或內部網段設定 |

---

## 第三章 · 兩條核心工作流

1. **日常辦公與客服線（Lark → 去敏 → 人工放行）**
   - 同事在 Lark 群組、私訊、Mail 或 Base 交辦 → `cc-connect` 交給專屬 agent → 請求經 Magpie 遮罩個資與客戶詞表（或直通地端模型）→ 操作 Base／Odoo／可見瀏覽器 → 回傳摘要與草稿，對外寄送或付款由人接手。
2. **內部開發與行銷專案線（Multica → PR → 異家審查）**
   - 需求與驗收條件建進 Multica 工單（亦可從 Lark 直接開單）→ 指派施工 Agent 在隔離工作樹開發並發 Forgejo PR → 由不同模型家族進行獨立審查與實測驗證 → 人類負責人驗收後合併與部署。

---

## 第四章 · 設計原則

- **人只用習慣的入口**：日常溝通與審批留在 Lark，專案追蹤留在 Multica，不強迫團隊適應額外 AI 聊天頁。
- **按任務選模型與軌線**：開發主線追求零延遲直通與可追溯，辦公／客服線強制可逆去敏，敏感資料留地端模型。
- **瀏覽器可見、秘密不落地**：真人先在可見的 KasmVNC Chrome／BrowseForge 解鎖 Vaultwarden，Agent 只在該會話內協作。
- **以 Git 管理 Agent**：每個 Agent 的角色邊界、可用工具與變更都留在 Forgejo 版控，不靠口頭提示擴權。

---

## 第五章 · 分篇筆記與公開資源

| 章節 | 說明 |
| --- | --- |
| [01 · 多人 AI agent 應用](docs/field-notes/01-ai-agent-applications.md) | 同事只用 Lark，agent 如何在後端協助並讓真人接手。 |
| [02 · Lark Suite、Mail、Base 與 SSO](docs/field-notes/02-lark-suite-and-sso.md) | 為何 Lark 是唯一工作入口，以及信箱、Base 與 Authentik SSO 如何串接。 |
| [03 · 管理與治理](docs/field-notes/03-agent-governance.md) | 多人、多 agent 的分權、可見瀏覽器、Vaultwarden 與 Git 治理。 |
| [04 · 自架平台與 IT 維護](docs/field-notes/04-open-source-it-operations.md) | 身分、VPN、Git、Agent Server、Termix 與選配 Odoo 的維運分工。 |
| [05 · LarkSuite 作為 AI agent channel 的三方 review](docs/field-notes/05-larksuite-as-ai-agent-channel-review.md) | 早期方案評審定案紀錄（Free／Basic、SSO 主因與實作結論）。 |
| [06 · 隱私脫敏 gateway 架構](docs/field-notes/06-privacy-masking-gateway.md) | 現行 Magpie 雙軌金鑰、L1/L2 去敏、地端直通架構與真實優缺點。 |
| [07 · 桌面工作台、DSH Desktop、CUA 與支援 OS](docs/field-notes/07-desktop-workspaces-and-computer-use.md) | 最新 DSH Desktop（Win/Mac 背景優先不佔前台 CUA）、AI Harness 分析與 OS 支援範圍。 |
| [08 · Multica 與 Magpie：專案協作與模型閘道](docs/field-notes/08-multica-and-magpie-architecture.md) | Multica 工單派工／異家審查，與 Magpie 雙軌路由及地端推論邊界。 |
| [09 · LarkSuite × Authentik × Hermes Agent × Magpie](docs/field-notes/09-lark-authentik-iam-and-hermes-magpie.md) | Lark 帳號、Authentik SSO／IAM、OSSLab Hermes Hub 與共用 Magpie Key 整合。 |

### 公開元件與部署文件

- 單機最小通道安裝提示：[plans/bootstrap-from-prompt.md](plans/bootstrap-from-prompt.md)
- 修改版 KasmVNC Chrome（繁中輸入、CDP relay、Bitwarden policy）：[docker/chrome/README.md](docker/chrome/README.md)
- Kasm 使用者身分與安全邊界規劃：[plans/kasm-identity-cdp-and-secret-rotation.md](plans/kasm-identity-cdp-and-secret-rotation.md)
- License：[MIT License](LICENSE)
