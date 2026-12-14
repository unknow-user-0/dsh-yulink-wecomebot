# dsh-yulink-wecomebot — 功能 README（中英对照）/ Feature README (Chinese–English)

> 版本 / Version: v0.2.5
> 依据 / Based on: README, CHANGELOG, `cordis.patch.yml`, `src/core/config.js`, tool definitions, panel code
> 只列功能与边界 / Lists capabilities and boundaries only.

---

## 1. 定位 / Overview

**中文**：把**企业微信智能机器人**接进 DeepSeek Harness（DSH）的插件。不是客服机器人：每个企微会话（一个私聊或一个群）对应一个独立的 DSH 会话，有自己的工作区、人格与四层记忆；群里要 @ 才答，私聊直接答。走长连接收消息，不需要公网 IP、备案或回调地址。

**English**: A plugin that connects a **WeCom intelligent bot** to DeepSeek Harness (DSH). It is not a customer-service bot: each WeCom conversation (one DM or one group) maps to its own DSH session with its own workspace, persona, and four-layer memory. In groups it answers only when @-mentioned; in DMs it answers directly. Messages arrive over a long-lived WebSocket connection — no public IP, ICP filing, or callback URL required.

**运行要求 / Requirements**

| 项目 Item | 要求 Requirement |
| --- | --- |
| DSH | 桌面版或 Web 版（依赖 `sessionController`，纯 CLI 宿主不可用）<br>Desktop or Web edition (requires `sessionController`; pure CLI hosts unsupported) |
| Node | ≥ 22.13 |
| 外部程序 External tools | 看视频必须装 `ffmpeg`；`yt-dlp` 只影响 B 站等站点；`sharp` 随插件安装（压图 / HEIC）<br>ffmpeg is required for video; yt-dlp only affects Bilibili etc.; sharp is installed with the plugin (image compression / HEIC) |
| 企微凭据 WeCom credentials | 智能机器人的 `bot_id`（aibotid）+ `secret`<br>The bot's `bot_id` (aibotid) and `secret` |

---

## 2. 会话、身份与权限 / Sessions, Identity & Permissions

| 身份档位 Tier | preset | 默认能力 Default capabilities |
| --- | --- | --- |
| 主人（第一个管理员）私聊<br>Owner (first admin) DM | `wecom-owner` | 人格 + DSH 完整文件工具 + web 工具 + 浏览器 + 视频 + 企微工具 + 长任务（jobs / schedule）<br>Persona + full DSH file tools + web tools + browser + video + WeCom tools + long-task tools (jobs / schedule) |
| 普通管理员私聊<br>Admin DM | `wecom-admin` | 人格 + 企微工具 + 视频 + 受限本机文件（目录护栏）；浏览器按档位开放；无 shell / 无完整 DSH 文件工具<br>Persona + WeCom tools + video + restricted local files (directory guard); browser per tier; no shell, no full DSH file tools |
| 群聊 / 其他人<br>Groups / everyone else | `wecom-social` | 只有企微社交工具、看视频、看抖音链接；**零本地能力**<br>Only WeCom social tools, video, Douyin links; **zero local capabilities** |

- **中文**：每个会话一个独立 DSH 会话，落在「企业微信 · AI」工作区（目录可改）。重启后会话身份存 `sessions.json`，在 DSH 侧栏点开旧会话仍可继续。
  **English**: Each conversation gets its own DSH session under the “企业微信 · AI” workspace (directory configurable). Session identities persist in `sessions.json` across restarts; reopening an old session from the DSH sidebar resumes it.
- **中文**：群聊里多发言人合并时身份取所有发言人的交集，且只认管理员原话。
  **English**: When multiple group speakers are merged into one turn, identity is the intersection of all speakers, and admin-gated actions only honor the admin's own words.
- **中文**：管理员天然算在白名单里，在群里也照常回答（档位仍是 social）。
  **English**: Administrators are implicitly whitelisted and are answered in groups too (still at the social tier).
- **中文**：**准入**：白名单（默认）或开放模式（谁私聊 / 拉群都能聊，可自动登记名单）；面板有「等着进来的」列表。
  **English**: **Access control**: allowlist (default) or open mode (anyone can DM or add the bot to groups; visitors can be auto-registered); the panel has a “waiting to join” list.
- **中文**：群消息必须 @ 才会收到；没 @ 的消息企微根本不推送。
  **English**: Group messages are received only when the bot is @-mentioned; WeCom does not push un-mentioned messages at all.

