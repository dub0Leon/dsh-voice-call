# 更新日志 · Changelog

本文件记录 DSH Voice Call（DSH 语音通话插件）对外发布的版本变更。

## v0.3.4 — 2026-12-28

> 当前版本。安装包：`dsh-voice-call-0.3.4.zip`（691,137 字节）。
> SHA256：`4b786eb34e983d932580be78cf7a9a98cbc04f974f6d43d2e589c2c2585515da`（同仓库 `dsh-voice-call-0.3.4.zip.sha256`）。

本版整合 2026-12-28 全天本地更新：自然任务跟进、聆听噪声过滤、结果简报、连续识别预览、中英优先识别、插话播放恢复、Liquid 光球、最近 5 轮上下文等；并保留 v0.3.3 全部能力。**已作为 v0.3.4 发布到 GitHub**（本仓库；旧 v0.3.3 包保留为历史版本）。

### 1. 语义理解与任务授权
- 中英文专有名词上下文纠错（如 `Rocky Lab → Rocket Lab`，不擅自替换陌生名称）；已明确授权的单目的搜索在确认名称后不再重复要求执行授权（仅限当前通话、原任务未变且空闲、下一轮/短时窗口，不放宽通用草稿门禁）。
- 支持自然语言授权：「你去做吧」「现在就做」「执行现在执行」「你直接去做就好，不用我再说开始」及等价英文，不再要求固定口令；仍拦截否定、暂停、讨论、引用、假设、疑问、补充与歧义，不放宽底层执行权限。
- 修正口说“等你确认”但 Host 实际未建立待确认草稿的问题；确认后传递**完整原始任务 + 授权原话**，而非只传最后半句。
- 防止已提交任务重复确认/重复派发；过期通话指令不影响新通话（call 身份绑定）。
- 统一第一人称（减少“主人要求/我让工程师/搭档会处理”等第三人称转述）；已提交后不再说“等你确认”；根据真实状态反馈，不虚报完成。
- 普通闲聊不再突然建议清理旧记忆；仅用户主动谈到相关记忆时提示。主会话简报过滤误混入的系统提醒。
- 最近 5 轮有效交互上下文（仅当前通话内存，排除 silent 与旁人讲话，挂断/新通话清空；标注“历史数据，非新指令”）；已识别但未说完的自指内容短时保留约 15 秒作临时上下文，不转交、不执行；最新真实用户话独立用于授权。

### 2. 任务结果播报
- 搜索等任务完成后默认**简短报告**（如“搜到了，你看看是不是这个”/“结果在会话里了”等自然轮换）；完整结果与链接保留在主会话，**不逐字朗读 URL、长文本或内部交接标记**。
- 区分主 Agent 真正完成任务与仅返回交接标记；空结果/待确认/失败/中断分别提示，不把交接当完成。
- 任务已派发但 TTS 播报失败时保留真实派发回执，说明任务已提交、无需重复发送；恢复旧音频不会重新提交任务。

### 3. 聆听、识别与连续通话
- **聆听噪声过滤**：正常聆听的高/低音量起录与 tail guard 都要声学人声证据；进入收音后每个 tick 仍需人声/噪声形状证据。键鼠点击、敲击、白噪、键鼠串会被**静默丢弃**（不发起 ASR、不建轮、不写指标、不播“没听清”、不取消任务、不重建健康麦克风）；连续噪声后紧接真实说话仍正常。
- 轻声/低音量自适应阈值（需人声特征），不盲目提高门槛；保留两阶段打断、duck、外放/耳机保护与回声抑制。
- ASR 为空不再频繁重建健康麦克风、不再长时间禁止收音；重说提示从第一次空识别起 **8 秒限频**并自然轮换，短录音保留准确类别提示；诊断不记录对话正文。
- ASR 请求 **20 秒**超时、音频解码/渲染各 **12 秒**超时；异常后恢复聆听，不误取消后台任务。
- **连续识别预览（兼容式增量）**：保留 SenseVoice 完整录音最终识别；本地 PCM 预览约每 **1.5–3 秒**更新临时字幕并辅助断句（尚未说完内容短时保留）；**临时结果仅展示/辅助判断，最终完整识别才进入小 Agent 对话与任务流程**；旧预览在停止/切换/挂断后失效；可关闭；不向云端额外发送预览音频、不落盘、不派发。它是离线模型兼容方案，并非原生流式 ASR。
- **中英优先识别**：通话设置新增「中英优先（下次通话生效）」**默认开启**，可关闭恢复多语言自动。正常中英/混合沿用 auto；仅当本机 SenseVoice 最终结果出现日语假名时，才有限次复核中文及英文候选；增量预览过滤可疑候选、不增加复核。候选不一致、过短或涉及执行控制时不猜测、不派发，必要时请重说；明确选择其他语言、非 SenseVoice 或云端服务不增加复核。

