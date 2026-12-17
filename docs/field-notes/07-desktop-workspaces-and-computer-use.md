# 07 · 桌面工作台、DSH Desktop、CUA 與支援 OS 範圍

桌面工作不是單一工具能包辦的。團隊任務、本機 Office 檔案、已登入網站與原生 GUI 應用程式，各有最適合的操作面。OSSLab-agent 仍以 **Lark Suite** 與 **Multica** 作為團隊交辦與專案追蹤入口；本機桌面層則演進為 **OSSLab Hermes Desktop** 與 **OSSLab DSH Desktop**（基於最新 `anywhere-labs/dsh-desktop` `v2.0.29-next`／DSH `0.3.0-rc.3` 底座）搭配獨立 **GenOffice**、可控瀏覽器與開源 Computer Use（CUA）。

---

## 1. 桌面工作面的分層角色

```mermaid
flowchart TB
    Entry["Lark Suite / Multica（團隊入口與派工）"]
    subgraph Desk["本機桌面層（經 Lark + Authentik SSO 與 Magpie 共用金鑰）"]
        DSH["OSSLab DSH Desktop（DSH 0.3.0-rc.3 · 原生背景 CUA + 離線語音）"]
        Hermes["OSSLab Hermes Desktop（公司／私人雙模式 + 多機對接）"]
        GenOffice["GenOffice（繁體中文所見即所得 Word / Excel / PPT / PDF）"]
        Browser["KasmVNC Chrome / Ego Lite / BrowseForge（可見瀏覽器 + Vaultwarden）"]
    end

    Entry --> DSH
    Entry --> Hermes
    DSH -->|"一鍵建檔開啟編輯"| GenOffice
    DSH -->|"Level 4→1 背景 UIA / AX 操作"| NativeApps["本機桌面 App（不搶前景與鼠標）"]
    Hermes --> Browser
    Hermes -->|"cua-driver / agent-desktop"| NativeApps
```