---

## 3. 聊天与消息处理 / Chat & Message Handling

- **连发合并 Burst merge**：中文：对方连发多条时先回预回复，等停顿后一起处理，只回复最后一条消息 ID。默认私聊停顿 2.5s / 最长 8s；群聊停顿 5s / 最长 15s；面板可调。
  English: When a user sends several messages in a row, the bot sends a placeholder first, waits for a pause, then processes them together and replies only to the last message ID. Defaults: DM pause 2.5s / max 8s; group pause 5s / max 15s; adjustable in the panel.
- **预回复 Placeholder**：中文：文字（默认 `emmm...`）和本地图片各自可开关，同时开启先发文字再发图；图片需配置 disk/mail/doc 任一 MCP 服务换 `media_id`；过大动图自动抽帧、保持原时长与播放速度；失败自动记诊断证据并在面板提示原因。
  English: Text (default `emmm...`) and a local image can each be toggled; with both on, text is sent first and then the image. Images need a `media_id` from the disk/mail/doc MCP service. Oversized animated images are frame-sampled while preserving duration and playback speed. Failures leave diagnostic evidence and the panel reports the cause.
- **机器人名字 Bot name**：中文：面板可填名牌；群里 @ 前缀自动学习；改名后旧名字记为别名（最多 5 条）。
  English: A display name can be set in the panel; names are also learned from @-mentions in groups; old names are kept as aliases (up to 5) after a rename.
- **手动换会话指令 Manual reset command**：中文：整条消息为 `/重开会话`、`/new`、`重开`、`新会话`、`reset`（句末标点也认），所有身份可用；正文里顺带提到不触发。
  English: The entire message being `/重开会话`, `/new`, `重开`, `新会话`, or `reset` (trailing punctuation allowed) starts a new session for any user; merely mentioning it in a sentence does not trigger.
- **私聊收文件 Inbound files**：中文：私聊可收图片、文件、视频；群聊只收视频，不收群文件。
  English: DMs accept images, files, and videos; groups accept only videos, not group files.
- **群聊历史补拉 Group backfill**：中文：被 @ 时用 MCP 把群从上次水位补到当前（最多 30 条 / 3000 字，写进本轮提示）；断线重连也补拉。
  English: On @-mention, MCP backfills group history from the last watermark to now (up to 30 messages / 3000 chars, injected into the current prompt); reconnects also trigger backfill.
- **主动转告 Proactive send**：中文：`wecom_send` 可发到他人/群，但对方必须先跟机器人说过话，否则企微推不进去。
  English: `wecom_send` can push to another person or group, but the recipient must have talked to the bot before; otherwise WeCom cannot deliver it.

---

## 4. 会话自愈与上下文 / Session Self-Healing & Context

- **会话自愈 Session self-healing（默认开 default on）**：中文：只认「上下文超限」「会话文件损坏」两类确定性故障，自动换新会话并把当前消息原样重放；同一会话 10 分钟内最多自动换 3 次。换过的这一轮回复前会说明「换了新会话，早先的细节可能记不全」。人格与长期记忆不丢，只丢对话历史。
  English: Only two deterministic failures trigger it — context overflow and corrupt session files. It starts a fresh session and replays the current message verbatim, up to 3 automatic renewals per conversation per 10 minutes. Before replying in a renewed turn, the bot notes that the session was renewed and early details may be lost. Persona and long-term memory survive; only conversation history is lost.
- **不触发自愈 Not healed**：中文：连接层异常、限流、工具超步数、模型拒答等。
  English: Transport errors, rate limits, tool step-limit hits, model refusals, etc.
- **上下文补齐 Context backfill**：中文：用「上次见到消息的时间」当水位，群 @ 与断线重连时补齐中间消息；首次见会话会种水位。
  English: The last-seen message time acts as a watermark; messages in between are backfilled on group @-mention and reconnects. A fresh conversation gets an initial watermark.
- **长任务档位 Long-task tier（仅主人私聊 owner DM only，默认开 default on）**：中文：`tool-jobs`（`job_list` / `job_output` / `job_kill`）和 `tool-schedule`（定时任务增删查改）；开关是 `tools.restrict`，不换 preset、不断上下文。
  English: `tool-jobs` (`job_list` / `job_output` / `job_kill`) and `tool-schedule` (create/list/view/edit schedule). The toggle uses `tools.restrict` — it does not switch presets or reset context.
