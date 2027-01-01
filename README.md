<a id="english"></a>

<p align="right">
  <strong>English</strong> · <a href="./README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/profile-hero-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg">
    <img src="./assets/profile-hero-light.svg" width="100%" alt="Ted Huang: Enterprise IT experience, applied to AI agent systems.">
  </picture>
</p>

<p align="center">
  <strong>Enterprise IT operator building practical AI systems.</strong><br>
  Multi-AI workflows · Agent governance · Durable memory
</p>

<p align="center">
  <a href="https://ai-sister.com"><strong>Visit Ai-Sister Web ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://teddashh.github.io/"><strong>All 23 project pages →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://teddashh.github.io/experience/"><strong>Experience →</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:ted@ted-h.com"><strong>Email ↗</strong></a>
</p>

<table width="100%">
  <tr>
    <td width="33%" align="center">
      <strong>20 years</strong><br><sub>Enterprise IT</sub>
    </td>
    <td width="33%" align="center">
      <strong>23 projects</strong><br><sub>Bilingual project pages</sub>
    </td>
    <td width="33%" align="center">
      <strong>4 AI systems</strong><br><sub>Claude · GPT · Gemini · Grok</sub>
    </td>
  </tr>
</table>

---

## Selected work.

Six projects to read first, all built in 2026.

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Control-AI-Chat/">Control AI Chat</a></strong><br>
      <sub>AI governance</sub>
    </td>
    <td width="68%" valign="top">
      Self-hosted AI chat for an organization. Groups decide who can use which model. Every prompt and reply passes a deterministic check, budget is reserved before each request and settled after it, and each tenant's audit log is a hash chain with its own verifier. There is an online demo that needs no sign-in.<br><br>
      <code>TypeScript</code> <code>Hono</code> <code>React</code> <code>SQLite</code> <code>Docker</code><br><br>
      <a href="https://ted-h-com.github.io/Control-AI-Chat/">Project page →</a> · <a href="https://github.com/TED-H-com/Control-AI-Chat">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Intune/">AI-Intune</a></strong><br>
      <sub>Machine control</sub>
    </td>
    <td width="68%" valign="top">
      A control plane for the machines that run AI coding agents: one Hub, and an Agent on each machine. Changes go to a Canary ring first and then to Stable. A machine's own report of success is not enough; a verifier on another host has to confirm the change before it counts as done. Linux is the production path. The macOS and Windows Agents are installed and checked on CI runners for every pull request, but have not yet been accepted on real hardware.<br><br>
      <code>Go</code> <code>SQLite</code> <code>Docker</code> <code>Linux</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Intune/">Project page →</a> · <a href="https://github.com/TED-H-com/AI-Intune">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/ai-security-scanner/">ai-security-scanner</a></strong><br>
      <sub>Security checks</sub>
    </td>
    <td width="68%" valign="top">
      A desktop application that runs 25 open-source scanners in containers pinned by digest and merges their output into one report. What was checked is recorded separately from what was found, so an empty report can't pass for a complete one. A scan that touches an external system needs a grant that names the targets and expires.<br><br>
      <code>Rust</code> <code>Tauri</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/ai-security-scanner/">Project page →</a> · <a href="https://github.com/TED-H-com/ai-security-scanner">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-chat-desktop/">Multi-AI Chat Desktop</a></strong><br>
      <sub>Multi-AI workflow</sub>
    </td>
    <td width="68%" valign="top">
      Puts ChatGPT, Claude, Gemini and Grok in one desktop workspace through your own signed-in sessions, with no API keys. By December 2026 it had 170+ stars, 38 forks and 28 merged pull requests from outside contributors. Features are frozen at v1.9.11; I keep it compatible.<br><br>
      <code>Tauri 2</code> <code>React</code> <code>TypeScript</code> <code>Rust</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat-desktop/">Project page →</a> · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Sister/en/">AI-Sister</a></strong><br>
      <sub>Local memory</sub>
    </td>
    <td width="68%" valign="top">
      A desktop memory companion. It records on-screen text on the user's own machine, searches it locally and answers with a citation for each sentence; if any sentence cites a source that was not retrieved, the whole answer is rejected. Alpha, with Windows and Ubuntu X11 builds.<br><br>
      <code>Rust</code> <code>Tauri</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Sister/en/">Project page →</a> · <a href="https://github.com/TED-H-com/AI-Sister">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://freetwai.com/">Freedom Platform</a></strong><br>
      <sub>Community platform</sub>
    </td>
    <td width="68%" valign="top">
      The platform behind the FreeTWAI (自由工坊) community site: member registration, guilds and skill books, squads, and an API for members' own AI agents that denies whatever is not on an allowlist. I am its primary author and accountable maintainer. By December 2026 I had written about half of its 960+ merged pull requests and reviewed 110 of the ones written by others. About ten other members wrote the rest.<br><br>
      <code>TypeScript</code> <code>Hono</code> <code>PostgreSQL</code> <code>React</code><br><br>
      <a href="https://freetwai.com/">Live site ↗</a> · <a href="https://github.com/FreeTWAI/freedom-platform">Source ↗</a>
    </td>
  </tr>