| 工作面 | 代表工具 | 角色與邊界 |
| --- | --- | --- |
| **團隊協作入口** | [Lark Suite](https://www.larksuite.com/download)、[Multica](https://github.com/multica-ai/multica) | 交辦、進度、審批與專案派工留在團隊共用脈絡，不另造第二套聊天中心。 |
| **最新桌面 Harness 宿主** | [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop)（DSH `0.3.0-rc.3`） | 整合插件生態、原生雙平台背景 CUA、離線語音與多 Harness 委派；OSSLab 版拔除外部遙測與閉源橋接，接入 Lark SSO 與 Magpie 去敏。 |
| **Office 與 PDF 編輯** | [GenOffice](https://github.com/genspark-ai/genoffice/blob/main/docs/i18n/README.zh-TW.md) | 支援原生 `.docx`、`.xlsx`、`.pptx` 與 PDF；DSH Desktop 建檔後可直接銜接獨立公司版 GenOffice 做所見即所得編輯。 |
| **網站與登入態** | [ego lite](https://github.com/citrolabs/ego-lite)、KasmVNC Chrome、BrowseForge | 網站登入與操作集中在隔離瀏覽器與真人解鎖的 Vaultwarden 會話中。 |
| **跨應用通用 CUA 備援** | [Cua Driver（trycua/cua）](https://github.com/trycua/cua) | MIT 授權的跨平台桌面 driver 與 Sandbox 元件，供非 DSH 原生環境備援使用。 |

---

## 2. 最新 DSH Desktop（DSH `0.3.0-rc.3`）核心新特性

### 1) Windows／macOS「背景優先、不佔用前台」原生 CUA

過去桌面自動化常直接移動系統滑鼠與搶前景視窗，導致操作期間人無法同時使用電腦。最新 DSH `0.3.0-rc.3` 內建的原生 CUA 改採 **Level 4 → Level 1 漸進策略**：

- **背景 API 優先（不搶焦點與游標）**：
  - **Windows（`dsh-cua-windows.exe`，.NET 10 UIA）**：優先透過 Windows UI Automation（UIA）樹、背景 `invoke` 與背景視窗訊息操作目標應用程式，**不用把視窗拉到最前面、也不佔用前台滑鼠與鍵盤**；只有在軟體完全不支援背景 UIA 時，才透過顯式開關申請 `useSystemInput`。
  - **macOS（`dsh-cua-macos`，Swift 原生 App）**：優先透過 macOS Accessibility（AX）樹進行背景讀取與操作，並內建系統授權引導。
- **真人防搶與省 token 機制**：
  - **`inputGap` 自動讓路**：偵測到使用者正在移動滑鼠或打字時自動暫讓。
  - **PTC 持久物件操作（`cua_run_code`）**：每個 Agent 配獨立 Node REPL 與持久 `CuaApp`／`CuaWindow` 物件，不必每一步都重新來回呼叫模型；支援 `showDiff: true` 增量樹輸出，並在取消或異常時自動釋放按住的按鍵（`heldInputState`）。
- **視覺監看與逐 App 授權**：
  - **`dsh-app-cast`**：透過 Electron `shared-texture`（Windows WGC＋NT Handle／macOS ScreenCaptureKit＋IOSurface）在桌面開出**即時浮動預覽窗**，不吃模型 token 就能監看背景視窗正在做什麼。
  - **`dsh-cua-animations`**：以 Windows D3D12／macOS Metal 繪製點擊穿透藍框與虛擬游標動畫；搭配逐 App 授權（「僅本次會話」或「記住選擇」），可隨時撤銷。

### 2) OSSLab 公司版近期整合特性（v1.5）

- **全介面繁體中文預設＋獨立 GenOffice 銜接**：全介面預設台灣繁體中文，在側欄或工作區一鍵建立 Office／PDF 文件後直接開啟獨立公司版 GenOffice 編輯（已移除早期外掛型 Office 套件，避免預覽與編輯互搶）。
- **常駐離線語音輸入**：內建本機 `sherpa-onnx` SenseVoice 辨識並常駐顯示於輸入列，語音不上傳雲端 ASR。
- **企業帳號與雙引擎稽核**：透過 LarkSuite → Authentik PKCE 登入與公司共用 Magpie 去敏金鑰路由模型，僅將公司模式會話納管進集中稽核，並保留本機雙引擎生圖能力。

---

## 3. AI Harness 分析特性：模型層、多 Harness 委派與取捨

從實碼架構對比來看，桌面端不只是「聊天殼」，真正決定能力上限與可維護性的是 **Harness 分層設計**：

| 分析面向 | 最新 DSH Desktop（DSH `0.3.0-rc.3`）設計 | 與傳統單體桌面助手的關鍵差異 |
| --- | --- | --- |
| **模型層 vs Harness 層** | **兩層拆開**：模型層透過 Magpie 統一呼叫 Gemini／DeepSeek／GPT 系列驅動 CUA；Harness 層透過內建 `subagent-oar` 委派本機 `codex`、`claude`、`antigravity` 等獨立 CLI Harness | 傳統助手多把單一 agent loop 寫死在主程式，難以把需要長程寫碼／除錯的工作原封交給專業 CLI Harness 執行（註：現行 OAR 子代理屬 one-shot 單次委派回傳最終文字，完整歷程留於各 Harness 原生紀錄） |
| **CUA 工具模型** | **PTC 持久 REPL（`cua_run_code`）＋增量樹＋背景 UIA/AX** | 傳統方案多註冊 15+ 單發原子點擊 MCP 工具或下載外部閉源 CDN helper，每步都要來回一輪推論、容易搶前景且缺原生即時紋理預覽 |
| **工具上下文膨脹控制** | 採插件化按 profile 掛載，支援進階工具集分層控制 | 當同時掛載瀏覽器、CUA、Office、ERP 等數十個工具時，若全部預載會拉高首輪延遲與誤選率；導入「依任務／Skill 動態解鎖（Progressive Tool Disclosure）」與「執行前護欄（Pre-Execute Guard）」是控制穩定度的關鍵 |
| **企業可控性** | 自架 Authentik／Lark SSO、Magpie L1/L2 去敏、集中稽核與開源本地組件 | 商業開箱產品常將帳號、ASR 語音、配額與遠端分享綁在外部閉源雲端，無法滿足企業個資去敏與撤權需求 |

---

## 4. 支援 OS 範圍（上游原生能力 vs OSSLab 目前發布範圍）

| 作業系統／架構 | 上游 DSH Desktop 支援 | 原生背景 CUA 與視覺預覽支援 | OSSLab 企業版目前現況 |
| --- | --- | --- | --- |
| **macOS Apple Silicon（arm64）** | ✅ 支援（macOS Universal） | ✅ **macOS 14+**（Swift `dsh-cua-macos` + ScreenCaptureKit / Metal） | ✅ **已正式發布**（OSSLab DSH Desktop v1.5 與 GenOffice v1.0 主力平台） |
| **macOS Intel（x64）** | ✅ 支援（macOS Universal） | ✅ **macOS 14+**（同上） | ⚠️ 尚未獨立發布 OSSLab DSH 企業包（可由上游流程建置） |
| **Windows x64** | ✅ 支援（NSIS 安裝檔／Portable） | ✅ **Windows 11 x64**（.NET 10 UIA 背景優先操作 + WGC / D3D12） | 🔧 已有 Windows DSH Web 一鍵部署腳本；Windows 版 OSSLab DSH Desktop 封裝依需求跟進驗證中（另 Hermes Desktop 具 Windows 分支） |
| **Linux（x64 / arm64）** | ✅ 支援（deb / AppImage / tar.gz；僅相容視窗模式、無應用內自動更新） | ❌ **未提供 DSH 原生 `dsh-cua` 執行器** | 🔧 Linux 桌面／瀏覽器自動化由 KasmVNC Chrome、BrowseForge 或 `cua-driver` 承接 |

> **註**：Windows 與 macOS 原生背景 CUA 各自依賴平台原生 UI 框架（.NET 10 UIA／WGC vs Swift AX／ScreenCaptureKit），兩平台實作不可混用；Linux 目前僅作為 DSH 宿主與開發環境，不提供上述原生背景 CUA 套件。

---

## 5. 依任務選擇操作面

| 任務 | 優先入口 | 原因 |
| --- | --- | --- |
| 需要邊讓員工用電腦、邊讓 AI 背景操作桌面 App | **DSH Desktop 原生 CUA（Win 11 / macOS 14+）** | Level 4→1 背景 UIA／AX 優先，不搶前景焦點與滑鼠，可開 `app-cast` 浮窗旁觀 |
| 查詢、建立或所見即所得編輯 Office／PDF | **GenOffice**（或 CLI／MCP 產檔） | 結構與版面精準，不必用滑鼠模擬點擊排版 |
| 操作已登入網站（電商／ERP／後台） | **KasmVNC Chrome / Ego Lite / BrowseForge** | 沿用真人解鎖的 Vaultwarden 與瀏覽器隔離，安全性與穩定度高於全桌面截圖 |
| 對外送出、付款、刪資料或權限異動 | **回到 Lark／真人確認接手** | 模型具備介面操作能力，不代表有權代為完成不可逆承諾 |

上一篇：[〈06 · 隱私脫敏 gateway 架構〉](06-privacy-masking-gateway.md) · 下一篇：[〈08 · Multica 與 Magpie：專案協作與模型閘道〉](08-multica-and-magpie-architecture.md)