- **工作区可迁移 Workspace migration**：中文：换目录即换工作区，老会话留在旧工作区。
  English: Changing the directory switches workspaces; old sessions remain in the old workspace.

---

## 5. 人格 / Persona

- **中文**：人格就是系统提示词前半段，通过 `{{wecom_persona}}` 注入，另有 `{{wecom_rules_owner/admin/social}}` 与 `{{wecom_context}}`。
  **English**: A persona is the first part of the system prompt, injected via `{{wecom_persona}}`; there are also `{{wecom_rules_owner/admin/social}}` and `{{wecom_context}}`.
- **中文**：面板可：选人格、新建（名字限字母数字下划线短横线）、在线编辑、另存为、删除；改完下一轮生效，无需重启。
  **English**: The panel lets you select, create (name limited to letters, digits, `_`, `-`), edit inline, save-as, and delete personas; changes apply from the next turn without restarting.
- **中文**：内置 `personas/default.md`。
  **English**: `personas/default.md` is built in.
- **中文**：人格走 `complete:true`，不叠加 DSH 编程助手身份与工具指南（工具仍挂载）。
  **English**: Personas use `complete: true`, replacing DSH's coding-assistant identity and tool guide (tools are still mounted).

---

## 6. 记忆系统 / Memory System

**中文**：四层分离，按 id 分文件存储：
**English**: Four separate layers, stored as per-id files:

| 层 Layer | 含义 Meaning | 召回范围 Recall scope |
| --- | --- | --- |
| person | 关于某个人<br>About a person | 只在和这个人对话时召回，跨群跨私聊<br>Only when talking to that person, across groups and DMs |
| scene | 某个群 / 私聊内的事<br>About one group / DM | 只在当前场景召回<br>Only in the current scene |
| skill | 共享做法（所有人）<br>Shared how-to (everyone) | 跨会话共享<br>Shared across conversations |
| public | 全公司通用事实<br>Global facts | 共享<br>Shared |

- **中文**：记忆类型与衰减：relation（永不衰减）、preference（180 天）、fact（60 天）、state（7 天）、ephemeral（按 `expires_hours`）；过时不删，只是不再召回。
  **English**: Memory types and decay: relation (never), preference (180 days), fact (60 days), state (7 days), ephemeral (per `expires_hours`). Expired items are not deleted, only no longer recalled.
- **中文**：隐私：person / scene 为硬隔离，跨场景引用会标注来源。
  **English**: Privacy: person / scene layers are hard-isolated; cross-scene references are labeled with their source.
- **工具 `wecom_memory` / Tool `wecom_memory`**：中文：`remember`（写）、`recall`（查）、`forget`（作废 id）、`skill`（查做法）、`learn`（手工记一条做法）。
  English: `remember` (write), `recall` (search), `forget` (retire an id), `skill` (look up methods), `learn` (manually record a method).
- **自动整理 Auto-distill**：中文：`autoDistill` 开；两种节奏：定时（每天若干时间点，本地时间，默认 16:00）或灵活（最后一条消息后静默 60s 触发，两次整理最小间隔 300s）；只提炼 person / scene / public；后台小任务可用单独配置的 `model`。
  English: `autoDistill` on. Two modes: scheduled (fixed local times daily, default 16:00) or flexible (triggered after 60s idle following the last message, with a 300s minimum gap). Only person / scene / public are distilled. A dedicated `model` can be configured for this background job.
- **做法（技能）不再从聊天自动提炼 Skills are no longer distilled automatically**：中文：只有用户明确说「把这条记成做法」才通过 `learn` 存一条；旧做法在面板「所学技能」里可查、可删，也能让机器人 `forget`。
  English: A skill is saved via `learn` only when the user explicitly asks to record it. Existing skills can be viewed and deleted in the “所学技能” panel card, or retired via `forget`.
- **面板 Panel**：中文：启用记忆开关、自动整理节奏、分层统计、搜索、逐条删；四张卡（记忆库 / 问答档案 / 所学技能 / 数据管理）默认收起、点标题展开。问答档案点「看全文」在原行下方展开。
  English: Memory toggle, auto-distill cadence, per-layer stats, search, per-item delete. The four cards (memory library / Q&A archive / learned skills / data management) are collapsed by default and expand on title click. In the Q&A archive, “看全文” expands inline beneath the row.

---

## 7. 工具能力 / Tools & Capabilities

### 7.1 企微工具 WeCom tools（11）