</table>

---

## Where the method comes from.

<p align="center">
  <picture>
    <source media="(max-width: 1199px)" srcset="./assets/profile-throughline-stacked-en.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-throughline-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-throughline-light-en.svg">
    <img src="./assets/profile-throughline-light-en.svg" alt="Diagram: an LPMud game server leads to long-running agents. Running company systems leads to agents on an ERP, Control AI Chat, AI-Intune and ai-security-scanner.">
  </picture>
</p>

Each arrow runs from earlier work to the place where the same method is used in 2026. The last three points are not drawn.

* In college I was a wizard on an LPMud and later ran its server. That world keeps running on a heartbeat and checks permissions at runtime, and a long-running agent needs the same two things.
* A factory's records live in one ERP. I put the agents on an ERP as well, as employees with work orders.
* A company controls who can get into which system. Control AI Chat controls who can use which model, and how much they can spend.
* Company PCs are managed with Intune. For the machines that run AI coding agents I wrote AI-Intune.
* Security operations means reading the output of several tools every day. ai-security-scanner puts the results of 25 scanners into one report.
* Endpoint response went from alert-only to active, and the web application firewall from detection to prevention. Agent rules get the same treatment: what must be controlled is enforced by a hook.
* After the 2018 ransomware attack, ERP came back from off-site copies in about 48 hours. Agent tasks end with a handoff record, memory is kept locally in SQLite and Git, and event logs can be replayed.
* My 2010 capstone included a design for handing a question to a person when the program could not answer. Agents keep a human approval step: the work runs on its own, and a person reads the record before deciding what comes next.

---

## In production.

<p><img src="./assets/profile-section-production-en.svg" width="100%" alt="In production."></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <img alt="LIVE / MULTI-AI" src="https://img.shields.io/badge/LIVE%20%2F%20MULTI-AI-1A7F37?style=flat-square"><br><br>
      <strong><a href="https://ai-sister.com">Ai-Sister Web ↗</a></strong><br>
      <sub>One input. Four AI systems.</sub>
    </td>
    <td width="68%" valign="top">
      The production web app behind the original Ai-Sister service, orchestrating ChatGPT, Claude, Gemini, and Grok through parallel chat, structured debate, an eight-step coding loop, roundtables, and focused single-agent modes. It is distinct from the newer open-source AI-Sister desktop memory companion below.<br><br>
      <code>Hono</code> <code>React</code> <code>SQLite</code> <code>SSE</code> <code>Oracle Cloud ARM</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat/">See where it started →</a>
    </td>
  </tr>
</table>

---

## Public work.

<p><img src="./assets/profile-section-public-en.svg" width="100%" alt="Public work."></p>

<!-- projects:start -->
<!-- Generated from hub.json in TED-H-com/ted-h-com.github.io by kit/render_profile.py. -->

Browse 23 projects in English or Traditional Chinese. Each page lists the project’s status and source availability.