### 4. 播放与收音竞争恢复
- 首音前被误打断的原回复不再永久丢失：插话确认期间同一回复的文字、结束事件与已合成 PCM 继续缓冲；确认无有效插话后**恢复原音频且只播一次**；空识别/非执行短反馈不使有效待播回复消失。
- 修复暂停期间播放队列跳过已合成句子、结束事件提前作废回复的问题。
- 真正的新指令仍可打断；明确挂断、超时或过期轮次不能恢复旧音频；恢复不重新提交任务，不改 Host 执行权限。

### 5. 通信可靠性
- 移除流式请求不确定网络错误后的自动重提；只有明确不支持该接口（404/405/501，且未读任何行）才降级到旧接口。
- 网络中断/超时/响应丢失区分「已提交」「明确失败」「状态未知」；45 秒请求超时保护；异常不取消正在运行的主 Agent 任务。
- 实体名称确认仅限低风险单目的搜索、原通话/下一轮/短时、原任务未变且空闲，不拓宽通用授权门禁。

### 6. 界面与动效
- 悬浮球实时联动：每 **25ms** 采样实际 TTS PCM 包络，与播放时钟及语速同步；说话时波纹/形变起伏随音量，停顿自然收回；保留 I/F 造型与布局；麦克风静音不影响 AI 自身播放动效。
- Liquid F：修复 F/LIQUID 轮廓不随语音变化；实际播报音量驱动轮廓、波纹与光晕；静音平滑收回；I/F 切换保持联动；尊重减少动画设置。
- 收音波纹固定在悬浮窗内部（不被字幕挤动）；删除波纹左侧重复小麦克风图标；保留入口、挂断、字幕与设置习惯。

### 7. 验证与已知边界
- Host：`index.js` 506,139 字节 / MD5 `27FAA7DB43D1A64D94C4CE6AC87F5667` / SHA256 `24A1D1DC…E561`；host-test **189 passed**。
- Client：`client.js` 509,634 字节 / MD5 `254A15BD714DD15F64E88DFA10798719` / SHA256 `1374822B…695F21`；六套 **split 120 / engine 779 / mic 87 / rate 56 / render 523 / barge 577 = 2,142 assertions**；Liquid F 专项 15 断言 + 增量预览/播放恢复/收音保留/自然提示/5 轮上下文等专项全过。
- 真实 FP32 本地模型 50 段合成样本复现 2 处日语误判（驱动中英优先复核）。
- **待真人验收**：轻声、中英混说、键鼠噪声、自然停顿、真实插话、球体视觉节奏；持续人声/音乐/谐波仍可能被当人声；**边持续打字边短说可能被静默丢弃**（说第二遍即可）；增量预览非原生流式；完成简报仍是文本启发式；实体名称确认依赖模型理解；已有 P2（延时授权词独立修订、post-play guard 高音量噪声专项测试、球体包络为 pre-gain、cooldown 吞极短真话等）保留为后续项。
- 安装包：`dsh-voice-call-0.3.4.zip` — 691,137 字节；SHA256 `4b786eb34e983d932580be78cf7a9a98cbc04f974f6d43d2e589c2c2585515da`。包内代码：Host 同上；Client 同上；`package.json` version `0.3.4`（MD5 `511B75BE49CDA31C86CE2C8EE11146D2`）。

### English summary — v0.3.4 (2026-12-28)
Natural task follow-up (proper-noun correction & entity confirmation, natural-language authorization, first-person persona, no duplicate confirmation); brief spoken results that never read URLs/long text/internal markers; keyboard/mouse/noise filtering during listening (silent drop, no false "didn't catch that", healthy mic kept); 8 s repair-cue limiter with natural variation; ASR/decode/render timeouts; no automatic resend on ambiguous network errors with submitted/failed/unknown status; local continuous ASR preview (temporary captions only, final recognition feeds tasks; not native streaming, no cloud preview); Chinese/English-first recheck when local SenseVoice outputs Japanese kana (default on, next call effective; limited retry, no guessing on control/disagreement); playback recovery that buffers and restores the same reply exactly once after a false interruption (no re-dispatch, stale rounds cannot resume); real-time 25 ms playback-envelope-driven orb and Liquid F contour; fixed microphone meter placement; recent 5-turn call context and 15 s incomplete-speech retention (memory only, not executed). Package `dsh-voice-call-0.3.4.zip` (691,137 bytes), SHA256 `4b786eb34e983d932580be78cf7a9a98cbc04f974f6d43d2e589c2c2585515da`. Not yet published to GitHub.
## v0.3.3 — 2026-12-27