| 工具 Tool | 作用 Purpose | 限制 / 说明 Limits & notes |
| --- | --- | --- |
| `wecom_reply` | 回复当前会话<br>Reply to the current chat | markdown；单条 6000 字内，超长按段落分条发出；自动做会话 ID 换算<br>Markdown; 6000 chars per message, longer replies split by paragraph; automatic chat-ID conversion |
| `wecom_send` | 主动发到指定人/群<br>Proactively send to a person/group | `adminOnly`；对方必须先跟机器人说过话<br>Admin-only; recipient must have talked to the bot |
| `wecom_send_as_me` | 用管理员本人身份发消息<br>Send as the admin's own WeCom identity | 仅管理员私聊、必须管理员原话要求「用我的身份」；纯文本<br>Admin DM only and only on explicit request to send “as me”; plain text |
| `wecom_history` | 读当前会话本地消息记录<br>Read local message history of this chat | 永久；默认 20 条，最多 100 条<br>Permanent; default 20, max 100 |
| `wecom_group_history` | 查任意会话最近历史（MCP msg 服务）<br>Recent history of any chat (MCP msg service) | 仅 7 天；可看群聊未 @ 的消息；默认 60 分钟 / 40 条<br>Last 7 days only; includes un-mentioned group messages; default 60 min / 40 items |
| `wecom_memory` | 记忆读写与做法查询<br>Memory read/write and skill lookup | 见第 6 节<br>See §6 |
| `wecom_disk` | 微盘上传 / 搜索<br>WeDrive upload / search | 需 disk MCP；无删除；上传同样过本机文件护栏；≤768 KB<br>Needs disk MCP; no delete; upload obeys local-file guard; ≤768 KB |
| `wecom_mcp` | 企微原生能力通用入口<br>Generic entry to native WeCom capabilities | `list` / `call`，service 限定 8 个；写操作需先告知用户<br>`list` / `call` over 8 services; tell the user before write actions |
| `wecom_read_local` | 读允许目录内文件<br>Read a file in allowed roots | 文本返回内容、图片作为附件返回<br>Text returns content; images returned as attachments |
| `wecom_list_local` | 列允许目录一层<br>List one level of allowed roots | 不递归<br>Non-recursive |
| `wecom_send_local` | 把本机文件发到当前或指定会话<br>Send a local file to the current or another chat | 发给别人需先确认，第二次带 `confirm=true`；单文件 20 MB，图片 2 MB，视频 10 MB<br>Other recipients require confirmation, then `confirm=true`; 20 MB file / 2 MB image / 10 MB video |

### 7.2 企业微信原生能力（MCP，8 服务 / 110 工具）WeCom native capabilities (MCP, 8 services / 110 tools)

**中文**：地址 `https://qyapi.weixin.qq.com/mcp/v2/bot/<service>?apikey=<KEY>`，每个管理员填自己的一套；凭据存 DSH 凭据库，配置里只留副本。面板可「测一下」（真调只读接口）。
**English**: URL: `https://qyapi.weixin.qq.com/mcp/v2/bot/<service>?apikey=<KEY>`. Each admin fills in their own set; credentials live in the DSH credential store with a copy in config. The panel's “测一下” runs a real read-only call.

| service | 能力 Capabilities | 硬限制 Hard limits |
| --- | --- | --- |
| msg | 读群/私聊消息、发消息、发文件、下载媒体<br>Read group/DM messages, send messages/files, download media | 只能读最近 7 天<br>Read last 7 days only |
| doc | Word / 表格 / 智能表格 / 智能文档读写<br>Word / sheets / smart sheets / smart docs read-write | 无删除工具<br>No delete tool |
| todo | 待办增删改查完成<br>To-do CRUD and complete | `todo_get` 的 `items` 必填<br>`items` required for `todo_get` |
| schedule | 日程增删改查、多人空闲、会议室<br>Schedule CRUD, free/busy, rooms | 会议室多数组织不可用<br>Rooms unavailable in most orgs |
| meeting | 会议增删改查、转写<br>Meeting CRUD, transcripts | `attendees` 参数不生效<br>`attendees` ignored |
| disk | 微盘上传 / 搜索 / 重命名 / 新建文件夹<br>WeDrive upload/search/rename/new folder | 无删除；上传 ≤768 KB；机器人传的落共享空间<br>No delete; uploads ≤768 KB; files land in shared space |
| mail | 收发邮件、搜索<br>Send/receive/search mail | 无删除；只能查当前时刻前后 7 天<br>No delete; only ±7 days around now |
| contact | 关键词搜成员<br>Search members by keyword | 不支持全量罗列，关键词必填<br>No full listing; keyword required |

