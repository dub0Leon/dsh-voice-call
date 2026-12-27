# DSH Voice Call · DSH 语音通话插件

> **English** · **中文（向下滚动 / [跳转中文](#中文)）**
>
> **A voice companion for every DeepSeek Harness session — the same Homie, now on the phone.**
> Speak naturally; it listens first, answers when needed, chats, reports real progress, and hands the complete task to your main Agent only when you are truly done.
>
> **⭐ If it feels like a real phone call, please give this project a Star! Share the official link with friends.**
>
> **给 DeepSeek Harness 的每个会话，配一位“同一个 Homie”的电话搭档。** 开口说，它先听你说完；需要回应才回应；真正要干活的事，整成一份完整任务再交回主 Agent。
> **⭐ 如果它让你觉得“像在打电话”，欢迎给本项目点一个 Star；也欢迎把官方链接推荐给朋友。**

**Version / 版本**：`v0.3.3` (2026-12-27) · **Platform**：DSH Desktop（Windows / Electron）`0.3.0-rc.5` · **License**：[Freeware License（免费闭源软件许可协议）](./LICENSE)

**This repository publishes documentation and the official original package only — no source code is published.** / **本仓库只发布文档与官方原版安装包，不公开源代码。**

**Official download / 官方下载**：[dsh-voice-call-0.3.3.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.3.3.zip) · **SHA256**：[dsh-voice-call-0.3.3.zip.sha256](./dsh-voice-call-0.3.3.zip.sha256) · **Docs**：[INSTALL.md](./INSTALL.md) · [AGENT-SETUP.md](./AGENT-SETUP.md) · [VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md) · **Changelog**：[CHANGELOG.md](./CHANGELOG.md)

**What's new in v0.3.3 / 本次更新**：two-stage barge-in with voice evidence (volume only starts a candidate; duck & resume the same playback), foreground/background behave the same, optional Focus mode, Esc no longer interrupts; v0.3.2 features (listen-first drafts, complete-task handoff `RESOLVED`, strict authorization, text/voice sync, lower latency, optional fp32 ASR) remain — full log in **[CHANGELOG.md](./CHANGELOG.md)**. / 两阶段开口打断（音量只启候选，人声证据才停播；不确定先降压再恢复同一播报）、前后台一致、可选专注模式、取消 Esc 打断；并保留 v0.3.2 全部能力（先听后办、完整任务转交、严格授权、文字/语音同步、更低延迟、可选 fp32 识别）——完整日志见 **[CHANGELOG.md](./CHANGELOG.md)**。

---

## English

### What is DSH Voice Call?

**DSH Voice Call** is a free (closed-source freeware) desktop plugin for **DeepSeek Harness (DSH)** that turns any DSH conversation into a natural, hands-free voice call. Click **Voice Call** under the input box and a compact **230×65 px capsule** appears; your call companion **greets you first**. Then just talk.

It is not a robotic speech-to-text front end. It turns your main session into **a Homie on the phone**:

- **The same persona as your session** — the companion inherits your main session's effective persona (name, identity, role, tone, custom rules) and stays strictly **tool-free**: it only listens and speaks, never runs tools, never invents progress.
- **It listens first, then acts** — pause to think, say "uh-huh" or "and then…", and it can simply keep listening. You are not forced to get a reply to every filler word.
- **One complete task, not half a sentence** — while you describe a task, add details, correct yourself ("not A, but A2") or add a constraint, the companion keeps updating **one draft**. Only when you are done and clearly say "go ahead / 开始做吧" does it hand **one complete, self-contained task** (A2 + B + constraints + expected result) to your main Agent. The original words stay verbatim; the organised request is reference for resolving references, never a new instruction.
- **Safe by design for your real tasks** — interrupting with the Interrupt button, voice barge-in or hanging up only stops playback; **the main task keeps running** (Esc is no longer a shortcut). Stopping a task requires the dedicated **Terminate Task** button, an inline confirmation showing the target, and a Host check of the live call and the real task ID. Stale or repeated requests never cancel a new task.

### What's new in v0.3.3 (highlights)

- **Two-stage barge-in**: a louder sound only starts a candidate capture (pre-roll kept); the assistant is interrupted only after lightweight voice evidence (zero-crossing + pitch periodicity, 70–400 Hz, on the echo-cancelled mic signal) confirms real speech for about 0.25–0.28 s. Short clicks, typing, taps and white noise no longer cancel a reply.
- **Duck, then resume the same playback**: while a candidate is uncertain, playback is briefly lowered (about 45%); if it turns out to be noise, the volume is restored and the same reply continues from the same position — no replay, no restart, no lost sentence.
- **Foreground and background behave the same**: switching apps or windows does not pause playback and does not disable barge-in. A new optional **Focus mode** (off by default) can ignore voice barge-in while another window has focus; turn it on only if you want it.
- **Esc retired**: the Escape key no longer interrupts a call. Use the **Interrupt** button; hang-up and the Terminate Task button work as before. (Esc in another app never affected the call.)
- **Carried from v0.3.2**: listen-first drafts & readback confirmation, complete-task handoff (`RESOLVED`), strict authorization, natural conversation, text/voice sentence sync, lower latency, optional fp32 ASR.
- Full details, known limitations and checksums: **[CHANGELOG.md](./CHANGELOG.md)**.
### Key capabilities

- **Quiet during calls**: while a call/ring is active, non-call audio inside the DSH window is muted by a JS audio guard; the plugin's own voice is whitelisted; system/other apps are untouched.
- **Real progress, not guesses**: progress answers come from the Host's live snapshot (elapsed time, current tool/latest text/queue).
- **Bilingual**: replies follow what you actually say; English progress/pause/continue/stop/negation/ack/questions are understood; ASR uses `language=auto` (SenseVoice local supports auto/zh/en/yue/ja/ko).
- **Compact UI**: capsule (title, timer, mic, menu, hang-up); the menu expands only the transcript + a live mic-level bar; settings live in the gear joined to the Voice Call button (speed, barge-in toggle, pickup modes Headset/Speaker, interrupt, finish, Terminate Task, latency stats, text test).
- **Privacy**: metrics contain no conversation text by default (lengths/hashes/latencies/errors only); everything is local and paths are configurable.

### Requirements & Quick start (about 3 minutes)

You need: DSH Desktop (Windows; developed and verified on `0.3.0-rc.5`), with TTS and ASR already enabled in DSH. This plugin ships no models/keys and has no extra npm dependencies; Agent Teams is not required.

1. **Download** the official package: [dsh-voice-call-0.3.3.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.3.3.zip), and optionally verify its SHA256 (`add3dadfc90af7f934d467475df30b094d01f77f3db82218d2517544ca7409bf`).
2. **Extract** to `D:\DSH-XI\voice-call\` (recommended; default data paths live there — other directories: edit `cordis.patch.yml` and the `metricsFile` / `settingsFile` / `companionsFile` config as described in the docs).
3. **Install & enable** in DSH's plugin manager with the extracted directory as the local bundle target (`plugin_manager install_bundle`; a zip cannot be installed directly). Confirm `enabled: true` / `application: applied`, then refresh or restart DSH as prompted. Never reload the Host while a call is active.
4. **(Recommended) install the skill**: copy `skill\voice-call-ops\` into `%USERPROFILE%\.dsh\skills\voice-call-ops\`.
5. **Start a call**: open any session → click **Voice Call** below the input box → allow the microphone → the capsule appears and your companion greets you first → just talk.

More: [INSTALL.md](./INSTALL.md) (shortest install), [AGENT-SETUP.md](./AGENT-SETUP.md) (new device / new session onboarding, companion Agent, persona inheritance, model/language settings, troubleshooting), [VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md) (semantics, behaviour, limits).

### License — Freeware License (closed-source freeware)

[Freeware License](./LICENSE) v1.0, copyright © 2026 dub0Leon.

- ✅ Free to download, install and use; personal and enterprise daily use permitted.
- ✅ You may share the unmodified original package, repost the official download link, or recommend it to others.
- ❌ Without prior written authorization you may not republish modified versions, claim originality, resell for a fee, or bundle it into other commercial products.
- ❌ Decompiling, reverse engineering and extracting proprietary source code are prohibited.
- This is not an open-source license. This repository contains documentation and the official package only; no source code is published. Provided "AS IS", without warranty. The Chinese text of the license controls.

### Known limitations (honest notes)

- DSH Desktop (Windows / Electron) plugin; in-app overlay capsule only (no separate OS-level window). Verified on DSH `0.3.0-rc.5`; other versions may not work.
- Text/voice sync is **sentence-level** (the whole sentence is shown when its audio starts), not word-by-word karaoke; if a sentence's TTS fails it does not enter the live caption.
- Some mixed/complex situations (very indirect references, ambiguous authorization, an HTTP timeout where the backend actually accepted the draft commit) may require repeating or confirming once; check the task bar/progress for ground truth.
- DeepSeek TTS exposes text + voice only; emotion comes from wording, punctuation and pauses. DSH has no native pause: "pause" is resumable. Persona inheritance covers the main session's persona-prefix + persona-suffix only (no tools, AGENTS.md or other system sections by design).
- **Voice barge-in limits (honest)**: the mic only sees loudness and pitch periodicity, not who is speaking. Sustained speech, music or a steady harmonic tone from another app/device can still pass as voice evidence and interrupt; use Focus mode or turn off barge-in in such environments. Headset/speaker thresholds, echo path and duck loudness need real-device tuning; short mechanical noises are filtered in simulation.
- **Focus mode** relies on the window focus state (`document.hasFocus()`); behaviour may differ between browser/desktop environments. Default is off — foreground/background behaviour is the same.
- A personal free project provided "as is"; back up important data and verify critical results.

### ⭐ Star · Feedback · Share

- Star this repo ⭐ — it is the biggest encouragement.
- Issues / ideas: [Issues](https://github.com/dub0Leon/dsh-voice-call/issues) (do not paste private conversations, keys or tokens).
- Share the official link or the unmodified original package with friends (keep the official source and license notice).

---

## 中文

> 给 DeepSeek Harness 的每个会话，配一位“同一个 Homie”的电话搭档。开口说，它先听你说完；需要回应才回应；真正要干活的事，整成一份完整任务再交回主 Agent。
> ⭐ 如果它让你觉得“像在打电话”，欢迎给本项目点一个 Star；也欢迎把官方链接推荐给朋友。

**当前版本**：`v0.3.3`（2026-12-27）
**适用**：DSH Desktop（Windows / Electron）`0.3.0-rc.5`
**许可**：[Freeware License（免费闭源软件许可协议）](./LICENSE) — 免费下载/安装/使用；个人和企业日常可用；可分享原版安装包；不得未授权修改后再发布、冒充原创、收费转售、商业打包；禁止反编译/逆向/提取专有源代码。
**本仓库只发布文档与官方原版安装包，不公开源代码。**

## 📥 下载

- **官方原版安装包**：[dsh-voice-call-0.3.3.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.3.3.zip)（624,724 字节）
- **SHA256**：`add3dadfc90af7f934d467475df30b094d01f77f3db82218d2517544ca7409bf`（[校验文件](./dsh-voice-call-0.3.3.zip.sha256)）
- **更新日志**：[CHANGELOG.md](./CHANGELOG.md)（v0.3.3 完整改动、已知限制与校验值）
- **安装与部署**：[INSTALL.md](./INSTALL.md) · [AGENT-SETUP.md](./AGENT-SETUP.md)（新设备/新会话完整接入）
- **使用与运维手册**：[VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md)

分享请使用上面的**官方下载链接或原版安装包**，谢谢支持正版原版 ⭐

## 🆕 v0.3.3 更新了什么（摘要）

> 完整更新日志见 **[CHANGELOG.md](./CHANGELOG.md)**。

- **两阶段开口打断**：有声音只是启动“候选收音”（保留前置音频）；要经轻量人声判断（回声抑制后的麦克风信号上的过零率 + 70–400Hz 音高周期性 + 连续人声证据）确认约 0.25–0.28 秒，才正式停播。点击、敲键盘、碰撞、白噪等短促/非周期声不再取消当前回复。
- **不确定时短暂压低音量，再恢复同一播报**：候选期间播放音量暂降到约 45%；判定为噪声后恢复音量、同一轮从同一位置继续播——不重播、不重启、不丢句。
- **前后台一致**：切换程序/窗口默认不会暂停播报、不会关闭开口打断。新增可选**专注模式**（默认关）：开启后，其他窗口在前台时忽略语音打断；只作为你主动选择的模式，默认不影响边做别的事边通话。
- **取消 Esc 打断**：Esc 不再打断通话；请用「打断」按钮；挂断与「终止任务」按钮不变。其它软件里的 Esc 本来就不会影响通话。
- **延续 v0.3.2**：先听后办与复述确认、完整任务转交（RESOLVED）、严格授权、自然对话、文字/语音逐句同步、更低延迟、可选 fp32 本地识别。
- 同时包含 v0.3.2 的全部更新（见 [CHANGELOG.md](./CHANGELOG.md) 历史条目）。
## ✨ 这是什么？

DSH Voice Call 是一款给 DeepSeek Harness 桌面端用的拟真语音通话插件：在任意一个 DSH 会话里点一下「语音通话」，输入框上方就会弹出一颗小巧的语音胶囊，你的通话搭档会先开口向你问好；然后——你直接说话就行。

它不是“把语音转成文字再丢给一个机器人”的冷冰冰工具。它把你的主会话变成一个电话中的 Homie：

- **同一个 Homie，同一套人设**：通话搭档继承该会话当前生效的人设（名字、身份、角色、口吻、自定义要求），是“同一个人在电话这一侧”；严格零工具，只负责听和说。
- **先听完，再办事**：你说半句、停顿、补充、改口，它先听着并持续整理同一份任务草稿；不会因为出现任务关键词就抢着开工。
- **说清楚了才交给主 Agent**：明确授权后，把你的原话 + 整理好的完整任务一起交付；主 Agent 在后台执行，你随时可以插话、补充、问进度。
- **打断与挂断只停播报**：主任务继续在后台跑；只有设置里的「终止任务」按钮（二次确认 + 核对任务身份）才会真正停止任务。

## 🎯 适合什么场景？

| 场景 | 能怎么用 |
|---|---|
| 写代码 / 改项目 | 手在键盘上、眼睛在代码上：直接说“把刚才那个函数改短一点”“先修报错再改 UI”“你看下测试为什么挂了”；搭档整理完整后交给主 Agent，改完读给你听或报进度 |
| 长文写作 / 报告 / 方案 | 长任务跑到一半，用电话说“再正式一点”“压到三段”“把最后一段删了”；说完再补一句“好了，去做吧”，一次性交付所有要求 |
| 调研 / 查资料 / 看行情 | 边做事边问“进度怎样了”“到哪一步了”；进度答复来自 Host 现读的真实任务快照，不是瞎猜 |
| 手忙不过来的时刻 | 做饭、通勤、做实验、带娃——不需要空出双手点屏幕，说出来就行 |
| 解放眼睛 / 日常陪伴 | 累了就随便聊两句：轻松时陪你笑、累了先共情；不想打字也能把今天的对话讲给你听 |
| 中英混合 / 学英语 | 中文界面默认中文问候；你用英文说，它就自然地说英文；英文语音同样能被识别 |
| 企业团队日常 | 个人与企业在日常工作中均可免费使用；开会前问进度、写方案时口述修改，不改变现有 DSH 工作流 |
| 无障碍 / 不想看屏幕 | 通话胶囊只占 230×65px；展开只显示对话文字 + 实时麦克风电平条，一眼确认“我说话它有在收音” |

## 🧠 核心特性

- **像一个真的电话搭档**：主动打招呼；先听后说，允许安静；「嗯」「然后……」不一定接话；自然口语、随内容决定长短；中英跟随。
- **同一人设 + 零工具**：继承主会话 persona 前缀/后缀；不加载工具；不编造进度。
- **完整任务交付**：一个任务从被提起、补充、修正到最终授权，会整理成同一份完整请求；可转交约 2000 字完整问题；缺失/悬空先澄清。
- **待办草稿与确认门禁**：低风险草稿安静窗口自动提交（约 1.2 秒；你一开口就取消并继续听）；高风险/修改已有任务先复述确认；「先聊聊 / 还没说完 / 先不要动」保持草稿不启动。
- **任务安全**：打断按钮/语音插话/挂断只停播报，不取消任务（v0.3.3 起 Esc 不再打断）；「终止任务」独立按钮二次确认并核对任务身份；断线不取消。
- **更低延迟**：0.8 / 1.0 秒静音收句；推理档自适应；TTS 预热；整句缓冲保证音质。
- **文字语音同步**：逐句随语音出现；只显示已播出的内容；实时字幕不提前。
- **SenseVoice 本地识别**：默认可继续用 DSH 自带/本地 SenseVoice；想更准可改 fp32（可选，见 INSTALL）。
- **隐私**：指标默认不存对话正文；所有数据在本机，路径可配置。

## 🚀 快速开始（约 3 分钟）

**前置**：DSH Desktop（Windows，验证版本 `0.3.0-rc.5`），且已启用 TTS（文字转语音）与 ASR（语音输入 / speech-to-text）能力。插件不自带模型/Key，无额外 npm 依赖，不需要开启 Agent Teams。

1. **下载原版安装包**：[dsh-voice-call-0.3.3.zip](https://github.com/dub0Leon/dsh-voice-call/raw/main/dsh-voice-call-0.3.3.zip)，建议核对 SHA256（`add3dadfc90af7f934d467475df30b094d01f77f3db82218d2517544ca7409bf`）。
2. **解压**到 `D:\DSH-XI\voice-call\`（建议路径，与默认数据目录一致；换路径请按文档改 `cordis.patch.yml` 与 `metricsFile` / `settingsFile` / `companionsFile`）。
3. **安装并启用**：在 DSH 插件管理中用本地 bundle 安装该目录（`plugin_manager install_bundle`，不能直接装 zip；或用插件管理界面选择解压目录）→ 确认 `enabled: true` / `application: applied` → 按提示刷新或完整重启 DSH。通话进行中不要重载 Host（会断线）。
4. **（推荐）安装技能**：把包内 `skill\voice-call-ops\` 复制到 `%USERPROFILE%\.dsh\skills\voice-call-ops\`。之后新会话会自动发现它（含部署/设定/排错入口）。
5. **开始通话**：打开任意会话 → 输入框下方点「语音通话」→ 允许麦克风 → 顶部小胶囊出现，搭档主动问好 → 直接说话即可。

想调语速、换拾音方式、终止任务？点「语音通话」右侧的 ⚙ 通话设置。

更详细的安装步骤见 [INSTALL.md](./INSTALL.md)；新设备/新会话接管见 [AGENT-SETUP.md](./AGENT-SETUP.md)；完整行为说明见 [VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md)；本版更新见 [CHANGELOG.md](./CHANGELOG.md)。

## ⚠️ 已知限制（诚实说明）

- 本项目是 DSH Desktop（Windows / Electron）插件，独立系统小窗未做（当前为 DSH 应用内悬浮层）。
- 在 DSH `0.3.0-rc.5` 上开发验证；其他 DSH 版本可能不可用。
- 文字与语音为**逐句**同步（句首一次显示整句），不是逐字跟读；某句 TTS 失败时该句不会出现在实时字幕。被挂断、起播前被打断或 TTS 失败而未播出的文本不会进入对话记录（仍保留在本地诊断指标中）。
- 复杂/含糊的指代与授权仍可能再问你一次；个别极端时序（例如提交接口超时但后台已接收、失败提示恰好赶上你新开口）可能出现提示与后台状态短暂不一致，请以任务栏/进度为准。
- TTS 能力：当前 DeepSeek TTS 仅支持文本 + 音色（stella / tide），没有情感、SSML、语速参数；情绪靠用词/标点/停顿营造；播放端语速 0.85–1.5×。
- 暂停：DSH 无原生暂停；这里的“暂停”是可恢复暂停（取消当前轮 + 记住暂停；继续时以新指令接着做，不是原地续传）。
- 人设继承范围：只继承主会话 persona 前缀/后缀；AGENTS.md、工具、其它 system sections、历史不会带入搭档（零工具与隐私）。
- 独立浏览器 popup 窗口：设置入口只在主窗 dock 的连体齿轮；Electron 主路径正常。
- 搭档会话历史随使用自然增长；brief 等缓存为内存态（重启丢失）。
- SenseVoice fp32 为可选配置，安装包不含模型；首次加载更慢、占用内存更大，真实准确率提升因设备/口音/环境而异。
- **开口打断的边界（诚实说明）**：麦克风只能判断音量与音高周期性，不能识别“是谁在说”。其他软件/设备正在播放的**持续人声、音乐或稳定谐波**仍可能被当成人声证据而打断；这类场景可打开专注模式或关闭「允许开口打断」。耳机/外放阈值、回声路径与 duck 音量仍建议真机复核；短促机械噪声（点击、敲键、碰撞、白噪）已在仿真测试中过滤。
- **专注模式**依赖窗口焦点状态（`document.hasFocus()`），不同浏览器/桌面环境可能有差异；默认关闭——前后台行为一致。
- 本项目为个人维护的免费软件，按“现状”提供；可能存在未发现的 bug，重要数据请先备份并在关键任务中自行核对结果。

## 🤝 欢迎 Star · 反馈 · 分享

- ⭐ 点个 Star：这是对作者最大的鼓励，也能让更多 DSH 用户看到这个“把会话变成电话”的小实验。
- 问题 / 建议：欢迎在 [Issues](https://github.com/dub0Leon/dsh-voice-call/issues) 留言（请勿粘贴私人对话/密钥/Token）。
- 分享：欢迎转载本项目的官方链接、推荐给朋友，或分享未修改的原版安装包（请保留官方来源与许可协议）。
- 许可提醒：本项目为 [Freeware License（免费闭源软件许可协议）](./LICENSE)：免费下载/安装/使用；个人与企业日常可用；可分享原版安装包/官方链接；未经授权不得修改后重新发布、冒充原创、收费转售或打包进商业产品；禁止反编译、逆向工程及提取专有源代码。本仓库只发布文档与官方安装包，**不公开源代码**。

让每个 DSH 会话，都能随时接起电话。⭐ Star 一下，让更多人听见它。

---

**版本** `v0.3.3` · 2026-12-27 · 版权人 **dub0Leon** · 官方仓库：https://github.com/dub0Leon/dsh-voice-call

<details>
<summary>技术校验值（v0.3.3 安装包内的代码快照）</summary>

- 安装包：`dsh-voice-call-0.3.3.zip`（624,724 字节；SHA256 见同仓库 `dsh-voice-call-0.3.3.zip.sha256`）
- `index.js`：474,104 字节 / MD5 `B1C36C47C748C21941F913CD070D3C6A`
- `client.js`：458,238 字节 / MD5 `044E2840E7159643B2E989020304FE3D`
- `package.json`：version `0.3.3`
- 完整更新日志：[CHANGELOG.md](./CHANGELOG.md)

</details>
