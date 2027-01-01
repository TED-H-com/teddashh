<a id="traditional-chinese"></a>

<p align="right">
  <a href="./README.md">English</a> · <strong>繁體中文</strong>
</p>

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/profile-hero-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg">
    <img src="./assets/profile-hero-light.svg" width="100%" alt="Ted Huang：把企業 IT 經驗用在 AI Agent 系統。">
  </picture>
</p>

<p align="center">
  <strong>企業 IT 維運者，現在打造真正能落地的 AI 系統。</strong><br>
  多 AI 工作流 · Agent 治理 · 長期記憶
</p>

<p align="center">
  <a href="https://ai-sister.com"><strong>前往 Ai-Sister Web ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://teddashh.github.io/?lang=zh-TW"><strong>全部 23 個專案介紹頁 →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://teddashh.github.io/experience/?lang=zh-TW"><strong>經歷 →</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:ted@ted-h.com"><strong>Email ↗</strong></a>
</p>

<table width="100%">
  <tr>
    <td width="33%" align="center">
      <strong>20 年</strong><br><sub>企業 IT</sub>
    </td>
    <td width="33%" align="center">
      <strong>23 個專案</strong><br><sub>中英雙語介紹頁</sub>
    </td>
    <td width="33%" align="center">
      <strong>4 套 AI</strong><br><sub>Claude · GPT · Gemini · Grok</sub>
    </td>
  </tr>
</table>

---

## 代表作。

先看這六個，都是 2026 年做的。

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Control-AI-Chat/?lang=zh-TW">Control AI Chat</a></strong><br>
      <sub>AI 治理</sub>
    </td>
    <td width="68%" valign="top">
      給公司自己架的 AI 聊天系統。哪個群組能用哪個模型由管理者設定，每一則提問和回覆都要過規則檢查，每次請求先保留預算、跑完再結算。稽核紀錄每個租戶一條雜湊鏈，附驗證程式。線上有不用登入的 demo。<br><br>
      <code>TypeScript</code> <code>Hono</code> <code>React</code> <code>SQLite</code> <code>Docker</code><br><br>
      <a href="https://ted-h-com.github.io/Control-AI-Chat/?lang=zh-TW">專案介紹 →</a> · <a href="https://github.com/TED-H-com/Control-AI-Chat">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Intune/?lang=zh-TW">AI-Intune</a></strong><br>
      <sub>機器管控</sub>
    </td>
    <td width="68%" valign="top">
      管跑 AI 開發助理的那些機器：一個 Hub，每台機器裝一個 Agent。變更先推 Canary 再推 Stable。機器自己回報成功不算，要另一台主機上的查核程式確認過，這次變更才算完成。Linux 已部署，macOS 和 Windows 的 Agent 每個 pull request 都在 CI 上裝起來驗，實機還沒驗收。<br><br>
      <code>Go</code> <code>SQLite</code> <code>Docker</code> <code>Linux</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Intune/?lang=zh-TW">專案介紹 →</a> · <a href="https://github.com/TED-H-com/AI-Intune">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/ai-security-scanner/?lang=zh-TW">ai-security-scanner</a></strong><br>
      <sub>資安檢查</sub>
    </td>
    <td width="68%" valign="top">
      桌面的資安檢查工具。25 種開源掃描工具在容器裡跑，容器用摘要值固定版本，結果合成一份報告。查了什麼和查到什麼分開記，空白的報告就不會被當成全部查過。要掃外部系統，得先有一份寫明目標、會到期的授權。<br><br>
      <code>Rust</code> <code>Tauri</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/ai-security-scanner/?lang=zh-TW">專案介紹 →</a> · <a href="https://github.com/TED-H-com/ai-security-scanner">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-chat-desktop/?lang=zh-TW">Multi-AI Chat Desktop</a></strong><br>
      <sub>多 AI 工作流程</sub>
    </td>
    <td width="68%" valign="top">
      把 ChatGPT、Claude、Gemini、Grok 四個已登入的服務放進同一個桌面工作區，不用 API 金鑰。到 2026 年 12 月有 170 多顆星、38 個 fork，外部貢獻者的 pull request 合併了 28 個。功能凍結在 v1.9.11，之後只維護相容性。<br><br>
      <code>Tauri 2</code> <code>React</code> <code>TypeScript</code> <code>Rust</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat-desktop/?lang=zh-TW">專案介紹 →</a> · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Sister/">AI-Sister</a></strong><br>
      <sub>本機記憶</sub>
    </td>
    <td width="68%" valign="top">
      桌面記憶夥伴。畫面上的文字記在自己的電腦裡，搜尋也在本機做，回答的每一句都附來源，只要有一句引用了沒取回的來源，整個回答作廢。現在是 alpha，有 Windows 和 Ubuntu X11 版。<br><br>
      <code>Rust</code> <code>Tauri</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Sister/">專案介紹 →</a> · <a href="https://github.com/TED-H-com/AI-Sister">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://freetwai.com/">Freedom Platform</a></strong><br>
      <sub>社群平台</sub>
    </td>
    <td width="68%" valign="top">
      自由工坊（FreeTWAI）社群網站背後的平台，有會員註冊、公會和技能書、小隊。會員自己的 Agent 也能進來，預設什麼都不能做，列在允許清單上的才行。我是主要作者，也負責維護。到 2026 年 12 月，960 多個已合併的 pull request 裡大約一半是我寫的，別人寫的我審過 110 個，其餘出自十位左右的成員。<br><br>
      <code>TypeScript</code> <code>Hono</code> <code>PostgreSQL</code> <code>React</code><br><br>
      <a href="https://freetwai.com/">線上網站 ↗</a> · <a href="https://github.com/FreeTWAI/freedom-platform">原始碼 ↗</a>
    </td>
  </tr>