**中文**：发送通道：`message_aibot_send` 署名机器人（默认）；`message_send` 署名授权真人（需管理员明确要求）。
**English**: Send channels: `message_aibot_send` posts as the bot (default); `message_send` posts as the authorizing human (only on explicit admin request).

### 7.3 浏览器工具 Browser tools（9）

`browser_open`, `browser_goto`, `browser_read`, `browser_controls`, `browser_click`, `browser_type`, `browser_screenshot`, `browser_wait_response`, `browser_site`

- **中文**：CDP 驱动本机 Edge / Chrome 专用浏览器；首次用其他工具自动打开。
  **English**: Drives a dedicated local Edge / Chrome over CDP; opens automatically on first use of other tools.
- **中文**：能打开网页、读正文、列可点元素、按文字或选择器点击、填字、截图、等指定接口返回、按站点清单带登录态打开。
  **English**: Open pages, read text, list clickable elements, click by text or selector, type (including rich text), screenshot, wait for an API response, and open configured sites with login state.
- **中文**：权限三档：`off` / `admin`（默认：主人 + 普通管理员私聊）/ `all`（所有私聊）；**群聊永远不给**。
  **English**: Three tiers: `off` / `admin` (default: owner + admin DMs) / `all` (all DMs). **Never in groups.**

### 7.4 视频与抖音 Video & Douyin

- **中文**：接 `dsh-video-storyboard` 的 6 个工具（探测、分镜、缩放、找台词、字幕带、帮助），依赖其安装；面板显示版本与更新命令。
  **English**: Integrates the 6 tools of `dsh-video-storyboard` (probe, storyboard, zoom, locate, subtitle strips, help), installed as a dependency; the panel shows its version and update command.
- **中文**：抖音链接（完整链接 / `v.douyin.com` 短链 / 视频号串）自动换成插件自己浏览器取的本地 mp4，不需要 yt-dlp；B 站等站点交给 yt-dlp。
  **English**: Douyin links (full URL, `v.douyin.com` short URL, or a video ID) are resolved to a local mp4 via the plugin's own browser — no yt-dlp needed; Bilibili etc. go through yt-dlp.
- **中文**：`douyin_watch`：读标题、作者、数据、分类、文案与热评，只读，不下载视频文件；独立后台标签页，不占用户当前页面。
  **English**: `douyin_watch` reads title, author, stats, category, caption, and top comments. Read-only, no video download, runs in a separate background tab.
- **中文**：视频站登录（抖音 / B 站等）在面板「功能 → 视频浏览」管理。
  **English**: Video-site logins (Douyin / Bilibili etc.) are managed under “功能 → 视频浏览”.
- **中文**：ASR（依赖页）：一键安装 whisper.cpp + 四档模型，本机发现、试启动、可改地址/模型/语言/Key；看视频转写中途失败会自动重启语音服务再重试一次。
  **English**: ASR (Dependencies page): one-click install of whisper.cpp plus four model tiers, local discovery, test start, editable URL/model/language/key; a failed transcription during video analysis triggers one automatic ASR service restart and retry.

### 7.5 本机文件 Local Files

- **中文**：**谁能用**：`owner` / `ownerAdmin`（默认）/ `all`；群聊永远不行。
  **English**: **Who**: `owner` / `ownerAdmin` (default) / `all`; never groups.
- **中文**：**能碰哪儿**：`roots`（默认，仅目录表）/ `all`（整台电脑，二次确认）；主人私聊不受根目录限制。
  **English**: **Where**: `roots` (default, configured directories) / `all` (whole computer, double confirmation); owner DMs are exempt from root restrictions.
- **中文**：真正闸门在 `src/fs/local.js` 路径护栏：绝对路径、大小写、`sep` 边界、`..` 穿越、`realpath` 解符号链接二次校验。
  **English**: The real gate is the path guard in `src/fs/local.js`: absolute path resolution, case normalization, `sep` boundaries, `..` traversal blocking, and a second check after resolving symlinks via `realpath`.
- **中文**：目录表为空 = 除主人外谁也用不了。`wecom_disk` 上传同样过此护栏。
  **English**: An empty directory list means nobody but the owner can use local files. `wecom_disk` uploads pass the same guard.

### 7.6 收发文件 Receiving & Sending Files