<p><img src="./assets/profile-group-ai-tools-en.svg" width="100%" alt="01 / AI tools"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-chat-desktop/">Multi-AI Chat Desktop</a></strong><br>
      <img alt="STABLE" src="https://img.shields.io/badge/STABLE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A desktop workspace for four signed-in AI services, with guided reviews, saved checkpoints and replay. Stable v1.9.11; features are frozen while compatibility is maintained.<br><br>
      <a href="https://github.com/TED-H-com/multi-ai-chat-desktop/stargazers"><img alt="Multi-AI Chat Desktop stars" src="https://img.shields.io/github/stars/TED-H-com/multi-ai-chat-desktop?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/multi-ai-chat-desktop/releases/latest"><img alt="Multi-AI Chat Desktop release" src="https://img.shields.io/github/v/release/TED-H-com/multi-ai-chat-desktop?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Tauri 2</code> <code>React</code> <code>TypeScript</code> <code>Rust</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat-desktop/">Project page ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop">Source ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop/releases/latest">Download ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Sister/en/">AI-Sister</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A desktop memory companion with local recording, OCR and answers linked to their sources. Alpha.174 offers Windows and Ubuntu X11 downloads; macOS delivery is still pending.<br><br>
      <a href="https://github.com/TED-H-com/AI-Sister/stargazers"><img alt="AI-Sister stars" src="https://img.shields.io/github/stars/TED-H-com/AI-Sister?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/AI-Sister/releases"><img alt="AI-Sister release" src="https://img.shields.io/github/v/release/TED-H-com/AI-Sister?include_prereleases&amp;style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Tauri 2</code> <code>Rust</code> <code>SQLite</code> <code>Local OCR</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Sister/en/">Project page ↗</a> · <a href="https://github.com/TED-H-com/AI-Sister">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-chat/">Multi-AI Chat</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A Chrome side panel for four AI services, with workflow recovery after a restart. GitHub has v0.5.4; the Chrome Web Store currently offers v0.3.0.<br><br>
      <a href="https://github.com/TED-H-com/multi-ai-chat/stargazers"><img alt="Multi-AI Chat stars" src="https://img.shields.io/github/stars/TED-H-com/multi-ai-chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/multi-ai-chat/releases/latest"><img alt="Multi-AI Chat release" src="https://img.shields.io/github/v/release/TED-H-com/multi-ai-chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Chrome MV3</code> <code>React</code> <code>TypeScript</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-chat/">Project page ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-chat">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/multi-ai-terminal/">Multi-AI Terminal</a></strong><br>
      <img alt="PAUSED" src="https://img.shields.io/badge/PAUSED-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A local workbench that runs staged multi-agent coding workflows on the headless runtimes of Claude Code, Codex, Grok, and Antigravity, with gates and a replayable evidence feed.<br><br>
      <a href="https://github.com/TED-H-com/multi-ai-terminal/stargazers"><img alt="Multi-AI Terminal stars" src="https://img.shields.io/github/stars/TED-H-com/multi-ai-terminal?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/multi-ai-terminal/releases/latest"><img alt="Multi-AI Terminal release" src="https://img.shields.io/github/v/release/TED-H-com/multi-ai-terminal?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>TypeScript</code> <code>React</code> <code>Node.js</code> <code>Tauri 2</code><br><br>
      <a href="https://ted-h-com.github.io/multi-ai-terminal/">Project page ↗</a> · <a href="https://github.com/TED-H-com/multi-ai-terminal">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/metamuse-cli/">MetaMuse CLI</a></strong><br>
      <img alt="EARLY STAGE" src="https://img.shields.io/badge/EARLY%20STAGE-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Keep comments, transcripts and cited drafts together on your computer. The 0.1.0a2 alpha supports local import, text search and exports.<br><br>
      <a href="https://github.com/TED-H-com/metamuse-cli/stargazers"><img alt="MetaMuse CLI stars" src="https://img.shields.io/github/stars/TED-H-com/metamuse-cli?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/metamuse-cli/releases"><img alt="MetaMuse CLI release" src="https://img.shields.io/github/v/release/TED-H-com/metamuse-cli?include_prereleases&amp;style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Python</code> <code>CLI</code> <code>MCP</code> <code>SQLite</code><br><br>
      <a href="https://ted-h-com.github.io/metamuse-cli/">Project page ↗</a> · <a href="https://github.com/TED-H-com/metamuse-cli">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Web_Comfyui/?lang=en">Web ComfyUI</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A local ComfyUI front end for image, video and voice workflows, queues and media collections. Try 107 prepared cases in the static demo; generation runs on your own installation.<br><br>
      <a href="https://github.com/TED-H-com/Web_Comfyui/stargazers"><img alt="Web ComfyUI stars" src="https://img.shields.io/github/stars/TED-H-com/Web_Comfyui?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/Web_Comfyui/releases/latest"><img alt="Web ComfyUI release" src="https://img.shields.io/github/v/release/TED-H-com/Web_Comfyui?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Python</code> <code>ComfyUI</code> <code>JavaScript</code><br><br>
      <a href="https://ted-h-com.github.io/Web_Comfyui/?lang=en">Project page ↗</a> · <a href="https://github.com/TED-H-com/Web_Comfyui">Source ↗</a> · <a href="https://ted-h-com.github.io/Web_Comfyui/demo/">Interactive demo ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/ai-brainstorming/">AI Brainstorming</a></strong><br>
      <img alt="PAUSED" src="https://img.shields.io/badge/PAUSED-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A small web app for idea review: pick 5, 12, or 16 rounds, leave, and come back to a Markdown report by link or email.<br><br>
      <a href="https://github.com/TED-H-com/ai-brainstorming/stargazers"><img alt="AI Brainstorming stars" src="https://img.shields.io/github/stars/TED-H-com/ai-brainstorming?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Hono</code> <code>React</code> <code>SQLite</code> <code>OpenRouter</code><br><br>
      <a href="https://ted-h-com.github.io/ai-brainstorming/">Project page ↗</a> · <a href="https://github.com/TED-H-com/ai-brainstorming">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/claude-idea-review-skill/">Claude Idea Review Skill</a></strong><br>
      <img alt="STABLE" src="https://img.shields.io/badge/STABLE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A Claude Code skill that puts an idea through a 5, 12, or 16-round review panel before you spend time building it.<br><br>
      <a href="https://github.com/TED-H-com/claude-idea-review-skill/stargazers"><img alt="Claude Idea Review Skill stars" src="https://img.shields.io/github/stars/TED-H-com/claude-idea-review-skill?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Claude Code skill</code> <code>Python</code><br><br>
      <a href="https://ted-h-com.github.io/claude-idea-review-skill/">Project page ↗</a> · <a href="https://github.com/TED-H-com/claude-idea-review-skill">Source ↗</a>
    </td>
  </tr>