</table>

---

## 方法從哪裡來。

<p align="center">
  <picture>
    <source media="(max-width: 1199px)" srcset="./assets/profile-throughline-stacked-zh.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-throughline-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-throughline-light-zh.svg">
    <img src="./assets/profile-throughline-light-zh.svg" alt="圖：LPMud 遊戲伺服器連到長時間跑的 Agent。維運公司的系統連到在 ERP 上營運 Agent、Control AI Chat、AI-Intune 和 ai-security-scanner。">
  </picture>
</p>

每一條箭頭，都從以前做的事指向 2026 年用到同一套做法的地方。最後三點圖上沒有畫。

* 大學時我在 LPMud 當巫師，後來管主機。那個世界靠 heart_beat 一直跑，權限在 runtime 驗證，長時間跑的 Agent 要顧的也是這兩件事。
* 工廠的紀錄只認 ERP 這一套。Agent 我也放上 ERP 管，Agent 是員工，任務是工單。
* 公司裡誰能進哪個系統要管，Control AI Chat 管的是誰能用哪個模型、能花多少。
* 公司的電腦用 Intune 管，跑 AI 開發助理的機器我寫了 AI-Intune 來管。
* 資安維運每天要看好幾套工具的結果，ai-security-scanner 把 25 種掃描工具的結果收成一份報告。
* 端點偵測與回應從只發警示改成主動處置，網頁應用程式防火牆從偵測改成阻擋。Agent 的規則也一樣，必須控制的用 hook 做成 enforced。
* 2018 年遭勒索軟體攻擊，靠異地備份在大約 48 小時內把 ERP 還原。Agent 每個任務結束都寫交接紀錄，記憶放在本機的 SQLite 和 Git，事件紀錄可以重播。
* 2010 年的碩士專題，我設計了程式答不出來時把問題轉給真人的機制。Agent 也留著人工核准這一關，工作可以自己跑，下一步怎麼走要人看過紀錄再決定。

---

## 正在線上運作。

<p><img src="./assets/profile-section-production-zh.svg" width="100%" alt="正在線上運作。"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <img alt="LIVE / MULTI-AI" src="https://img.shields.io/badge/LIVE%20%2F%20MULTI-AI-1A7F37?style=flat-square"><br><br>
      <strong><a href="https://ai-sister.com">Ai-Sister Web ↗</a></strong><br>
      <sub>一個輸入，四套 AI。</sub>
    </td>
    <td width="68%" valign="top">
      原本 Ai-Sister 服務背後、正式上線的 Web App，同時調度 ChatGPT、Claude、Gemini、Grok；支援平行對話、結構化辯論、八步 Coding Loop、多輪圓桌與單一 Agent 模式。它和下方較新的開源 AI-Sister 桌面記憶夥伴是不同產品。<br><br>
      <code>Hono</code> <code>React</code> <code>SQLite</code> <code>SSE</code> <code>Oracle Cloud ARM</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat/?lang=zh-TW">看看它從哪裡開始 →</a>
    </td>
  </tr>