- **中文**：**收**：私聊图片/文件/视频；上限默认图片 30 MB、文件视频 100 MB（`limits.inboundImageMB` / `limits.inboundFileMB`），超限直接回「太大了」。
  **English**: **Inbound**: images/files/videos in DMs; default limits 30 MB per image and 100 MB per file/video (`limits.inboundImageMB` / `limits.inboundFileMB`); oversized items are rejected with “太大了”.
- **中文**：**发**：优先长连接分片上传（512 KB/片），企微限额：文件 20 MB、视频 10 MB、图片 2 MB；长连接异常时退回 MCP（≤768 KB，base64 1 MiB 参数上限）；大图发不出去时用 sharp 压到 768 KB 内再走 MCP（回执带 `compressed`）；视频/语音压不动如实报错。
  **English**: **Outbound**: long-connection chunked upload first (512 KB chunks), with WeCom limits of 20 MB file / 10 MB video / 2 MB image. If the long connection fails, fall back to MCP (≤768 KB due to the 1 MiB base64 argument limit). Failed large images are compressed with sharp to ≤768 KB and retried via MCP (receipt marked `compressed`); video/audio cannot be compressed and fail honestly.
- **中文**：发给别的会话需确认，名字对不上或重名不猜，要 userid。
  **English**: Sending to another chat requires confirmation; ambiguous or duplicate names are not guessed — a userid is required.

---

## 8. 面板（6 个版块）Web Panel (6 sections)

| 版块 Section | 内容 Contents |
| --- | --- |
| 连接 Connection | 引导向导、运行状态、机器人凭据（bot_id / secret）、断开重连、会话映射、额度设置与今日用量（可清零）、最近发送错误<br>Setup wizard, runtime status, bot credentials (bot_id / secret), disconnect/reconnect, session mapping, quota settings & today's usage (resettable), last send error |
| 用户 Users | 管理员增删改、主人、长任务档位、每管理员 8 个 MCP 地址（可测）、人员映射、等着进来的（待加名单）、准入模式、白名单人/群、连发合并、当前工作区与迁移<br>Admin CRUD, owner, long-task tier, per-admin 8 MCP URLs (testable), people mapping, waiting-to-join list, access mode, allowlisted users/groups, burst merge, current workspace & migration |
| 自我 Self | 名牌、人格（选/新建/编辑/另存/删除）、记忆（开关/自动整理/记忆库/问答档案/所学技能）、数据管理<br>Bot name, persona (select/create/edit/save-as/delete), memory (toggle/auto-distill/library/Q&A archive/skills), data management |
| 功能 Features | 浏览器操作、本地文件（谁能用/能碰哪儿/目录表）、上下文补齐、会话自愈、预回复、会话工作区、视频站登录<br>Browser, local files (who/where/roots), context backfill, session self-healing, placeholder, session workspace, video-site logins |
| 依赖 Dependencies | ffmpeg / yt-dlp 实时状态（下载测速选源、手动连接、重新检测）、下载源管理、语音转文字（ASR）安装与配置、视频故事板版本<br>Live ffmpeg / yt-dlp status (download with speed tests, manual directory, re-check), download sources, ASR install & config, video-storyboard version |
| 日志 Logs | 实时日志（脱敏）、详细日志开关、一键排查「图片和文件发得出去吗」、发个文件试试、插件日志<br>Live logs (redacted), verbose-log toggle, one-click “can images and files be sent?” diagnostic, test file send, plugin log |

- **中文**：面板接口仅限本机：Host 必须回环、Origin 同源、写请求必须是 `application/json`。
  **English**: Panel APIs are loopback-only: Host must be a loopback address, Origin must be same-origin when present, and write requests must be `application/json`.
- **中文**：各版块合并过，内部按「改了哪些字段」计算「有改动」圆点。
  **English**: Sections were merged; the “modified” dot is computed from which config fields changed.

---

## 9. 数据管理与数据位置 Data Management & Locations

**中文**：「自我」页最底下的**数据管理**（原「清数据」），两档都要输入档位名称确认，不可撤销；执行前展示清单与体积，清完需重启插件。
**English**: **Data management** (formerly “清数据”) at the bottom of the Self page. Both tiers require typing the tier name to confirm and are irreversible; the panel shows the item/size manifest first, and the plugin must be restarted afterwards.

