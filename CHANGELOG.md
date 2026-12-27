# 更新日志 · Changelog

本文件记录 DSH Voice Call（DSH 语音通话插件）对外发布的版本变更。

## v0.3.2 — 2026-12-27

> 当前版本。安装包：`dsh-voice-call-0.3.2.zip`（580,770 字节）。
> SHA256：`a9c2a560d0cda0c8a63e0c5197251014fd7a472c828e3360e302b567fb3bc5cd`（同仓库 `dsh-voice-call-0.3.2.zip.sha256`）。

这一版的核心目标：**让通话搭档真的先听你说完，再把完整的事交给主 Agent；说话自然、不抢话、不空播。** 同时修了开口打断、缺字、只出字不出声等实测问题。

### 1. 转交完整问题（不再把半句话交给主 Agent）
- 搭档在转交执行任务前，会先把「这个 / 那个 / 刚才 / 去看看」等指代补全成一段自包含的完整请求（要做什么、对象、范围/约束、期望结果），写进内部结构字段 `@@RESOLVED@@`。
- 交给主 Agent 的请求里：**用户原话逐字保留**；参考区第一行写明「搭档整理的完整问题」，其后才是当前任务、转交类型、相关已确认要求。
- 完整问题可长达约 2000 字，不会因为过短的字数上限丢掉条件；参考区预算放宽到约 3000 字，完整问题行不截断。
- 缺少完整问题、或只有「去看看 / 处理一下」这类悬空内容 → 搭档先向用户澄清，**不派发、不取消任务、不写状态**。
- 主 Agent 被明确告知：整理出的完整问题只用于帮助理解指代与省略，不是新增指令；与原话冲突时以原话为准。

### 2. 先听后办：允许安静、待办草稿、复述确认
- **允许安静听**：删除了「用户每说一句都必须回一句」的强制规则。用户停顿、思考、说「嗯」「好」「然后……」时，搭档可以保持安静继续听，不打断、不转交。
- **低风险新任务先成草稿**：用户提出一个新任务时，Host 先把它存成待办草稿并静默听你说完，**不立即交给主 Agent、不取消、不执行**；安静约 1.2 秒后才自动提交。期间用户再开口、补充或修改，自动提交计时会立即取消，新内容更新进同一份草稿。
- **多段讨论合成一份任务**：先提问题 A → 再说问题 B → 把 A 改成 A2 → 补充限制 → 最后说「好了，去做吧」；搭档会持续更新**同一份**完整任务，最后**一次性**交付：A2 + B + 限制 + 预期结果，不遗漏、不把「去做吧」当任务、不只发后半句。
- **高风险 / 修改已有任务先复述确认**：涉及删除、覆盖、发送、发布、提交、上传、支付、安装、卸载、清空、迁移、部署、重启等，或正在执行的纠偏（steer），搭档会先复述完整任务并问「对吗？说开始做吧」，**确认前绝不执行**。
- 「先聊聊 / 还没说完 / 先不要动 / 等一下 / 还有 / 然后 / 另外 / 补充」等 → 草稿自动提交会被取消并保持待定，**绝不自动开始**。
- 讨论、闲聊、分析方案、询问进度不会触发主 Agent；进度类回答只依据 Host 的真实任务快照。

### 3. 更严格的确认与授权边界
- 删除裸词快速确认：「对 / 可以 / 行 / 好 / 嗯 / OK」不再能授权执行。
- 只有绑定当前草稿、且是明确的开始指令（如「开始做吧 / 开始吧 / 去吧 / 执行吧 / 动手吧 / 确认执行 / 就这样开始 / 可以开始了」，英文如 “go ahead / start now / do it / confirmed”）才会提交。
- 疑问（「可以？」「行吗」「能不能…」）、假设（「如果…」）、引用（「他说…」）、否定/暂停（「先别」「不要」「还没说完」）、仍在补充（「还有…」）一律不当作授权。
- 即使模型给出高置信度或「确认草稿」标记，Host 仍会用文字规则再校验一遍；「开始前先确认预算」之类只是说到「开始」的句子不会被误判为执行授权。