</table>

---

## 公開作品。

<p><img src="./assets/profile-section-public-zh.svg" width="100%" alt="公開作品。"></p>

<!-- projects:start -->
<!-- Generated from hub.json in TED-H-com/ted-h-com.github.io by kit/render_profile.py. -->

這 23 個專案都有中英雙語介紹頁，列出目前進度與原始碼開放情形。

<p><img src="./assets/profile-group-ai-tools-zh.svg" width="100%" alt="01 / AI 工具"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-chat-desktop/?lang=zh-TW">Multi-AI Chat Desktop</a></strong><br>
      <img alt="穩定" src="https://img.shields.io/badge/%E7%A9%A9%E5%AE%9A-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      把四個已登入的 AI 服務放在同一個桌面工作空間，支援引導式審查、檢查點與重播。正式版 v1.9.11，功能已凍結，持續維護相容性。<br><br>
      <a href="https://github.com/TED-H-com/multi-ai-chat-desktop/stargazers"><img alt="Multi-AI Chat Desktop stars" src="https://img.shields.io/github/stars/TED-H-com/multi-ai-chat-desktop?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/multi-ai-chat-desktop/releases/latest"><img alt="Multi-AI Chat Desktop release" src="https://img.shields.io/github/v/release/TED-H-com/multi-ai-chat-desktop?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Tauri 2</code> <code>React</code> <code>TypeScript</code> <code>Rust</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat-desktop/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop">原始碼 ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop/releases/latest">下載 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Sister/">AI-Sister</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      桌面記憶夥伴，在本機記錄、辨識畫面文字，回答可點回來源。Alpha.174 提供 Windows 與 Ubuntu X11 下載，macOS 仍待交付。<br><br>
      <a href="https://github.com/TED-H-com/AI-Sister/stargazers"><img alt="AI-Sister stars" src="https://img.shields.io/github/stars/TED-H-com/AI-Sister?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/AI-Sister/releases"><img alt="AI-Sister release" src="https://img.shields.io/github/v/release/TED-H-com/AI-Sister?include_prereleases&amp;style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Tauri 2</code> <code>Rust</code> <code>SQLite</code> <code>Local OCR</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Sister/">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/AI-Sister">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-chat/?lang=zh-TW">Multi-AI Chat</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      在 Chrome 側邊面板協調四個 AI 服務，可在重啟後接續工作流程。GitHub 提供 v0.5.4，Chrome 商店目前為 v0.3.0。<br><br>
      <a href="https://github.com/TED-H-com/multi-ai-chat/stargazers"><img alt="Multi-AI Chat stars" src="https://img.shields.io/github/stars/TED-H-com/multi-ai-chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/multi-ai-chat/releases/latest"><img alt="Multi-AI Chat release" src="https://img.shields.io/github/v/release/TED-H-com/multi-ai-chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Chrome MV3</code> <code>React</code> <code>TypeScript</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-chat">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-terminal/?lang=zh-TW">Multi-AI Terminal</a></strong><br>
      <img alt="暫停開發" src="https://img.shields.io/badge/%E6%9A%AB%E5%81%9C%E9%96%8B%E7%99%BC-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      本機工作台，在 Claude Code、Codex、Grok、Antigravity 的 headless runtime 上跑分階段的多 agent 工作流程，有關卡，也有可重播的證據紀錄。<br><br>
      <a href="https://github.com/TED-H-com/multi-ai-terminal/stargazers"><img alt="Multi-AI Terminal stars" src="https://img.shields.io/github/stars/TED-H-com/multi-ai-terminal?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/multi-ai-terminal/releases/latest"><img alt="Multi-AI Terminal release" src="https://img.shields.io/github/v/release/TED-H-com/multi-ai-terminal?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>TypeScript</code> <code>React</code> <code>Node.js</code> <code>Tauri 2</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-terminal/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-terminal">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/metamuse-cli/?lang=zh-TW">MetaMuse CLI</a></strong><br>
      <img alt="早期階段" src="https://img.shields.io/badge/%E6%97%A9%E6%9C%9F%E9%9A%8E%E6%AE%B5-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      在自己的電腦上保存留言、字幕與附來源的草稿。0.1.0a2 alpha 支援本機匯入、文字搜尋與匯出。<br><br>
      <a href="https://github.com/TED-H-com/metamuse-cli/stargazers"><img alt="MetaMuse CLI stars" src="https://img.shields.io/github/stars/TED-H-com/metamuse-cli?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/metamuse-cli/releases"><img alt="MetaMuse CLI release" src="https://img.shields.io/github/v/release/TED-H-com/metamuse-cli?include_prereleases&amp;style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Python</code> <code>CLI</code> <code>MCP</code> <code>SQLite</code><br><br>
      <a href="https://ted-h-com.github.io/metamuse-cli/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/metamuse-cli">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Web_Comfyui/?lang=zh-TW">Web ComfyUI</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      ComfyUI 的本機操作介面，整合圖片、影片、語音工作流、佇列與素材庫。靜態展示可試 107 個預先準備的案例，實際生成在自己的安裝環境執行。<br><br>
      <a href="https://github.com/TED-H-com/Web_Comfyui/stargazers"><img alt="Web ComfyUI stars" src="https://img.shields.io/github/stars/TED-H-com/Web_Comfyui?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/Web_Comfyui/releases/latest"><img alt="Web ComfyUI release" src="https://img.shields.io/github/v/release/TED-H-com/Web_Comfyui?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Python</code> <code>ComfyUI</code> <code>JavaScript</code><br><br>
      <a href="https://ted-h-com.github.io/Web_Comfyui/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/Web_Comfyui">原始碼 ↗</a> · <a href="https://ted-h-com.github.io/Web_Comfyui/demo/">互動展示 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/ai-brainstorming/?lang=zh-TW">AI Brainstorming</a></strong><br>
      <img alt="暫停開發" src="https://img.shields.io/badge/%E6%9A%AB%E5%81%9C%E9%96%8B%E7%99%BC-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      點子審查的小型網頁 app：選 5、12 或 16 輪，先離開，之後用連結或 email 拿到 Markdown 報告。<br><br>
      <a href="https://github.com/TED-H-com/ai-brainstorming/stargazers"><img alt="AI Brainstorming stars" src="https://img.shields.io/github/stars/TED-H-com/ai-brainstorming?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Hono</code> <code>React</code> <code>SQLite</code> <code>OpenRouter</code><br><br>
      <a href="https://ted-h-com.github.io/ai-brainstorming/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/ai-brainstorming">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/claude-idea-review-skill/?lang=zh-TW">Claude Idea Review Skill</a></strong><br>
      <img alt="穩定" src="https://img.shields.io/badge/%E7%A9%A9%E5%AE%9A-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Claude Code skill：在你花時間動手之前，先讓點子經過 5、12 或 16 輪的審查。<br><br>
      <a href="https://github.com/TED-H-com/claude-idea-review-skill/stargazers"><img alt="Claude Idea Review Skill stars" src="https://img.shields.io/github/stars/TED-H-com/claude-idea-review-skill?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Claude Code skill</code> <code>Python</code><br><br>
      <a href="https://ted-h-com.github.io/claude-idea-review-skill/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/claude-idea-review-skill">原始碼 ↗</a>
    </td>
  </tr>