</table>

<p><img src="./assets/profile-group-agents-en.svg" width="100%" alt="02 / Agent infrastructure"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/bat-agent-connector/">Better Agent Dashboard</a></strong><br>
      <img alt="EARLY STAGE" src="https://img.shields.io/badge/EARLY%20STAGE-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      An unofficial companion dashboard for Better Agent Terminal, on the web and the desktop. It links GitHub issues, agent tasks, review decisions and delivery records. Development preview v0.2.23; the demo uses synthetic data.<br><br>
      <a href="https://github.com/TED-H-com/bat-agent-connector/stargazers"><img alt="Better Agent Dashboard stars" src="https://img.shields.io/github/stars/TED-H-com/bat-agent-connector?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/bat-agent-connector/releases/latest"><img alt="Better Agent Dashboard release" src="https://img.shields.io/github/v/release/TED-H-com/bat-agent-connector?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Python</code> <code>Web</code> <code>Tauri</code> <code>MCP</code><br><br>
      <a href="https://ted-h-com.github.io/bat-agent-connector/">Project page ↗</a> · <a href="https://github.com/TED-H-com/bat-agent-connector">Source ↗</a> · <a href="https://ted-h-com.github.io/bat-agent-connector/demo/">Interactive demo ↗</a> · <a href="https://github.com/TED-H-com/bat-agent-connector/releases">Releases ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/openclaw-hermes-watcher/">openclaw-hermes-watcher</a></strong><br>
      <img alt="STABLE" src="https://img.shields.io/badge/STABLE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A guarded evolution layer for OpenClaw hosts: Hermes studies and proposes, a rule-based Bash watcher checks the write-protected policy baseline every minute, and high-risk changes are left to the operator.<br><br>
      <a href="https://github.com/TED-H-com/openclaw-hermes-watcher/stargazers"><img alt="openclaw-hermes-watcher stars" src="https://img.shields.io/github/stars/TED-H-com/openclaw-hermes-watcher?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/openclaw-hermes-watcher/releases/latest"><img alt="openclaw-hermes-watcher release" src="https://img.shields.io/github/v/release/TED-H-com/openclaw-hermes-watcher?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Bash</code> <code>systemd</code> <code>YAML</code><br><br>
      <a href="https://ted-h-com.github.io/openclaw-hermes-watcher/">Project page ↗</a> · <a href="https://github.com/TED-H-com/openclaw-hermes-watcher">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/TokenMonster/">TokenMonster</a></strong><br>
      <img alt="PAUSED" src="https://img.shields.io/badge/PAUSED-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Tracks Claude Code, Codex, Gemini CLI, and Grok Build token use on your own machine, with a live dashboard and companions that grow with real milestones.<br><br>
      <a href="https://github.com/TED-H-com/TokenMonster/stargazers"><img alt="TokenMonster stars" src="https://img.shields.io/github/stars/TED-H-com/TokenMonster?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/TokenMonster/releases"><img alt="TokenMonster release" src="https://img.shields.io/github/v/release/TED-H-com/TokenMonster?include_prereleases&amp;style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>TypeScript</code> <code>Electron</code> <code>Node.js</code> <code>SQLite</code><br><br>
      <a href="https://ted-h-com.github.io/TokenMonster/">Project page ↗</a> · <a href="https://github.com/TED-H-com/TokenMonster">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/clawd-lobster/">Clawd-Lobster</a></strong><br>
      <img alt="PAUSED" src="https://img.shields.io/badge/PAUSED-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      An experimental layer around the Claude Code CLI: a four-role spec squad (architect, reviewer, coder, tester), per-workspace memory and scheduled Git sync across machines. Not maintained.<br><br>
      <a href="https://github.com/TED-H-com/clawd-lobster/stargazers"><img alt="Clawd-Lobster stars" src="https://img.shields.io/github/stars/TED-H-com/clawd-lobster?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Python</code> <code>MCP</code> <code>SQLite</code> <code>Claude Code</code><br><br>
      <a href="https://ted-h-com.github.io/clawd-lobster/">Project page ↗</a> · <a href="https://github.com/TED-H-com/clawd-lobster">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/mcp-memory-server/">MCP Memory Server</a></strong><br>
      <img alt="PAUSED" src="https://img.shields.io/badge/PAUSED-465D76?style=flat-square">
    </td>
    <td width="68%" valign="top">
      An MCP server for long-term agent memory: decisions, resolved issues, open questions and knowledge, in one SQLite file per workspace. v0.1.0; not actively maintained since March 2026.<br><br>
      <a href="https://github.com/TED-H-com/mcp-memory-server/stargazers"><img alt="MCP Memory Server stars" src="https://img.shields.io/github/stars/TED-H-com/mcp-memory-server?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Python</code> <code>FastMCP</code> <code>SQLite</code><br><br>
      <a href="https://ted-h-com.github.io/mcp-memory-server/">Project page ↗</a> · <a href="https://github.com/TED-H-com/mcp-memory-server">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/bat-cowork/">bat-cowork</a></strong><br>
      <img alt="EARLY STAGE" src="https://img.shields.io/badge/EARLY%20STAGE-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A server-first cowork workstation: a Paseo-derived daemon with a Better Agent Terminal desktop client. Work in progress, not a release.<br><br>
      <a href="https://github.com/TED-H-com/bat-cowork/stargazers"><img alt="bat-cowork stars" src="https://img.shields.io/github/stars/TED-H-com/bat-cowork?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>TypeScript</code> <code>Node.js</code> <code>Tauri</code><br><br>
      <a href="https://ted-h-com.github.io/bat-cowork/">Project page ↗</a> · <a href="https://github.com/TED-H-com/bat-cowork">Source ↗</a>
    </td>
  </tr>