### 4. 更自然的说话方式（Dot 评审意见落地）
- 删除强制「每句必回」「必须一两句」「固定承接模板」；改为：先听、再理解，需要回应才说；结论优先，长短随内容。
- 普通聊天可以自然有温度，工作回复具体、诚实；不再反复「好，我去问一下」「稍等」；真正派发成功后才说「开始处理」。
- 保留主会话人设继承、中英跟随、零工具、ASR 容错、安全门禁与固定控制回执（暂停/继续/终止）。
- 推理档自适应：简单闲聊、短确认、听候时用 `off`；复杂指代、多步任务、授权确认、草稿确认、纠偏、修订、长句、否定、假设、说话对象不明时用 `low`（未显式配置时，`off` 结果低置信/无效/缺完整问题会自动重试一次 `low`）。设置中的显式覆盖仍然优先。

### 5. 开口打断修复（耳机与外放都更跟手）
- 下调打断门槛、缩短连续确认帧与起播保护时间：说话时耳机约 0.019 / 3×底噪 / 4 帧 / 180ms 保护；外放约 0.03 / 4.5× / 5 帧 / 280ms 保护；思考阶段也有对应参数。真实说话在起播保护结束后约 0.2–0.3 秒内即可打断。
- 思考阶段插话后如果没听清（ASR 为空、太短、录音/识别失败），**不再恢复或续播旧回复**；旧回复按「被打断」结束，改说「没听清，再说一遍」并继续听你说。
- 不再因为连续几次空识别就自动关闭开口打断。
- 修正打断探测期间的状态错乱（按 Esc、超时不再丢采集；旧轮事件不会污染新轮）；修正半双工下在提示音播放期间误触发打断。
- 问候、错误提示、"没听清"、控制回执等固定本地提示在**音频尚未起播前**不会被语音打断，保证一定先播出来；开始播放后仍可正常开口打断。
- 插话只停播报，不取消、不干扰后台主任务；挂断/网络断线同样不会取消任务。

### 6. 文字与语音同步（只显示真正播出的内容）
- 实时字幕/对话文字现在**在对应句子的语音真正开始播放时才出现**，逐句跟随语音，不再整段提前 1–3 秒出现。
- 历史对话记录只包含**已经开始播放的句子**：被挂断、起播前被打断、或语音合成失败而未播出的文字不再出现在对话里（诊断数据仍保留在本地指标中）。修复了「文字落到对话框里但没有播语音」。

### 7. 延迟与稳定性
- 静音断句缩短：短句（说话约 ≤2.5 秒）约 0.8 秒收句，长句约 1.0 秒收句；「说完了」按钮仍立即结束。
- TTS 预热：接通后发一个极小的预热请求并立刻取消，不播放、不进入字幕和指标；可用 `ttsWarmup: false` 关闭。
- 提示词改为稳定前缀顺序（人设 → 协议与说话技能 → 简报 → 上下文 → 用户话）并按内容使用 `off / low` 推理档。
- 保留整句 TTS 缓冲，避免此前的爆音/噪点问题。
- 修复接通后第一句被吞的问题（回铃后不再强制重校准；尾音保护改为高门槛 + 预录候选，正常首句能完整进入识别）。
- 接通后首句被吞、开口打断、文字/语音同步、草稿与确认等场景均补充了自动化回归测试。

### 8. SenseVoice 本地 fp32（可选，安装包不自带模型）
- 安装包不包含模型文件；默认仍由 DSH 自行准备/使用本地 SenseVoice。
- 如果你觉得本地语音识别准确率不够，可在 DSH 的 `speech-to-text-sensevoice` 配置中把 `precision` 改为 `fp32`，并下载官方非量化 `model.onnx`（约 938 MB，见 [INSTALL.md](./INSTALL.md) 的「可选：提高本地识别准确率」）。
- 实测（合成语音）：fp32 加载约 2.35 秒、6 秒音频推理约 0.40–0.47 秒；int8 分别约 1.57 秒 / 0.30–0.32 秒。fp32 占用内存更大、首次加载更慢，真实准确率提升因设备与环境而异；保留 int8 文件即可随时改回 `int8` 回退。
- 修改配置后需要重启 DSH（或重载对应 provider）才生效。