</table>

<p><img src="./assets/profile-group-agents-zh.svg" width="100%" alt="02 / Agent 基礎建設"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/bat-agent-connector/?lang=zh-TW">Better Agent Dashboard</a></strong><br>
      <img alt="早期階段" src="https://img.shields.io/badge/%E6%97%A9%E6%9C%9F%E9%9A%8E%E6%AE%B5-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Better Agent Terminal 的非官方配套儀表板，有網頁版與桌面版，把 GitHub 議題、agent 工作、審查決定與交付紀錄串在一起。目前是開發預覽版 v0.2.23，互動展示使用合成資料。<br><br>
      <a href="https://github.com/TED-H-com/bat-agent-connector/stargazers"><img alt="Better Agent Dashboard stars" src="https://img.shields.io/github/stars/TED-H-com/bat-agent-connector?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/bat-agent-connector/releases/latest"><img alt="Better Agent Dashboard release" src="https://img.shields.io/github/v/release/TED-H-com/bat-agent-connector?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Python</code> <code>Web</code> <code>Tauri</code> <code>MCP</code><br><br>
      <a href="https://ted-h-com.github.io/bat-agent-connector/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/bat-agent-connector">原始碼 ↗</a> · <a href="https://ted-h-com.github.io/bat-agent-connector/demo/">互動展示 ↗</a> · <a href="https://github.com/TED-H-com/bat-agent-connector/releases">版本下載 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/openclaw-hermes-watcher/?lang=zh-TW">openclaw-hermes-watcher</a></strong><br>
      <img alt="穩定" src="https://img.shields.io/badge/%E7%A9%A9%E5%AE%9A-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      OpenClaw 主機的守護型演化層：Hermes 研究並提案，Bash watcher 照規則每分鐘檢查防寫的政策基準，高風險的變更留給操作者決定。<br><br>
      <a href="https://github.com/TED-H-com/openclaw-hermes-watcher/stargazers"><img alt="openclaw-hermes-watcher stars" src="https://img.shields.io/github/stars/TED-H-com/openclaw-hermes-watcher?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/openclaw-hermes-watcher/releases/latest"><img alt="openclaw-hermes-watcher release" src="https://img.shields.io/github/v/release/TED-H-com/openclaw-hermes-watcher?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Bash</code> <code>systemd</code> <code>YAML</code><br><br>
      <a href="https://ted-h-com.github.io/openclaw-hermes-watcher/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/openclaw-hermes-watcher">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/TokenMonster/?lang=zh-TW">TokenMonster</a></strong><br>
      <img alt="暫停開發" src="https://img.shields.io/badge/%E6%9A%AB%E5%81%9C%E9%96%8B%E7%99%BC-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      在你自己的電腦上追蹤 Claude Code、Codex、Gemini CLI、Grok Build 的 token 用量，有即時儀表板，陪伴角色會隨真實里程碑成長。<br><br>
      <a href="https://github.com/TED-H-com/TokenMonster/stargazers"><img alt="TokenMonster stars" src="https://img.shields.io/github/stars/TED-H-com/TokenMonster?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/TokenMonster/releases"><img alt="TokenMonster release" src="https://img.shields.io/github/v/release/TED-H-com/TokenMonster?include_prereleases&amp;style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>TypeScript</code> <code>Electron</code> <code>Node.js</code> <code>SQLite</code><br><br>
      <a href="https://ted-h-com.github.io/TokenMonster/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/TokenMonster">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/clawd-lobster/?lang=zh-TW">Clawd-Lobster</a></strong><br>
      <img alt="暫停開發" src="https://img.shields.io/badge/%E6%9A%AB%E5%81%9C%E9%96%8B%E7%99%BC-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      包在 Claude Code CLI 外面的實驗性工具組：四個角色的規格小組（架構、審查、實作、測試）、每個工作區各自的記憶，以及跨機器的 Git 定時同步。目前不再維護。<br><br>
      <a href="https://github.com/TED-H-com/clawd-lobster/stargazers"><img alt="Clawd-Lobster stars" src="https://img.shields.io/github/stars/TED-H-com/clawd-lobster?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Python</code> <code>MCP</code> <code>SQLite</code> <code>Claude Code</code><br><br>
      <a href="https://ted-h-com.github.io/clawd-lobster/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/clawd-lobster">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/mcp-memory-server/?lang=zh-TW">MCP Memory Server</a></strong><br>
      <img alt="暫停開發" src="https://img.shields.io/badge/%E6%9A%AB%E5%81%9C%E9%96%8B%E7%99%BC-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      給 agent 用的長期記憶 MCP 伺服器：決策、已解決的問題、待回答的問題與知識，每個工作區一個 SQLite 檔案。v0.1.0，2026 年 3 月起不再積極維護。<br><br>
      <a href="https://github.com/TED-H-com/mcp-memory-server/stargazers"><img alt="MCP Memory Server stars" src="https://img.shields.io/github/stars/TED-H-com/mcp-memory-server?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Python</code> <code>FastMCP</code> <code>SQLite</code><br><br>
      <a href="https://ted-h-com.github.io/mcp-memory-server/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/mcp-memory-server">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/bat-cowork/?lang=zh-TW">bat-cowork</a></strong><br>
      <img alt="早期階段" src="https://img.shields.io/badge/%E6%97%A9%E6%9C%9F%E9%9A%8E%E6%AE%B5-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      伺服器優先的協作工作站：Paseo 衍生的 daemon，加上 Better Agent Terminal 桌面端。仍在開發中，尚未發布。<br><br>
      <a href="https://github.com/TED-H-com/bat-cowork/stargazers"><img alt="bat-cowork stars" src="https://img.shields.io/github/stars/TED-H-com/bat-cowork?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>TypeScript</code> <code>Node.js</code> <code>Tauri</code><br><br>
      <a href="https://ted-h-com.github.io/bat-cowork/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/bat-cowork">原始碼 ↗</a>
    </td>
  </tr>