| 档 Tier | 清掉 Clears | 保留 Keeps |
| --- | --- | --- |
| 清对话数据<br>Clear chat data | 记忆、技能、聊天流水、进出记录、待加名单、用量统计、会话映射、补拉水位、会话 ID 换算表、媒体缓存<br>Memory, skills, chat logs, in/out records, pending list, usage stats, session mappings, backfill watermarks, chat-ID map, media cache | 配置、人格、凭据；`~/.dsh/asr.json`、`~/.dsh/tools`<br>Config, personas, credentials; `~/.dsh/asr.json`, `~/.dsh/tools` |
| 恢复出厂设置<br>Factory reset | 上面全部 + 配置、人格、浏览器登录态、视频站登录态、预回复图、插件日志、凭据库里的 secret 与 MCP 凭据<br>All of the above + config, personas, browser login state, video-site login state, placeholder image, plugin logs, secrets & MCP credentials in the credential store | `~/.dsh/asr.json`、`~/.dsh/tools`<br>`~/.dsh/asr.json`, `~/.dsh/tools` |

**数据位置 Data locations**：
- **中文**：配置与插件数据：`~/.dsh/plugins-data/wecom-bot/`（`config.json`、记忆 people/scenes 分文件、聊天流水与活动记录、`skills.json`、`sessions.json`、会话 ID 缓存、附件缓存等）
  **English**: Config & plugin data: `~/.dsh/plugins-data/wecom-bot/` (`config.json`, memory people/scenes files, chat logs & activity records, `skills.json`, `sessions.json`, chat-ID cache, media cache, etc.)
- **中文**：凭据：DSH 凭据库 `.credentials.yaml`（无凭据服务时退内存，面板会标「重启会丢」）
  **English**: Credentials: DSH credential store `.credentials.yaml` (falls back to memory without a credential service; the panel labels it “lost on restart”)
- **中文**：会话工作区：默认用户目录下 `WeComBot\chats`（可改）
  **English**: Session workspace: defaults to `<user home>\WeComBot\chats` (configurable)

---

## 10. 额度 Quotas

- **中文**：按 token 计，两层：全局每天（默认 5000 万）+ 每会话每天（默认 500 万）；单位可选百万/千万/亿，可关闭；管理员默认不限制；单会话可单独设额度（0 = 跟随全局）。
  **English**: Token-based, two levels: global per day (default 50M) + per conversation per day (default 5M). Unit selectable (million / ten-million / hundred-million) or off; admins unlimited by default; per-conversation overrides allowed (0 = follow global).
- **中文**：超限礼貌告知，当天不再处理。
  **English**: Over-limit users get a polite notice and no further processing that day.
- **中文**：每分钟每会话条数上限（默认 30，配置项 `quota.burstPerMinute`）。
  **English**: Per-conversation messages-per-minute cap (default 30, `quota.burstPerMinute`).

---

## 11. 安全边界（写死）Security Boundaries (hard-coded)

- **中文**：群聊 / 普通成员：无浏览器、无本机文件、无微盘、无画图。
  **English**: Groups / regular members: no browser, no local files, no WeDrive, no drawing.
- **中文**：企微会话 preset 不挂 shell 工具。
  **English**: WeCom session presets do not mount shell tools.
- **中文**：每个管理员只能用**自己**的 MCP 凭据；没配就是没配。
  **English**: Each admin can only use **their own** MCP credentials; unconfigured means unavailable.
- **中文**：浏览器三档；本地文件双档 + 路径护栏；发给别人先确认。
  **English**: Browser tiers; local-file access + scope with path guard; confirmation before sending to others.
- **中文**：入站附件有大小上限，先看 Content-Length 再逐块计数。
  **English**: Incoming attachments are size-capped: Content-Length first, then chunk-by-chunk counting.
- **中文**：日志对 apikey / secret / token / `sk-*` 脱敏；详细日志开关无需重启。
  **English**: Logs redact apikey / secret / token / `sk-*`; the verbose-log toggle needs no restart.
- **中文**：面板接口仅回环 + 同源 + JSON 写请求；公网暴露需自带鉴权反代。
  **English**: Panel APIs require loopback + same-origin + JSON writes; public exposure needs your own authenticated reverse proxy.

---

## 12. 依赖安装（面板内完成）Dependency Setup (in-panel)

- **ffmpeg**：中文：下载测速选源、分片取所需文件、校验后落盘 `~/.dsh/tools/`；也可手动放 `ffmpeg.exe` / 设 `DSH_FFMPEG_PATH`；新装需重启 DSH。
  English: Speed-tests mirrors, fetches only needed files in ranges, verifies and installs to `~/.dsh/tools/`; alternatively place `ffmpeg.exe` manually or set `DSH_FFMPEG_PATH`; restart DSH after installing.
