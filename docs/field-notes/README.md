# OSSLab-agent 的實際工作筆記

這不是功能清單，也不是把尚未上線的構想當成現況。這些文章說明 OSSLab-agent 如何把 **Lark Suite**（工作入口）、**Multica**（專案協作）、**Magpie**（模型閘道與去敏）、桌面 Office 與可控瀏覽器接在一起，並把審核與接手權留在人類手上。

| 章節 | 要回答的問題 |
| --- | --- |
| [01 · 多人 AI agent 應用](01-ai-agent-applications.md) | 同事只用 Lark，agent 如何在後端進入真實工作？ |
| [02 · Lark Suite、Mail、Base 與 SSO](02-lark-suite-and-sso.md) | 為何 Lark 是唯一工作入口，也是登入入口？ |
| [03 · 管理與治理](03-agent-governance.md) | 多個 agent 怎麼分工、授權、審核與留痕？ |
| [04 · 自架平台與 IT 維護](04-open-source-it-operations.md) | 身分、VPN、Git、密碼庫、Agent Server、Odoo 選配與維護服務怎麼組成一個可維護的底座？ |
| [05 · LarkSuite 作為 AI agent channel 的三方 review](05-larksuite-as-ai-agent-channel-review.md) | **定案**：AI agent 團隊以 LarkSuite 為 channel（Free／Basic ~$6、SSO 主因、實作已完成；三方 review） |
| [06 · 隱私脫敏 gateway 架構](06-privacy-masking-gateway.md) | 訂閱制雲端 agent 之前，客戶對話、Odoo 與 email 的個資怎麼脫敏與還原？（**已部署上線並通過驗收**） |
| [07 · 桌面工作台、Office 與 Computer Use](07-desktop-workspaces-and-computer-use.md) | Lark、GenOffice、agent browser 與 Computer Use 如何分工？ |
| [08 · Multica 與 Magpie：專案協作與模型閘道](08-multica-and-magpie-architecture.md) | Multica 工單派工／異家審查，與 Magpie 雙軌路由及地端推論邊界怎麼設計？ |
| [09 · LarkSuite × Authentik × Hermes Agent × Magpie](09-lark-authentik-iam-and-hermes-magpie.md) | LarkSuite 帳號、Authentik SSO／IAM、OSSLab Hermes Agent 與共用 Magpie Key 如何串接？ |

前四篇說明入口、身分、治理與底座；第 05–06 篇記錄定案與脫敏落地；第 07–09 篇補上桌面操作層、Multica／Magpie 架構，以及 Lark＋Authentik IAM 與 Hermes／Magpie 的整合。