</table>

<p><img src="./assets/profile-group-security-en.svg" width="100%" alt="03 / Security and IT"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Control-AI-Chat/">Control AI Chat</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Self-hosted AI chat with model access by group, checks on every prompt and reply, budget reservations, a hash-chained audit log and retention controls. v1.0.4; bring your own provider credentials.<br><br>
      <a href="https://github.com/TED-H-com/Control-AI-Chat/stargazers"><img alt="Control AI Chat stars" src="https://img.shields.io/github/stars/TED-H-com/Control-AI-Chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/Control-AI-Chat/releases/latest"><img alt="Control AI Chat release" src="https://img.shields.io/github/v/release/TED-H-com/Control-AI-Chat?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>TypeScript</code> <code>Hono</code> <code>React</code> <code>SQLite</code> <code>Docker</code><br><br>
      <a href="https://ted-h-com.github.io/Control-AI-Chat/">Project page ↗</a> · <a href="https://github.com/TED-H-com/Control-AI-Chat">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/AI-Intune/">AI-Intune</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A control plane for AI machines: enroll hosts, deploy software profiles, verify jobs and keep evidence. Linux is deployed; macOS and Windows await hardware acceptance.<br><br>
      <a href="https://github.com/TED-H-com/AI-Intune/stargazers"><img alt="AI-Intune stars" src="https://img.shields.io/github/stars/TED-H-com/AI-Intune?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/AI-Intune/releases/latest"><img alt="AI-Intune release" src="https://img.shields.io/github/v/release/TED-H-com/AI-Intune?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Go</code> <code>Linux</code><br><br>
      <a href="https://ted-h-com.github.io/AI-Intune/">Project page ↗</a> · <a href="https://github.com/TED-H-com/AI-Intune">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/ai-security-scanner/">ai-security-scanner</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A desktop security workbench that runs 25 open-source scanners in pinned containers and combines their evidence into one report, with coverage shown separately from findings. v0.9.1; Windows, macOS and Linux installers are available.<br><br>
      <a href="https://github.com/TED-H-com/ai-security-scanner/stargazers"><img alt="ai-security-scanner stars" src="https://img.shields.io/github/stars/TED-H-com/ai-security-scanner?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/ai-security-scanner/releases/latest"><img alt="ai-security-scanner release" src="https://img.shields.io/github/v/release/TED-H-com/ai-security-scanner?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Rust</code> <code>Tauri</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/ai-security-scanner/">Project page ↗</a> · <a href="https://github.com/TED-H-com/ai-security-scanner">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/Freedom-VPN/en/">Freedom VPN</a></strong><br>
      <img alt="EARLY STAGE" src="https://img.shields.io/badge/EARLY%20STAGE-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A platform for running a membership-based VPN on your own hosts: self-hosted NetBird coordinates connections, and Freedom VPN manages subscriptions, devices, usage and Ubuntu exit nodes. v1.0.1 is published for self-hosting; there is no hosted Freedom VPN service.<br><br>
      <a href="https://github.com/TED-H-com/Freedom-VPN/stargazers"><img alt="Freedom VPN stars" src="https://img.shields.io/github/stars/TED-H-com/Freedom-VPN?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a> <a href="https://github.com/TED-H-com/Freedom-VPN/releases/latest"><img alt="Freedom VPN release" src="https://img.shields.io/github/v/release/TED-H-com/Freedom-VPN?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=release"></a><br><br>
      <code>Go</code> <code>NetBird</code> <code>PostgreSQL</code> <code>React</code><br><br>
      <a href="https://ted-h-com.github.io/Freedom-VPN/en/">Project page ↗</a> · <a href="https://github.com/TED-H-com/Freedom-VPN">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/idn-homograph-example/">IDN Homograph Demo</a></strong><br>
      <img alt="STABLE" src="https://img.shields.io/badge/STABLE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A one-page bilingual awareness demo that shows how a look-alike Unicode domain can pass for the real one.<br><br>
      <a href="https://github.com/TED-H-com/idn-homograph-example/stargazers"><img alt="IDN Homograph Demo stars" src="https://img.shields.io/github/stars/TED-H-com/idn-homograph-example?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>HTML</code> <code>CSS</code> <code>JavaScript</code><br><br>
      <a href="https://ted-h-com.github.io/idn-homograph-example/">Project page ↗</a> · <a href="https://github.com/TED-H-com/idn-homograph-example">Source ↗</a> · <a href="https://project-9ogsa.vercel.app">Live demo ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://teddashh.github.io/Line-Shop/">Line-Shop</a></strong><br>
      <img alt="ACTIVE" src="https://img.shields.io/badge/ACTIVE-1A7F37?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A self-hosted WooCommerce template for LINE group orders. Buyers confirm their items and delivery details. The shop can match payments and track fulfillment on the same order.<br><br>
      <code>Private source / 原始碼不公開</code><br><br>
      <code>WordPress</code> <code>WooCommerce</code> <code>LINE</code><br><br>
      <a href="https://teddashh.github.io/Line-Shop/">Project page ↗</a> · <a href="https://teddashh.github.io/Line-Shop/demo/">Read-only demo ↗</a>
    </td>
  </tr>