</table>

<p><img src="./assets/profile-group-security-zh.svg" width="100%" alt="03 / 資安與 IT"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Control-AI-Chat/?lang=zh-TW">Control AI Chat</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      自架 AI 聊天系統，依群組管理模型權限，逐則檢查提示詞與回覆，並提供預算保留、以雜湊鏈串接的稽核紀錄與資料保留控制。目前版本 v1.0.4，使用自己的供應商憑證。<br><br>
      <a href="https://github.com/TED-H-com/Control-AI-Chat/stargazers"><img alt="Control AI Chat stars" src="https://img.shields.io/github/stars/TED-H-com/Control-AI-Chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/Control-AI-Chat/releases/latest"><img alt="Control AI Chat release" src="https://img.shields.io/github/v/release/TED-H-com/Control-AI-Chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>TypeScript</code> <code>Hono</code> <code>React</code> <code>SQLite</code> <code>Docker</code><br><br>
      <a href="https://ted-h-com.github.io/Control-AI-Chat/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/Control-AI-Chat">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Intune/?lang=zh-TW">AI-Intune</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      管理 AI 機器的控制平臺：註冊主機、部署軟體設定、驗證工作並保留證據。Linux 已部署，macOS 與 Windows 仍待實機驗收。<br><br>
      <a href="https://github.com/TED-H-com/AI-Intune/stargazers"><img alt="AI-Intune stars" src="https://img.shields.io/github/stars/TED-H-com/AI-Intune?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/AI-Intune/releases/latest"><img alt="AI-Intune release" src="https://img.shields.io/github/v/release/TED-H-com/AI-Intune?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Go</code> <code>Linux</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Intune/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/AI-Intune">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/ai-security-scanner/?lang=zh-TW">ai-security-scanner</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      桌面資安工作台，在固定版本的容器裡執行 25 種開放原始碼掃描工具，把證據整理成一份報告，涵蓋範圍與發現事項分開呈現。目前版本 v0.9.1，提供 Windows、macOS 與 Linux 安裝檔。<br><br>
      <a href="https://github.com/TED-H-com/ai-security-scanner/stargazers"><img alt="ai-security-scanner stars" src="https://img.shields.io/github/stars/TED-H-com/ai-security-scanner?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/ai-security-scanner/releases/latest"><img alt="ai-security-scanner release" src="https://img.shields.io/github/v/release/TED-H-com/ai-security-scanner?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Rust</code> <code>Tauri</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/ai-security-scanner/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/ai-security-scanner">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Freedom-VPN/">Freedom VPN</a></strong><br>
      <img alt="早期階段" src="https://img.shields.io/badge/%E6%97%A9%E6%9C%9F%E9%9A%8E%E6%AE%B5-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      在自己的主機上經營會員制 VPN 的平台：連線由自架的 NetBird 協調，Freedom VPN 管理訂閱、裝置、用量與 Ubuntu 出口節點。v1.0.1 供自行架設，沒有對外營運的 Freedom VPN 服務。<br><br>
      <a href="https://github.com/TED-H-com/Freedom-VPN/stargazers"><img alt="Freedom VPN stars" src="https://img.shields.io/github/stars/TED-H-com/Freedom-VPN?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/Freedom-VPN/releases/latest"><img alt="Freedom VPN release" src="https://img.shields.io/github/v/release/TED-H-com/Freedom-VPN?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Go</code> <code>NetBird</code> <code>PostgreSQL</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/Freedom-VPN/">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/Freedom-VPN">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/idn-homograph-example/?lang=zh-TW">IDN Homograph Demo</a></strong><br>
      <img alt="穩定" src="https://img.shields.io/badge/%E7%A9%A9%E5%AE%9A-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      一頁式的中英雙語資安意識示範：看看長得一模一樣的 Unicode 網域，怎麼冒充真的網站。<br><br>
      <a href="https://github.com/TED-H-com/idn-homograph-example/stargazers"><img alt="IDN Homograph Demo stars" src="https://img.shields.io/github/stars/TED-H-com/idn-homograph-example?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>HTML</code> <code>CSS</code> <code>JavaScript</code><br><br>
      <a href="https://ted-h-com.github.io/idn-homograph-example/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/idn-homograph-example">原始碼 ↗</a> · <a href="https://project-9ogsa.vercel.app">線上示範 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://teddashh.github.io/Line-Shop/?lang=zh-TW">Line-Shop</a></strong><br>
      <img alt="持續開發" src="https://img.shields.io/badge/%E6%8C%81%E7%BA%8C%E9%96%8B%E7%99%BC-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      給 LINE 團購店家的自架商店範本。買家確認品項與配送資料後，店家在同一張 WooCommerce 訂單上核對收款、追蹤交付。<br><br>
      <code>Private source / 原始碼不公開</code><br><br>
      <code>WordPress</code> <code>WooCommerce</code> <code>LINE</code><br><br>
      <a href="https://teddashh.github.io/Line-Shop/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://teddashh.github.io/Line-Shop/demo/">唯讀展示 ↗</a>
    </td>
  </tr>