### 9. 安装包变化
- 安装包共 19 个文件：插件代码、设置示例、图标、许可证、中英 README、安装/接入/原理/变更验收说明、协议指针、语言包与 `skill/voice-call-ops` 技能。
- 不包含：个人记忆、通话指标、设置、会话记录、音频文件、任何模型缓存。
- 包内文档：`README.md`、`INSTALL.md`、`AGENT-SETUP.md`、`VOICE-CALL-GUIDE.md`、`新设备接入教程-v0.3.2.md`、`DSH-Agent自安装教程-v0.3.2.md`、`工作原理-v0.3.2.md`、`v0.3.2-变更与验收说明.md`、`docs/`、`skill/`。本仓库首页只保留面向使用者的精简版 `README.md`、`INSTALL.md`、`AGENT-SETUP.md`、`VOICE-CALL-GUIDE.md` 与 `CHANGELOG.md`。

### 已知限制（v0.3.2）
- 仅支持 DSH Desktop（Windows / Electron），在 DSH `0.3.0-rc.5` 上开发与验证；无独立系统级窗口（应用内悬浮胶囊）。
- 文字与语音是**逐句**同步（一句开头显示整句），不是逐字跟读；若某句 TTS 失败，该句不会进入实时字幕。
- 混合场景 / 很复杂的指代、模糊授权、个别外部条件（如提交接口超时但后台其实已接收）仍可能需要你再说一次或确认；请以任务栏/进度为准。
- 拟真但不能完全替代人：TTS 没有情感/SSML/语速参数（情绪靠措辞与停顿）；DSH 的暂停是「可恢复暂停」；人设只继承主会话 persona 前缀/后缀。
- 本版本新增行为较多，若遇到异常欢迎带时间点与现象反馈（见 [README](./README.md) 的 Issues 入口）。

### 校验值
- 安装包：`dsh-voice-call-0.3.2.zip` — 580,770 字节
- SHA256：`a9c2a560d0cda0c8a63e0c5197251014fd7a472c828e3360e302b567fb3bc5cd`
- 包内代码：`index.js` 474,104 字节 / MD5 `B1C36C47C748C21941F913CD070D3C6A`；`client.js` 458,238 字节 / MD5 `044E2840E7159643B2E989020304FE3D`；`package.json` version `0.3.2`。

---

## v0.2.0 — 2026-12-26

- 首个公开发布版本：通话搭档继承主会话人设、主动问候、中英双语、语音转交主 Agent、打断不取消任务、独立「终止任务」按钮、230×65 胶囊 UI、通话期间只压低本窗口非通话音。
- 发布形式：文档 + 官方原版安装包 `dsh-voice-call-0.2.0.zip`（263,836 字节）+ SHA256；不含源代码仓库。

---

## English summary — v0.3.2 (2026-12-27)

A natural, listen-first phone companion update:

- **Complete task handoff**: the companion resolves references into a self-contained task before handing work to the main Agent; the original words stay first and the resolved request is shown prominently. Missing or vague requests trigger a clarifying question instead of a half-baked dispatch.
- **Listen first, then act**: the companion may stay silent while you pause or think; low-risk tasks become a draft first and are committed only after a short quiet window; high-risk tasks and changes to running work require a spoken readback confirmation. Multi-part requests (A, B, A→A2, a constraint, then "go ahead") are collected into one complete task.
- **Strict authorization**: bare words like "yes / ok / fine" no longer authorize anything; questions, hypotheses, quotes, negation and still-supplementing speech never authorize. Only an explicit start instruction bound to the pending draft does.
- **Interruptions fixed**: lower barge-in thresholds with shorter confirmation for both headset and speaker; an interrupted or empty thought probe never resumes the old reply; barge-in is no longer auto-disabled; local cues and the greeting play before listening; interrupting only stops playback and never cancels the background task.
- **Text and voice in sync**: captions reveal sentence by sentence when that sentence's audio actually starts; history only shows text that was actually voiced (no more "text appeared but nothing was spoken").
- **Lower latency**: 0.8 s short-sentence / 1.0 s long-sentence VAD, adaptive `off`/`low` reasoning, TTS warm-up, stable prompt prefix, whole-sentence buffering retained.
- **Optional local fp32 ASR**: keep SenseVoice local and non-quantized via DSH config (`precision: fp32`, model not bundled); slower loading and more memory, accuracy gains vary; int8 remains a one-line rollback.
- Package: `dsh-voice-call-0.3.2.zip` (580,770 bytes), SHA256 `a9c2a560d0cda0c8a63e0c5197251014fd7a472c828e3360e302b567fb3bc5cd`.

See the Chinese sections above for full details and known limitations.