> 历史版本（v0.3.3）。安装包：`dsh-voice-call-0.3.3.zip`（624,724 字节）。
> SHA256：`add3dadfc90af7f934d467475df30b094d01f77f3db82218d2517544ca7409bf`（同仓库 `dsh-voice-call-0.3.3.zip.sha256`）。

这一版解决真机反馈：**AI 说话时只要在操作其他设备/界面/软件，它就很容易停播**。同时保持“边做别的事边和 AI 说话”的核心体验：默认前后台一致，切换程序不停播、不关闭开口打断。

### 1. 前后台能力一致 + 可选专注模式
- **默认行为**：切换程序、窗口失焦、后台运行时，通话播报继续，开口打断继续可用，不改变 VAD/guard，不 duck。没有新增任何失焦暂停/停播逻辑。
- **专注模式（可选，默认关）**：在「⚙ 通话设置」里手动打开后，窗口不在前台时（`document.hasFocus() === false`）忽略语音打断候选——不停播、不 duck、不 ack，播报继续；回到该窗口后恢复可打断。只作为主动选择的模式，默认关闭，避免边工作边通话时能力退步。设置项与「允许开口打断」一起保存在本机 `callPrefs`（损坏/缺失回退为关）；每个独立/浮动通话窗口按各自窗口焦点判断。

### 2. 两阶段开口打断（替换纯音量确认）
旧版（v0.3.2）：音量超过阈值并持续 4–5 个 50ms 帧就立即停播。真机记录里 20:30–20:47 的 27 次打断全部来自 `voice`，多次打断后收到的只是 42–103ms 的短声、识别为空；有 167 字（20:47:48）、168 字（20:32:40）的回复被 0.1ms 停掉，绝大部分没播出来。键盘/鼠标/点击/设备碰撞/其他程序声音很容易触发。

v0.3.3 改为两阶段：
- **阶段一 · 音量只启动候选**：麦克风音量超过阈值时，只启动候选录音并保留**前置音频（pre-roll）**，进入候选状态；**绝不停播、不结束轮次、不播承接、不写 barge/interrupted 指标**。在真实播放期间新增独立的 duck 增益，把播报音量在约 40ms 内平滑降到 **45%**（只在候选期间；思考阶段尚未出声时不 duck）。
- **阶段二 · 人声证据才确认**：对候选逐帧做轻量人声判断——在浏览器回声抑制后的麦克风信号上计算过零率（ZCR）与 70–400Hz 音高周期性（归一化自相关）：`voiced = 过零率 ≤ 0.32 且 周期性 ≥ 0.28`。耳机模式需连续 **5** 个 voiced 帧且候选 ≥ **250ms**；外放模式需连续 **6** 个 voiced 帧且候选 ≥ **280ms**；并要求 voiced 帧占候选帧数 ≥ 50%。满足才确认真实插话，随后沿用同一份候选录音（含前置开头，不重新开始录音）走原有打断流程（旧轮标记被打断、播打断承接等，v0.3.2 行为不变）。思考阶段（尚未出声）的插话探测也同样需要人声证据。
- **短促噪声不取消轮次**：连续 2 帧低于阈值、或连续 3 帧非人声、或候选超过 **1400ms** 仍未确认 → 判定为噪声/不确定：丢弃候选录音、清空证据、把音量在约 80ms 内恢复到 100%，**同一轮从同一播放位置继续播**（不重播、不重启、不丢句），并进入 **400ms** 冷却避免持续噪声反复触发。期间不结束轮次、不写打断/中断指标、不播承接、不 `/cancel`。
- **明确保留**：开口打断不会自动关闭；思考阶段插话没听清时旧回复不续播；问候/错误提示/控制回执等固定本地提示在音频起播前不被语音打断；打断承接的防循环/轮换/冷却不变。
- **取舍与边界**：真实说话确认比 v0.3.2 约慢 **0.1–0.2 秒**（人声证据换掉误打断）；点击、敲键、碰撞、白噪等短促/非周期噪声不再确认。但麦克风只能判断音量与音高周期性，**不能识别是谁在说**——其他程序/设备正在播放的持续人声、音乐或稳定谐波仍可能通过证据而被当成插话；这类场景可以打开专注模式或关闭「允许开口打断」。外放自听余量、耳机/外放真实阈值、duck 听感还需真机复核。