</table>

<p><img src="./assets/profile-group-small-zh.svg" width="100%" alt="04 / 小作品與筆記"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/reset-therapy/?lang=zh-TW">重置 Therapy</a></strong><br>
      <img alt="小玩具" src="https://img.shields.io/badge/%E5%B0%8F%E7%8E%A9%E5%85%B7-B22234?style=flat-square">
    </td>
    <td width="68%" valign="top">
      中英雙語的抗倦怠小玩具：看著四個假的 AI 額度面板燒光，再讓黃金龍幫你重置。<br><br>
      <a href="https://github.com/TED-H-com/reset-therapy/stargazers"><img alt="Reset Therapy stars" src="https://img.shields.io/github/stars/TED-H-com/reset-therapy?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>HTML</code> <code>JavaScript</code><br><br>
      <a href="https://ted-h-com.github.io/reset-therapy/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/reset-therapy">原始碼 ↗</a> · <a href="https://ted-h-com.github.io/reset-therapy/play/?lang=zh">開始玩 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/zhan-dou-tuo-luo/?lang=zh-TW">AI 教你打陀螺</a></strong><br>
      <img alt="筆記" src="https://img.shields.io/badge/%E7%AD%86%E8%A8%98-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      戰鬥陀螺 Beyblade X 中文筆記：為什麼決定勝負的是分數而不是誰轉得最久，以及怎麼配 3v3 牌組。<br><br>
      <a href="https://github.com/TED-H-com/zhan-dou-tuo-luo/stargazers"><img alt="AI Beyblade X Notes stars" src="https://img.shields.io/github/stars/TED-H-com/zhan-dou-tuo-luo?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Markdown</code> <code>繁體中文</code><br><br>
      <a href="https://ted-h-com.github.io/zhan-dou-tuo-luo/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/TED-H-com/zhan-dou-tuo-luo">原始碼 ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://teddashh.github.io/freeworkshop-issue-assets/?lang=zh-TW">freeworkshop-issue-assets</a></strong><br>
      <img alt="工具倉庫" src="https://img.shields.io/badge/%E5%B7%A5%E5%85%B7%E5%80%89%E5%BA%AB-0A2342?style=flat-square">
    </td>
    <td width="68%" valign="top">
      自由工坊社群機器人從 Discord 開 GitHub issue 時用的圖片倉庫，因為 Discord 附件連結會過期。<br><br>
      <a href="https://github.com/teddashh/freeworkshop-issue-assets/stargazers"><img alt="freeworkshop-issue-assets stars" src="https://img.shields.io/github/stars/teddashh/freeworkshop-issue-assets?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>GitHub</code> <code>Discord bot</code><br><br>
      <a href="https://teddashh.github.io/freeworkshop-issue-assets/?lang=zh-TW">專案介紹 ↗</a> · <a href="https://github.com/teddashh/freeworkshop-issue-assets">原始碼 ↗</a>
    </td>
  </tr>