</table>

<p><img src="./assets/profile-group-small-en.svg" width="100%" alt="04 / Small things and notes"></p>

<table width="100%">
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/reset-therapy/">Reset Therapy</a></strong><br>
      <img alt="TOY" src="https://img.shields.io/badge/TOY-B22234?style=flat-square">
    </td>
    <td width="68%" valign="top">
      A bilingual anti-burnout toy: watch four fake AI quota panels burn down, then let golden dragons reset them.<br><br>
      <a href="https://github.com/TED-H-com/reset-therapy/stargazers"><img alt="Reset Therapy stars" src="https://img.shields.io/github/stars/TED-H-com/reset-therapy?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>HTML</code> <code>JavaScript</code><br><br>
      <a href="https://ted-h-com.github.io/reset-therapy/">Project page ↗</a> · <a href="https://github.com/TED-H-com/reset-therapy">Source ↗</a> · <a href="https://ted-h-com.github.io/reset-therapy/play/">Play ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://ted-h-com.github.io/zhan-dou-tuo-luo/">AI Beyblade X Notes</a></strong><br>
      <img alt="NOTES" src="https://img.shields.io/badge/NOTES-0969DA?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Chinese-first notes on Beyblade X: why points, not spin time, decide a match, and how to build a 3v3 deck.<br><br>
      <a href="https://github.com/TED-H-com/zhan-dou-tuo-luo/stargazers"><img alt="AI Beyblade X Notes stars" src="https://img.shields.io/github/stars/TED-H-com/zhan-dou-tuo-luo?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>Markdown</code> <code>繁體中文</code><br><br>
      <a href="https://ted-h-com.github.io/zhan-dou-tuo-luo/">Project page ↗</a> · <a href="https://github.com/TED-H-com/zhan-dou-tuo-luo">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="32%" valign="top">
      <strong><a href="https://teddashh.github.io/freeworkshop-issue-assets/">freeworkshop-issue-assets</a></strong><br>
      <img alt="UTILITY" src="https://img.shields.io/badge/UTILITY-0A2342?style=flat-square">
    </td>
    <td width="68%" valign="top">
      Image storage for the GitHub issues that the 自由工坊 community bot files from Discord, because Discord attachment links expire.<br><br>
      <a href="https://github.com/teddashh/freeworkshop-issue-assets/stargazers"><img alt="freeworkshop-issue-assets stars" src="https://img.shields.io/github/stars/teddashh/freeworkshop-issue-assets?style=flat-square&amp;labelColor=0A2342&amp;color=0969DA&amp;label=stars"></a><br><br>
      <code>GitHub</code> <code>Discord bot</code><br><br>
      <a href="https://teddashh.github.io/freeworkshop-issue-assets/">Project page ↗</a> · <a href="https://github.com/teddashh/freeworkshop-issue-assets">Source ↗</a>
    </td>
  </tr>