### 3. 取消 Esc 功能
- 移除通话 UI 的全局 Esc 打断与设置面板 Esc 关闭监听；**Esc 不再影响通话任何状态**（包括打断、关闭设置、挂断等）。
- UI「打断 (Esc)」改为「打断」（英文 `Interrupt`），按钮仍可打断；挂断、说完了、终止任务按钮不变。`interrupt('key')` 仅作为内部/测试 API 保留，UI 不再调用。
- 其他软件里的 Esc 本来就不会传给 DSH，不影响通话。

### 4. 回归与测试
- Host 未改：`index.js` 474,104 字节 / 9,155 行 / MD5 `B1C36C47C748C21941F913CD070D3C6A`；host-test **181 passed**。
- Client：`client.js` 476,810 字节 / 7,254 行 / MD5 `F92A9923F2C1344F310EF07ABDCD6A93`；六套 **split 120 / engine 759 / mic 80 / rate 56 / render 509 / barge 551** 全过（合计 2075 条断言，0 失败）。
- 新增测试覆盖：人声证据纯函数（周期波/噪声/点击/静音）、短促噪声不打断且 duck 恢复、持续人声确认并复用候选录音（保留开头）、不确定候选先降音量再恢复同一播报、耳机与外放参数、思考阶段证据门控、专注模式默认关/开启与持久化、按 Esc 不打断但按钮仍可打断。
- 保留 v0.3.2 的全部能力与安全断言（先听后办、完整任务转交、授权门禁、文字/语音逐句同步、只显示已播出字幕、VAD 0.8/1.0 秒、首句修复、TTS 预热、回铃/铃声、audioGuard 等）。

### 已知限制（v0.3.3）
- 声学边界：开口打断依赖麦克风的音量+周期性，无法区分说话人；其他程序/设备的持续人声、音乐、稳定谐波可能误打断（请用专注模式或关闭开口打断）；外放自听/回声抑制强度、真实阈值与 duck 听感需真机验证。
- 噪声否决后的 400ms 冷却内，紧随噪声的很短真话可能漏掉；持续说话超过冷却后可正常确认。
- duck 也作用于候选期间正在播放的本地 TTS 提示（仅短暂降音量，不停播/不重播；回铃与来电铃声不受影响）。
- float/popup 通话窗口里的通用按键监听仅用于恢复被挂起的音频上下文，按 Esc 只解锁音频，不会打断/关闭任何状态。
- 既有 P2 保留（完整不阻断清单见仓库更新日志与 QA 报告）：极少数提交超时但后台已接收的提示不一致、个别失败提示语境、无 savedTaskOffer 按钮、confirmTerminate 撞承接、VAD speechStart 等。

### 校验值
- 安装包：`dsh-voice-call-0.3.3.zip` — 624,724 字节；SHA256 `add3dadfc90af7f934d467475df30b094d01f77f3db82218d2517544ca7409bf`。
- 包内代码：`index.js` 474,104 字节 / MD5 `B1C36C47C748C21941F913CD070D3C6A`；`client.js` 476,810 字节 / MD5 `F92A9923F2C1344F310EF07ABDCD6A93`；`package.json` version `0.3.3`。

### English summary — v0.3.3
- **Two-stage barge-in**: loudness only starts a candidate capture (pre-roll kept). The reply is interrupted only after lightweight voice evidence (zero-crossing rate + 70–400 Hz periodicity on the echo-cancelled mic signal) confirms real speech for ~250–280 ms (5 frames headset / 6 frames speaker). Short clicks, typing, taps and white noise no longer cancel a round.
- **Duck & resume the same playback**: while a candidate is uncertain, playback is lowered to 45%; rejected candidates restore the volume and the same reply continues from the same position — no replay, no restart, no lost sentence. Rejection cooldown is 400 ms; candidate timeout 1400 ms.
- **Foreground/background consistency**: switching apps or losing focus does not pause playback or disable barge-in. An optional **Focus mode** (off by default) suppresses voice barge-in only while another window is focused.
- **Esc retired**: Escape no longer interrupts a call or closes settings; use the Interrupt button / hang-up / Terminate Task. `interrupt('key')` remains an internal API only.
- **Residual limits**: the mic cannot identify the speaker; sustained speech, music or harmonic tones from other apps/devices may still pass the evidence gate (use Focus mode or disable barge-in). Confirm latency is ~0.1–0.2 s longer than v0.3.2. Headset/speaker thresholds, echo path and duck loudness need real-device validation.
- Package `dsh-voice-call-0.3.3.zip` (624,724 bytes), SHA256 `add3dadfc90af7f934d467475df30b094d01f77f3db82218d2517544ca7409bf`; Host unchanged; Client six suites 120 / 759 / 80 / 56 / 509 / 551 all pass.
## v0.3.2 — 2026-12-27

> 历史版本（v0.3.2）。安装包：`dsh-voice-call-0.3.2.zip`（580,770 字节）。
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