</table>

<p align="right"><a href="https://teddashh.github.io/?lang=zh-TW"><strong>全部 23 個專案介紹頁 →</strong></a></p>
<!-- projects:end -->

---

## 過去一年。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-narrow-dark.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-medium-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-medium-light.svg">
    <img src="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-medium-light.svg" width="100%" alt="我過去 12 個月的 GitHub 動態：總數、每週貢獻、Commit 時段（UTC）和主要語言。">
  </picture>
</p>

<p align="center"><sub>只用公開資料，每天自動更新，圖是我 fork 的 <a href="https://github.com/TED-H-com/github-profile-summary-cards">github-profile-summary-cards</a> 畫的。</sub></p>

---

## 我怎麼做。

<table width="100%">
  <tr>
    <td width="10%" align="center"><code>01</code></td>
    <td width="90%"><strong>維運優先。</strong><br>能在真實環境穩定跑幾個月，比在 demo 裡顯得聰明更重要。</td>
  </tr>
  <tr>
    <td width="10%" align="center"><code>02</code></td>
    <td width="90%"><strong>人類保有權限。</strong><br>Agent 可以研究與受限執行；權限和升級決策必須始終明確。</td>
  </tr>
  <tr>
    <td width="10%" align="center"><code>03</code></td>
    <td width="90%"><strong>預設可延續。</strong><br>狀態能保存、工作能恢復、決策可稽核，失敗也必須留下證據。</td>
  </tr>