</table>

<p align="right"><a href="https://teddashh.github.io/"><strong>All 23 project pages →</strong></a></p>
<!-- projects:end -->

---

## The past year.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-narrow-dark.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-medium-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-medium-light.svg">
    <img src="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-medium-light.svg" width="100%" alt="My GitHub activity over the past 12 months: totals, contributions by week, commits by hour in UTC, and top languages.">
  </picture>
</p>

<p align="center"><sub>Public data only, updated daily by <a href="https://github.com/TED-H-com/github-profile-summary-cards">my fork of github-profile-summary-cards</a>.</sub></p>

---

## How I build.

<table width="100%">
  <tr>
    <td width="10%" align="center"><code>01</code></td>
    <td width="90%"><strong>Operations first.</strong><br>Working for months in a real environment matters more than looking clever in a demo.</td>
  </tr>
  <tr>
    <td width="10%" align="center"><code>02</code></td>
    <td width="90%"><strong>Human authority.</strong><br>Agents can research and act within limits. Permissions and upgrade decisions stay explicit.</td>
  </tr>
  <tr>
    <td width="10%" align="center"><code>03</code></td>
    <td width="90%"><strong>Durable by default.</strong><br>State survives, work resumes, decisions stay inspectable, and failures leave evidence.</td>
  </tr>
