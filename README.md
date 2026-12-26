# DSH Voice Call · DSH 语音通话插件

> **English** · **中文（向下滚动 / [跳转中文](#中文)）**
>
> **A voice companion for every DeepSeek Harness session — the same Homie, now on the phone.**
> Speak naturally; it listens, answers, chats, reports real progress, and hands the actual work back to your main Agent.
>
> **⭐ If it feels like a real phone call, please give this project a Star! Share the official link with friends.**
>
> **给 DeepSeek Harness 的每个会话，配一位“同一个 Homie”的电话搭档。** 开口说，它就听懂；它陪你聊、报进度；真正要干活的事，自动交回主 Agent 去做。
> **⭐ 如果它让你觉得“像在打电话”，欢迎给本项目点一个 Star；也欢迎把官方链接推荐给朋友。**

**Version / 版本**：`v0.2.0` (2026-12-26) · **Platform**：DSH Desktop（Windows / Electron）`0.3.0-rc.5` · **License**：[Freeware License（免费闭源软件许可协议）](./LICENSE)

**This repository publishes documentation and the official original package only — no source code is published.** / **本仓库只发布文档与官方原版安装包，不公开源代码。**

**Official download / 官方下载**：[dsh-voice-call-0.2.0.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.2.0.zip) · **Docs**：[INSTALL.md](./INSTALL.md) · [AGENT-SETUP.md](./AGENT-SETUP.md) · [VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md)

---

## English

### What is DSH Voice Call?

**DSH Voice Call** is a free (closed-source freeware) desktop plugin for **DeepSeek Harness (DSH)** that turns any DSH conversation into a natural, hands-free voice call. Click **Voice Call** under the input box and a compact **230×65 px capsule** appears; your call companion **greets you first**. Then just talk.

It is not a robotic speech-to-text front end. It turns your main session into **a Homie on the phone**:

- **The same persona as your session** — the call companion inherits your main session's effective persona (name, identity, role, tone, custom rules), so it feels like the same person speaking from the phone side — not a stranger or a generic support agent. The companion stays strictly **tool-free** and speaks only.
- **The ears and voice of the main Agent** — it listens, understands context, references, implications and imperfect speech recognition; it does not execute tools and never invents progress. When you ask for real work in plain speech ("make that report shorter", "optimize this", "do A first, then B"), you don't need to address the engineer or repeat yourself: the companion says a short, natural, context-aware line ("On it — I'll get that shortened, one sec.") and hands **your original words** to the main Agent. You just listen for the result.
- **Safe by design for your real tasks** — interrupting, pressing Esc, voice barge-in or hanging up only stops playback; **the main task keeps running**. Stopping the task requires the dedicated **Terminate Task** button, an inline second confirmation showing the target, and a Host check of the live call and the real task ID. Stale or repeated requests can never cancel a new task.

### Who is it for? / Use cases

| Scenario | How it helps |
|---|---|
| **Coding & refactoring** | Hands on the keyboard, eyes on the code: "shorten this function", "fix that error first, not the UI", "why is the test failing?" The companion acknowledges naturally and forwards your words to the main Agent; the result is spoken back to you. |
| **Long-form writing / reports / plans** | While a long task runs: "make it more formal", "cut it to three paragraphs", "delete the last section". Interject anytime or ask for progress. |
| **Research / information / market checks** | Ask "How's it going?" or "What are you working on?" Progress answers come from a live Host snapshot of the real task, never guessed. |
| **Hands-busy moments** | Cooking, commuting, running experiments, looking after kids — no need to free your hands or stare at a screen. |
| **Companionship / eyes-free** | Tired? Chat casually: it picks up on your mood, shares joy, empathizes when you're drained. For accessibility, the capsule is tiny and the expanded panel shows only the transcript plus a live mic-level meter. |
| **Bilingual / learning English** | The UI is Chinese by default but the companion follows your language: speak English and it answers in natural, idiomatic English (no stiff translationese); ASR auto-detects Chinese/English and more. |
| **Enterprise daily work** | Free for personal and enterprise daily use (internal projects, daily office work) under the Freeware License — no change to your existing DSH workflow. |
| **Checking real progress** | "How far along?" "Almost done?" The companion answers with elapsed time and what the task is actually doing right now, read live by the Host. |

### Highlights

- **Proactive greeting** when you open a call: natural Chinese by default, following your DSH UI/system language or your usage habits; English UI gets an English greeting. It never interrupts you if you start speaking first.
- **Natural, brief, emotional speech**: one or two short sentences whenever possible; light particles and empathy; no customer-service or broadcast tone; varied openers (not always starting with "um"); optional 0.85–1.5× playback speed.
- **Bilingual**: replies follow what you actually say; the Host recognises English progress/pause/continue/stop/negation/ack/questions; ASR uses `language=auto` (SenseVoice local supports auto/zh/en/yue/ja/ko).
- **ASR tolerance & context understanding**: homophones, fragments, repetitions, filler words and missing punctuation are interpreted by likely intent; references like "it / that / the thing from before / continue" are resolved using the call brief, the conversation and the current task state; if it is truly unclear, it asks one short clarifying question instead of acting.
- **A dedicated companion session per main session**: lazily created on first call/greeting (visible in the sidebar as "通话搭档 · <session name>"), reused, isolated between sessions, no Agent Teams needed, no subagent capacity consumed, no cross-talk. Zero-tool preset; lightweight model (`deepseek-account / deepseek-flash / low`; configurable).
- **Automatic hand-off**: the companion marks actionable requests; the Host verifies an active call and the real task ID, then forwards **your exact original words** to the main Agent (live steer if running; queue if idle/paused). A natural language-matched acknowledgement is spoken first; the model's paraphrase/confirmation is never sent as an instruction to the main Agent.
- **Task-state safety**: voice/typed interrupts and barge-in only stop local playback; Esc, interrupt button, hang-up, HTTP disconnect and SSE loss **never cancel a main task**. The separate **Terminate Task** button fetches `/task-state`, shows the target, asks for inline double confirmation and sends a single `/cancel {sessionId, taskId}`; the Host re-checks active SSE, real current turn and task ID. Old/wrong/repeated task IDs are rejected and never affect a new task.
- **Compact UI**: 230×65 px capsule with session title, timer, mic (slash icon when muted — no text), hamburger, arch-handset hang-up. The hamburger expands **only the conversation transcript plus a live 20-bar microphone input meter**; all settings live in the gear joined to the right of the **Voice Call** button (speed, barge-in toggle, pickup-mode toggles, interrupt/finish, Terminate Task, latency stats, text test input). The dock only shows `[Voice Call | ⚙ Call settings]`.
- **Pickup modes as independent toggles**: Headset / Speaker can both be on or both off; clear ✓ highlight; both on = conservative speaker threshold, both off = default headset. Mute state is shown only by the mic slash icon.
- **Quiet during calls**: while a call/ring is active, non-call audio inside the **DSH window** (e.g. the balance whale widget's "ding-dong") is muted by a JS audio guard; system, other apps, other windows/devices are untouched; restored on hang-up. This plugin's own voice is whitelisted.
- **Real progress, not guesses**: progress answers are grounded in the Host's live snapshot (elapsed time, current tool/latest text/queue). It never invents execution or progress.
- **Privacy**: metrics by default contain no conversation text (lengths/hashes/latencies/errors only); `companions.json` stores only main↔companion mapping; everything is local and paths are configurable.
- **Built on DSH native capabilities**: TTS via DSH `textToSpeech` (DeepSeek provider: `stella` female default / `tide` male; 24 kHz PCM); ASR via DSH `speechToText` (e.g. local SenseVoice); whole-sentence buffering to avoid audio glitches, 180 ms natural inter-sentence pauses.

### Requirements & Quick start (about 3 minutes)

**You need**: DSH Desktop (Windows; developed and verified on `0.3.0-rc.5`), with **TTS (Read aloud / text-to-speech)** and **ASR (speech-to-text / voice input)** already enabled in DSH. This plugin ships no models/keys and has no extra npm dependencies; Agent Teams is not required.

1. **Download** the official package: [dsh-voice-call-0.2.0.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.2.0.zip).
2. **Extract** to `D:\DSH-XI\voice-call\` (recommended; default data paths live there — if you use another directory, edit `cordis.patch.yml` and the `metricsFile` / `settingsFile` / `companionsFile` config as described in the docs).
3. **Install & enable** in DSH's plugin manager with the extracted directory as the local bundle target (`plugin_manager install_bundle`; it cannot install a zip directly). Confirm `enabled: true` / `application: applied`, then refresh or restart DSH as prompted. **Never reload the Host while a call is active.**
4. **(Recommended) install the skill**: copy `skill\voice-call-ops\` into `%USERPROFILE%\.dsh\skills\voice-call-ops\`. New sessions will automatically discover it and read the deployment/persona guides.
5. **Start a call**: open any session → click **Voice Call** below the input box → allow the microphone → the small capsule appears and your companion greets you first (Chinese by default, English for English UI) → just talk.
6. Need speed, pickup mode or task termination? Click the **⚙ Call settings** gear joined to the right of the Voice Call button.

**Full documentation (currently in Chinese, with clear step-by-step instructions):** [INSTALL.md](./INSTALL.md) for the shortest install; [AGENT-SETUP.md](./AGENT-SETUP.md) for new-device/new-session onboarding, **how the companion Agent is auto-created and configured**, persona inheritance, model/language settings, troubleshooting; [VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md) for complete semantics, endpoints and limits. The package also contains `docs/` (design, detail, future roadmap) and the `voice-call-ops` skill for new sessions.

### License — Freeware License (closed-source freeware)

[Freeware License（免费闭源软件许可协议）](./LICENSE) v1.0, copyright © 2026 dub0Leon.

- ✅ **Free** to download, install and use.
- ✅ **Personal and enterprise** use in daily work is permitted.
- ✅ You may **share the unmodified original package**, repost the **official download link**, or recommend it to others.
- ❌ Without prior written authorization you may **not** republish modified versions, claim originality, **resell for a fee**, or **bundle it into other commercial products**.
- ❌ To the fullest extent permitted by law, **decompiling, reverse engineering and extracting proprietary source code are prohibited**.
- This is **not** an open-source license. This repository contains documentation and the official package only; **no source code is published**. Provided "AS IS", without warranty; the copyright holder is not liable for damages. The Chinese text of the license controls.

### Known limitations

- DSH Desktop (Windows / Electron) plugin; no separate OS-level window (in-app overlay only). Internal DSH APIs are verified on `0.3.0-rc.5`; other DSH versions may not work.
- Current DeepSeek TTS exposes only text + voice (`stella` / `tide`): no emotion, SSML or rate parameter; emotional delivery comes from wording, punctuation and pauses. Playback speed 0.85–1.5× is handled by the client.
- DSH has no native pause: "pause" is a resumable pause (cancel the current turn + paused flag; "continue" starts a new turn with a continue prompt).
- Persona inheritance covers the main session's `persona-prefix` + `persona-suffix`; AGENTS.md, tools, other system sections and history are intentionally not inherited (tool-free + privacy).
- Standalone browser popup has no in-window settings entry (the Electron main path uses the dock gear joined to Voice Call).
- The companion's own session history grows with use; brief/paused/pending caches are in memory. Deeper memory, semantic-first intent routing and streaming first-sentence TTS are on the roadmap (`docs/P1-Step4-评审吸收与改动方案.md`).
- A personal free project provided "as is"; please back up important data and verify critical results.

### ⭐ Star · Feedback · Share

- **Star this repo** ⭐ — it is the biggest encouragement and helps more DSH users discover the "conversation as a phone call" experiment.
- **Issues / ideas** are welcome in English or Chinese: [Issues](https://github.com/dub0Leon/dsh-voice-call/issues) (do not paste private conversations, keys or tokens).
- **Share** the official link or the unmodified original package with friends (keep the official source and license notice).
- **License reminder**: [Freeware License（免费闭源软件许可协议）](./LICENSE) — free to use; share only the unmodified original package/official link; no unauthorised modified republication, resale or commercial bundling; no reverse engineering. Docs + official package only; no source code is published.

> **Let every DSH session pick up the phone. ⭐ Star it and help more people hear it.**
> **让每个 DSH 会话，都能随时接起电话。⭐ Star 一下，让更多人听见它。**

---

## 中文

> **给 DeepSeek Harness 的每个会话，配一位“同一个 Homie”的电话搭档。**
> 开口说，它就听懂；它替你听写、陪聊、报进度；真正要干活的事，自动交回主 Agent 去做。
>
> **⭐ 如果它让你觉得“像在打电话”，欢迎给本项目点一个 Star；也欢迎把官方链接推荐给朋友。**

**当前版本**：`v0.2.0`（2026-12-26）  
**适用**：DSH Desktop（Windows / Electron）`0.3.0-rc.5`  
**许可**：[Freeware License（免费闭源软件许可协议）](./LICENSE) — 免费下载/安装/使用；个人和企业日常可用；可分享原版安装包；不得未授权修改后再发布、冒充原创、收费转售、商业打包；禁止反编译/逆向/提取专有源代码。  
**本仓库只发布文档与官方原版安装包，不公开源代码。**

---

## 📥 下载

- **官方原版安装包**：[dsh-voice-call-0.2.0.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.2.0.zip)（约 260 KB）
- 安装与部署：[INSTALL.md](./INSTALL.md) · [AGENT-SETUP.md](./AGENT-SETUP.md)（新设备/新会话完整接入 + 对话 Agent 创建与设定）
- 完整使用与运维手册：[VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md)

> 分享请使用上面的**官方下载链接或原版安装包**，谢谢支持正版原版 ⭐

---

## ✨ 这是什么？

**DSH Voice Call** 是一款给 DeepSeek Harness 桌面端用的**拟真语音通话插件**：在任意一个 DSH 会话里点一下「语音通话」，输入框上方就会弹出一颗小巧的语音胶囊，你的通话搭档会**先开口向你问好**；然后——你直接说话就行。

它不是“把语音转成文字再丢给一个机器人”的冷冰冰工具。它把你的主会话变成一个**电话中的 Homie**：

- **同一个 Homie，同一套人设**：通话搭档继承该会话当前生效的人设（名字、身份、角色、口吻、自定义要求），是“同一个人在电话这一侧”——不是另找一个陌生客服；
- **它是主 Agent 的“感官器官”**：只负责听和说，不执行工具、不编造进度；但它听得懂上下文、指代、言外之意，也能容错语音识别里的错字和碎句；
- **真正干活的事自动交回主 Agent**：你在电话里自然地说“这个有点长”“那个再优化下”“先做 A 再做 B”——不用点名工程师、不用自己再说一遍——它会先说一句自然的过渡话（如「好，我去把它改短一点，稍等。」），然后把你**原话逐字**交给主 Agent 执行；你只需要接着听结果；
- **该收尾的时候也能收**：专门设计的「终止任务」独立按钮，二次确认并核对任务身份，只有它才会真正停止主任务。

---

## 🎯 适合什么场景？

| 场景 | 能怎么用 |
|---|---|
| **写代码 / 改项目** | 手在键盘上、眼睛在代码上：直接说“把这个函数改短一点”“先别改 UI，先修那个报错”“你看下测试为什么挂了”；搭档接话后原话转交主 Agent，改完它再读给你听（或在电话里报进度） |
| **长文写作 / 报告 / 方案** | 长任务跑到一半，用电话说“再正式一点”“压到三段”“把最后一段删了”；主 Agent 在后台继续改，你随时插话、随时问进度 |
| **调研 / 查资料 / 看行情** | 边做事边问“进度怎样了”“到哪一步了”；进度答复来自 Host 现读的真实任务快照，不是它瞎猜 |
| **手忙不过来的时刻** | 做饭、通勤路上、做实验、带娃——不需要空出双手点屏幕，说出来就行 |
| **解放眼睛 / 日常陪伴** | 累了就随便聊两句：它会听出你的情绪，轻松时陪你笑、累了先共情；不想打字也能把今天的对话讲给你听 |
| **中英混合 / 学英语** | 中文界面默认中文问候；你用英文说，它就自然地说英文（不是中式直译），你的英文语音同样能被识别（SenseVoice 自动识别中/英等） |
| **企业团队日常** | 个人与企业在日常工作中均可免费使用；开会前问进度、写方案时口述修改、边喝咖啡边审报告——不改变你现有 DSH 工作流 |
| **无障碍 / 不想看屏幕** | 通话胶囊只占 230×65px；展开只显示对话文字 + 实时麦克风电平条，一眼确认“我说话它有在收音” |

---

## 🧠 核心特性

### 🗣️ 像一个真的电话搭档
- **主动打招呼**：点击「语音通话」接通后，搭档先用自然口语向你问好（默认中文；跟随 DSH 界面/系统语言或你的使用习惯）。
- **自然口语、简洁有情绪**：尽量一两句、能短则短；带语气词与共情（不是客服腔、书面腔、播音腔）；每次开场随机换一种说法，不再总是「嗯」开头。
- **中英双语**：回复语言跟随你当前说的话；能听懂英文的进度/暂停/继续/停止/提问等控制；ASR 自动识别语言。
- **ASR 容错 & 上下文理解**：同音错字、口语碎句、重复、口头禅、缺标点，尽量按真实意图理解；结合通话简报、刚才的对话、当前任务状态消解“它 / 那个 / 刚才那个 / 继续”；听不准时先用一句短话确认，不胡乱执行。

### 🤝 和主会话是“同一个人”，不是另一个人
- **每个主会话自动拥有独立、轻量的通话搭档会话**：首次通话/问候时按需创建（侧栏可见「通话搭档 · <会话名>」），挂断后休眠复用；不用手动创建 Agent、不需要 Agent Teams、不占用主会话子任务；各主会话互相隔离，不串话。
- **继承主会话同一人设**：每次对话/问候前读取主会话当前生效的人设（persona 前缀/后缀，动态变量已求值），让搭档用同样的名字、身份、语气和规则说话，再叠加电话侧“只听听懂、简洁自然”的边界；主会话换人设，下一问即跟随。
- **严格零工具**：搭档会话不加载任何工具（不能读文件/跑命令/写代码），不会“越权代做”；只产生文本。
- **自动转交，不用你再说一遍**：听出真实请求/纠偏/安排 → 先说一句按当前事情临场生成的过渡话（英文问题说英文），Host 校验当前通话与真实任务 ID 后，把你的**原话逐字**交给主 Agent（主任务在跑→实时纠偏；空闲/暂停→排队）；不需要你点名“工程师”。
- **进度不编造**：问进度时，Host 每次现读主任务真实状态（是否在跑、已用时、当前工具/最新文字/排队情况）交给搭档，它只能用快照说话。

### 🛡️ 任务状态安全（认真对待你的主任务）
- **打断/Esc/语音插话只停播报，不取消任务**：你随时插话、按 Esc、点打断、甚至直接挂断——正在跑的主任务**继续在后台跑**；思考中也能插话：先暂存旧回复→听清你的新话才切，杂音/空识别不会吞掉回复。
- **独立「终止任务」按钮**：只在设置面板里；点击后先显示**目标**（任务标题·taskId）并**内联二次确认**；确认后才取消，而且 Host 会核验当前活跃通话 + 真实任务身份，只取消这一次、只取消指定任务；旧任务/过期请求/重复请求/任务已切换一律拒绝，**不会误伤新任务**。
- **断线也不取消**：客户端断开、网络抖动、SSE 断开都不会取消主任务（结果会通过回铃/待播报交付）。
- **回铃/待播报**：没有活跃通话时任务完成，下次接听先播报结果；来电以同款小胶囊展示，可接听或忽略。

### 🫧 界面：小而克制，只为电话服务
- **230×65px 药丸胶囊**（约 3.54:1）：标题=当前会话名、计时；三键：麦克风（静音时加斜线，**闭麦不显示任何文字**）/ 三横线 / 拱形听筒挂断；默认收起，不挡你的工作区；可拖拽并记忆位置。
- **点三横线 = 只看对话**：面板里只有「你 / 助手」的对话字幕（可自动贴底），**外加一条 20 根的实时麦克风输入电平条**——你一眼就能确认录音设备是否在正常收音；没有任何设置/参数干扰。
- **设置收进「语音通话」右侧的连体齿轮**：语速 0.85–1.5×、允许开口打断、**拾音方式**（耳机/外放两个独立开关：可双选、可双取消；选中带 ✓ 高亮；双选按更保守的外放门槛）、打断 (Esc)（旁边写着“只停播报，任务继续跑”）、说完了、终止任务、最近延迟/P50/P95/累计轮数、文字调试输入等。
- **只保留必要入口**：输入框下方只有 `[语音通话 | ⚙通话设置]`；通话中/挂断后都如此，整洁不添乱。

### 🔇 通话期间只压低“自己人”的提示音
- 通话/来电显示期间，自动静音 **DSH 本窗口里** 的非通话音（例如余额小鲸鱼的“叮咚”），你或它收到消息都不再“叮咚”打断对话；我们自己的语音、问候、回铃播报正常。
- **只作用于 DSH 当前窗口的 JS 层**：不动系统、其它软件、其它窗口/设备的声音；挂断即恢复；不改任何插件设置。

### ⚙️ 技术底座（由 DSH 原生能力驱动）
- **TTS**：DSH `textToSpeech`（DeepSeek provider；`stella` 女声默认 / `tide` 男声，24 kHz）；整句缓冲防爆音、句间自然停顿；播放端变速 0.85–1.5×。
- **ASR**：DSH `speechToText`（如 SenseVoice 本地，`language=auto` 自动识别中/英等）。
- **搭档模型**：`deepseek-account / deepseek-flash / reasoningEffort: low`（可在配置里调 `high` 等；轻量低延迟优先）。
- **隐私**：指标文件默认**不存对话正文**（只保留长度/哈希/延迟/错误码）；`companions.json` 只存主会话↔搭档映射；会话正文只存在 DSH 自己的会话记录里。所有数据保存在本机，可配置路径。

---

## 🚀 快速开始（约 3 分钟）

**前置**：DSH Desktop（Windows，开发验证版本 `0.3.0-rc.5`），且已启用 **TTS（Read aloud / 文字转语音）** 与 **ASR（语音输入 / speech-to-text）** 能力。插件不自带模型/Key，无需额外 npm 依赖，也不需要开启 Agent Teams。

1. **下载原版安装包**：[dsh-voice-call-0.2.0.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.2.0.zip)。
2. **解压**到 `D:\DSH-XI\voice-call\`（建议路径，与默认数据目录一致；换路径请按文档改 `cordis.patch.yml` 与 `metricsFile/settingsFile/companionsFile`）。
3. **安装并启用**：在 DSH 插件管理中用本地 bundle 安装该目录（或 `plugin_manager install_bundle`，target=解压出的目录）→ 确认 `enabled: true` / `application: applied` → 按 DSH 提示刷新或重启。**通话进行中不要重载 Host。**
4. **（推荐）安装技能**：把包内 `skill\voice-call-ops\` 复制到 `%USERPROFILE%\.dsh\skills\voice-call-ops\`。之后任何新会话都会自动发现并使用它（里面带着最新的部署/设定/排错指南入口）。
5. **开始通话**：打开任意会话 → 输入框下方点「语音通话」→ 允许麦克风 → 顶部小胶囊出现，搭档会**主动用中文（或随界面语言）向你问好** → 直接说话即可。
6. 想调语速、换拾音方式、终止任务？点「语音通话」右侧的 **⚙ 通话设置**。

> **新设备 / 新会话要「直接学习并部署」？** 读 [AGENT-SETUP.md](./AGENT-SETUP.md)：它写清了 **每个主会话如何自动创建对话搭档、如何通过主会话人设让搭档说同一个人的话、模型/超时/语言如何设定、如何自检和排错**；包内 `skill/voice-call-ops/SKILL.md` 也给新会话留好了上手清单。  
> 更详细的安装步骤见 [INSTALL.md](./INSTALL.md)。

**包内文档**：`AGENT-SETUP.md`（新设备/新会话接入 + 对话 Agent 创建与设定）、`INSTALL.md`、`VOICE-CALL-GUIDE.md`（完整语义、端点、限制）、`docs/DESIGN.md`、`docs/DETAIL.md`、`docs/P1-Step4-评审吸收与改动方案.md`、`skill/voice-call-ops/SKILL.md`。

---

## 📝 几个真实使用画面

> **画面一：改代码时随口说**
> 你（语音）：“这个函数有点啰嗦，帮我把重复的部分合并一下。”
> 搭档（约 1 秒后，先接话）：“好，我去把重复的合并一下，稍等呀。”
> —— Host 核验后把你的原话交给主 Agent；主 Agent 继续改代码，你在听筒里等它读完结果。
>
> **画面二：写报告时问进度**
> 你：“How's it going?”
> 搭档：“Still working on it — about 45 seconds in; I'll let you know when it's done.”
> —— 不打断主任务，只读取 Host 实时快照。
>
> **画面三：不想被打扰**
> 你按 Esc / 直接开口插话 / 直接挂断——播报停了，主任务还在后台继续；完成后会进回铃。
> 只有你打开设置 →「终止任务」→ 看清目标 →「确认终止」，任务才会停。
>
> **画面四：只想静静确认它有没有在听**
> 点胶囊中间三横线：只有你们的对话文字，和一条随你音量起伏的麦克风电平条——安静时趴下，你说话时跳动。

---

## ⚠️ 已知限制（诚实说明）

- 本项目是 **DSH Desktop（Windows / Electron）插件**，真独立 OS 系统小窗未做（受 Electron 限制，当前为 DSH 应用内悬浮层）。
- **DSH 内部 API 兼容性**：在 `0.3.0-rc.5` 上开发验证；其他 DSH 版本可能不可用。
- **TTS 能力**：当前 DeepSeek TTS 仅支持文本+音色（`stella` / `tide`），没有情感、SSML、语速参数；情绪靠用词/标点/停顿营造，不是真人级起伏；播放端语速 0.85–1.5×。
- **暂停**：DSH 无原生暂停；这里的“暂停”是可恢复暂停（取消当前轮+记住暂停；继续时以新指令接着做，不是原地续传）。
- **人设继承范围**：只继承主会话的 persona 前缀/后缀；AGENTS.md、工具、其它 system sections、历史不会带入搭档（这是为了保证零工具与隐私）。
- **独立浏览器 popup 窗口**：设置入口只在主窗 dock 的连体齿轮；Electron 主路径（同页浮窗）由它控制正常；独立 popup 场景暂没有窗口内设置入口。
- 搭档会话历史随使用自然增长；`brief` 等缓存/暂停/待确认是内存态（重启丢失）；仍未实现更彻底的上下文记忆体、语义优先意图路由、流式首句送 TTS（这些已在路线图，见 `docs/P1-Step4-评审吸收与改动方案.md`）。
- 本项目为个人维护的免费软件，按“现状”提供；可能存在未发现的 bug，生产/重要数据请先备份并在关键任务中自行核对结果。

---

## 🤝 欢迎 Star · 反馈 · 分享

- **⭐ 点个 Star**：这是对作者最大的鼓励，也能让更多 DSH 用户看到这个“把会话变成电话”的小实验。
- **问题 / 建议**：欢迎在 [Issues](https://github.com/dub0Leon/dsh-voice-call/issues) 留言（请勿粘贴私人对话/密钥/Token）。
- **分享**：欢迎转载本项目的**官方链接**、推荐给朋友，或分享**未修改的原版安装包**（请保留官方来源与许可协议）。
- **许可提醒**：本项目为 [Freeware License（免费闭源软件许可协议）](./LICENSE)：免费下载/安装/使用；个人与企业日常可用；可分享原版安装包/官方链接；未经授权不得修改后重新发布、冒充原创、收费转售或打包进商业产品；禁止反编译、逆向工程及提取专有源代码。本仓库只发布文档与官方安装包，**不公开源代码**。

> 让每个 DSH 会话，都能随时接起电话。⭐ **Star 一下，让更多人听见它。**

---

**版本** `v0.2.0` · 2026-12-26 · 版权人 **dub0Leon** · 官方仓库：https://github.com/dub0Leon/dsh-voice-call

<details>
<summary>技术校验值（v0.2.0 安装包内的代码快照）</summary>

- Host `index.js`：249,646 B · MD5 `171998C312B5C48DCC272EDB4EFC9A72`
- Client `client.js`：268,016 B · MD5 `C05492D2BCE64348F0D0536E44A4579B`
- 安装包：`dsh-voice-call-0.2.0.zip`（SHA256 见同仓库 `dsh-voice-call-0.2.0.zip.sha256`）
- 开发机回归：Host 128 项；Client 断言 split 111 / engine 335 / mic 72 / rate 56 / render 327 / barge 318 全过（测试脚本不在发布包中）。

</details>