</table>

## 技術棧。

**產品系統**

`TypeScript` · `React` · `Hono` · `Tauri` · `Rust` · `Go` · `Python` · `MCP` · `SQLite` · `PostgreSQL` · `Oracle` · `Bash`

**企業維運**

`M365` · `Entra ID` · `條件式存取` · `Intune` · `SIEM / MDR` · `EDR` · `SharePoint Online` · `Google Workspace` · `Salesforce` · `Dynamics NAV` · `MES / OEE` · `Domo` · `NIST CSF` · `ISO 27001`

## 現在。

```text
current-focus/
├── 調度  Claude · GPT · Gemini · 本地模型
├── 治理  明確角色 · 人類權限 · 誠實評分
└── 維運  Production 系統 · 每天運作
```

<details>
<summary><strong>完整經歷。</strong></summary>

**台灣，1985-2008。** 中央大學資工系；管理校園網路、共同開發營運至今 20+ 年的 MUD，也經營過全校最高人氣的 BBS 個版。

**美國，2008 至今。** 取得 CIS 碩士後，在真實企業裡做了近 20 年的身分、端點、ERP、BI、CRM 與資安維運。

*製造業，2010 至 2019 年。* 進一家濕紙巾製造廠的時候，公司還沒有專任的 IT，離開時我是資訊暨組織發展主管。三座工廠重新導入 ERP，我負責系統架構，批號追溯和 MRP 都在裡面，總帳歷史移轉回 2007 年。100 多台包裝機和充填機接上 MES，OEE 報表每天自動出。500 多項候選指標收斂成大約 100 項 KPI，每個月在董事會議檢討。2018 年勒索軟體把伺服器連同本地備份一起加密，我們靠異地備份在大約 48 小時內把 ERP 還原，沒有付贖金。

*自己的事業，2019 至 2021 年。* 加入一家和牛進口商的創始團隊，負責日常營運，2020 年 3 月開了直接賣給消費者的和牛店。

*資安、身分與 Microsoft 365，2021 年至今。* 在一家石化製造商，到職頭幾個月寫了資安差距分析。之後和基礎架構團隊、外部廠商把 SIEM、SOC/MDR、EDR、Intune、條件式存取、WAF 阻擋模式、紅隊演練、資安意識訓練一項一項做成日常作業。和團隊一起規劃了 Office 365 信箱移轉，SharePoint Online 是我提的建議，2024 年動手移轉。

**現在。** 把這個 Operator 視角帶進 AI 產品：不只問「哪段 Code 最聰明」，而是問「人們會不會信任、採用、救得回來，而且願意一直使用？」

2026 年我回頭寫程式，和 AI 開發助理一起寫，做出來的工具開源。失敗的過程寫在 ted-h.com 的文章裡，其中一篇講一組 Agent 誠實計分之後只剩 51%，後來才做到 336 步通過 316 步。

<a href="https://teddashh.github.io/experience/?lang=zh-TW"><strong>完整經歷頁 →</strong></a>

</details>

---

<p align="center">
  <code>台灣 → 美國</code><br><br>
  <a href="https://ted-h.com">ted-h.com</a> · <a href="mailto:ted@ted-h.com">ted@ted-h.com</a>
</p>