</table>

## The stack.

**Product systems**

`TypeScript` · `React` · `Hono` · `Tauri` · `Rust` · `Go` · `Python` · `MCP` · `SQLite` · `PostgreSQL` · `Oracle` · `Bash`

**Enterprise operations**

`M365` · `Entra ID` · `Conditional Access` · `Intune` · `SIEM / MDR` · `EDR` · `SharePoint Online` · `Google Workspace` · `Salesforce` · `Dynamics NAV` · `MES / OEE` · `Domo` · `NIST CSF` · `ISO 27001`

## Now.

```text
current-focus/
├── orchestrate  Claude · GPT · Gemini · local models
├── govern       defined roles · human authority · honest scoring
└── operate      production systems · every day
```

<details>
<summary><strong>The longer story.</strong></summary>

**Taiwan, 1985-2008.** Studied computer science at National Central University, ran campus networks, co-built a MUD that is still operating after 20+ years, and managed the university's highest-traffic personal BBS board.

**United States, since 2008.** Earned a master's in computer information systems, then spent nearly two decades operating identity, endpoints, ERP, BI, CRM, and security programs inside real businesses.

*Manufacturing, 2010 to 2019.* I joined a wet-wipes manufacturer as its first dedicated IT hire and left as Director of IT & Organization Development. When three plants re-implemented their ERP I set the systems architecture, with lot traceability, MRP and general-ledger history back to 2007. More than 100 packaging and filling machines went onto an MES that produced OEE reports every day. The board reviewed about 100 KPIs each month, narrowed from 500+ candidates. In 2018 ransomware encrypted our servers and their local backups; we restored the ERP from off-site copies in about 48 hours and paid nothing.

*My own business, 2019 to 2021.* Joined the founding team of a wagyu beef importer, ran its day-to-day operations, and opened a direct-to-consumer shop in March 2020.

*Security, identity and Microsoft 365, since 2021.* At a petrochemical manufacturer I wrote a security gap analysis in my first months. Since then the infrastructure team, outside providers and I have put SIEM, a managed SOC and MDR, EDR, Intune, Conditional Access, web application firewall prevention, red-team testing and awareness training into daily operation. I planned the Office 365 mailbox migration with the team, recommended SharePoint Online in 2023 and started that migration in 2024.

**Now.** I apply that operator's perspective to AI products: not “what is the cleverest code?” but “what will people trust, adopt, recover, and keep running?”

In 2026 I went back to writing code, with AI coding agents this time, and I publish the tools as open source. The essays at ted-h.com record what failed along the way. One is about a group of agents that scored 51% once the scoring was honest and later reached 316 of 336 verified steps.

<a href="https://teddashh.github.io/experience/"><strong>Full experience →</strong></a>

</details>

---

<p align="center">
  <code>TAIWAN → UNITED STATES</code><br><br>
  <a href="https://ted-h.com">ted-h.com</a> · <a href="mailto:ted@ted-h.com">ted@ted-h.com</a>
</p>