- **yt-dlp**：中文：同上。
  English: Same as above.
- **ASR**：中文：一键装 whisper.cpp 与模型（四档按等待时间选）；支持本机发现、试启动、改服务地址/模型/语言/Key；本机 large-v3 首次加载约十几秒。
  English: One-click install of whisper.cpp and models (four tiers chosen by wait time); local discovery, test start, editable URL/model/language/key; loading large-v3 locally takes ~10+ seconds.
- **dsh-video-storyboard**：中文：显示是否安装、要求版本、可复制更新命令。
  English: Shows installed status, required version, and a copyable update command.
- **下载源 Download sources**：中文：可在面板修改（配置项 `deps.sources`），以防源失效。
  English: Editable in the panel (`deps.sources`) in case a mirror dies.

---

## 13. 已知限制 Known Limitations

- **中文**：企微自己不回任何消息，用户看到的都是插件发的。
  **English**: WeCom itself sends nothing; every message users see comes from the plugin.
- **中文**：发文件两条通道 `media_id` 不通用；微盘不是大文件出路（同样 ≤768 KB）。
  **English**: The two send channels' `media_id` values are not interchangeable; WeDrive is not an escape hatch for large files (also ≤768 KB).
- **中文**：回调没有 quote 字段，拿不到「引用哪条消息」；也没有拉群历史的长连接帧。
  **English**: Callbacks carry no quote field, so quoted messages can't be identified; there is no long-connection frame for fetching group history.
- **中文**：群未 @ 的消息不推送，群水位只能停在上次被 @ 时刻；私聊收到即更新。
  **English**: Un-mentioned group messages aren't pushed; the group watermark only advances on @-mentions. DMs update on receipt.
- **中文**：主动推送只对已跟机器人说过话的会话有效。
  **English**: Proactive pushes only reach conversations that have talked to the bot.
- **中文**：微盘与文档无删除接口。
  **English**: WeDrive and docs have no delete APIs.
- **中文**：语音转文字依赖两个进程（适配层 + whisper），服务「起来了」要看启动日志与真实上游。
  **English**: ASR runs as two processes (adapter + whisper); “service up” is verified via the startup log and the real upstream.
- **中文**：部分企业单聊会话 ID 不是 userid：仅在报 `40073` 时经 contact MCP 自动换算；未配 contact 时图片/文件发不出去（文字不受影响）。
  **English**: In some orgs a DM chat ID differs from the userid; it is mapped via contact MCP only on a `40073` error. Without contact, images/files can't be sent (text still works).
- **中文**：同一企微机器人只允许一个长连接，和 `dsh-im-union` 同时开着会互踢；被踢后不自动重连。
  **English**: A WeCom bot allows only one long connection; running alongside `dsh-im-union` causes mutual kicking, and the plugin doesn't auto-reconnect after being kicked.
- **中文**：没有桌面控制（robotjs/nut.js）与 shell。
  **English**: No desktop control (robotjs/nut.js) and no shell.

---

## 14. 速查 Quick Reference

- **指令 Commands**：`/重开会话`, `/new`, `重开`, `新会话`, `reset`（整条消息匹配 / whole-message match）
- **主要工具 Tools**：中文：企微 11 个（含本机文件 3 个）+ 浏览器 9 个 + 视频 6 个（接 `dsh-video-storyboard`）+ 抖音 1 个，共 27 个。
  **English**: 11 WeCom tools (including 3 local-file tools) + 9 browser tools + 6 video tools (from `dsh-video-storyboard`) + 1 Douyin tool = 27.
- **常用配置键 Common config keys**：`accessMode`, `features.browser` (off/admin/all), `features.localFileAccess` (owner/ownerAdmin/all), `features.localFileScope` (roots/all), `features.autoRenewSession`, `localFileRoots`, `merge.*`, `quota.*`, `memory.mode` / `distillTimes` / `flexIdleSec` / `flexMinGapSec`, `limits.inboundImageMB` / `inboundFileMB`, `history.enabled`, `deps.sources`, `persona.current`, `model.*`
- **开发脚本 Dev scripts**：`dev/render-pages.mjs`（面板渲染测试 / panel render tests）, `dev/e2e.mjs`（假企微 + 假宿主端到端 / fake WeCom + fake host E2E）, `dev/renew-e2e.mjs`（会话自愈端到端 / session self-healing E2E）等。
