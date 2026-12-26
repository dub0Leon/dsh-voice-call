# 语音通话插件 · 权威使用与运维手册（VOICE-CALL-GUIDE）

---

## ⚠️ 2026-12-26.3 重大更新（15:45–16:10；本手册旧章节中“语音轻聊/语音测试固定前台/进度检查”口径已废止）

- **通话 Agent 改为「每主会话一个独立轻量搭档」**：不再用共享的「语音轻聊 / 语音测试」；不依赖 Agent Teams、不是 subagent。每个主会话按需创建一个独立普通会话（零工具 preset `voice-call`，人格前缀 = 同一个 Homie/汐鲸电话侧；模型 `deepseek-account/deepseek-flash` low），标题「通话搭档 · <主会话名>」，记录在 `companions.json`（仅 main↔voice 映射）；同一主会话复用，挂断后自然空闲休眠；映射校验自指/重复并重建。
- **禁止共享降级**：旧 `frontDeskSessionId` / `progressProbeSessionId` 仅保留、不再使用；preset/创建/模型选择任一失败时只回 Host 确定性短句（`companionKind:'fallback'`），不创建无 preset 会话、不 prompt 主会话、不串话。
- **轻量不失忆（简报）**：每次向搭档附 `[通话简报 · 更新于 HH:mm:ss · seq N · 约 X 字]`；增量读主会话事件（lastSeq，无新事件不重读，>800 新事件只取最近 400 重建），近期对话环 ≤8 条×280 字；含主会话标题、目标（goal objective 或最近请求）、已确认要求（≤4）、taskId/状态/已用时/paused；硬上限 3000 字（`briefMaxChars` 只能调低）。同 seq 仍重算易变字段。progress 每次现读真实进度快照（要点优先 + 完整快照，≤4000 字符防御上限；不截 400）。
- **聊天 / 执行 / 校验**：搭档只聊天、答进度；`@@HANDOFF@@` 被清洗，绝不触发执行。执行只由 Host 规则判定；`/say` 执行动作（idle 任务、resume、running steer/stop-with-instruction/pause/terminate）需 `verifySayExecution`：① 主会话仍有活跃 `/events` SSE 订阅（非 closed/destroyed/writableEnded）；② 捕获的 `taskId = mainId:currentTurn` 重新核验（state + currentTurns）一致；不一致回「任务已经变了，没执行；请再说一次。」/「通话已断开，未执行。」，不 prompt/cancel、paused 保留。`/cancel` 仍供 client 手动打断/挂断；手动打断仍取消当前 turn（挂断不取消）。
- **超时**：搭档超时（默认 12s）只 `sessionController.cancel` 该搭档会话当前轮，绝不动 main；随后回 Host 快照/短句兜底并释放串行链。每主会话独立串行。
- **通话 Agent 运行数据（真机实测，仅文字）**：主会话 `04ec7e0d…` → 搭档会话 `201b0191-e726-445b-bd1f-9f6912e4f6d3`；闲聊：简报 2207 字 / briefMs 1 / companionMs 1019 / sayWait 1039 / e2e_first_audio 2125ms / asst_len 23；进度：复用同一搭档，briefSeq 15216 / briefMs 0 / companionMs 1277 / sayWait 1279 / e2e 2853ms / asst_len 34；无正文入 metrics。新指标：`companion_kind`、`brief_ms`、`brief_chars`、`brief_updated_at`、`brief_seq`、`companion_ms`、`host_total_ms`、`say_wait_ms`、`e2e_first_audio_ms`、`user_end_to_audio_ms`（voice 有 t_speech_end 才有）、`fallback_reason`。
- **胶囊 UI 重做（按主人参考图；2026-12-26.3）**：dock 仍保留「语音通话 / 仅文字测试」；点击后顶部居中 460×130 药丸胶囊（宽:高≈3.54，同原图 540×153 的 0.852 缩放），浅色白底/深色主题底、1.5px 可见描边、轻阴影；标题=真实会话名（Host `GET /voice-call/session-title?sessionId=`，取不到回退「语音通话」），27px/700 居中；计时 27px 居中 mm:ss（来电态无计时、等高空位）。三键：左 mic（仅文字禁用置灰；静音时麦克风+斜线、取消去斜线；静音释放麦/停 barge，取消恢复）、中 48px 圆形三横线（上 1.7 / 中 2.5 / 下 1.7，展开=隐藏文字）、右 122×45 药丸 + 拱形听筒挂断（无斜线；原图 134×134 轮廓重描，viewBox 134）；左右按钮间距 18，按钮高 45，圆钮 48。**通话中态无红字标签**；**来电态保留红色「来电显示」31px**（`#fa5151`，仅来电）。**默认收起**（含仅文字；文字区/进阶控件/调试输入只在点三横线后展开，展开文字区在胶囊下方 max-height 240px 自动贴底/上翻保持、最新在底；含语速、拾音、打断、度量等）。**挂断/来电挂断后浮窗立即消失**（不保留已挂断态）；来电胶囊：左=倾斜听筒接听（接听→voice 窗口 + announcePending），中=三横线展开待播报摘要，右=拱形听筒挂断=ack 并消失。默认水平居中 top 16，可拖拽记忆（新 key `dshVoiceCall.floatPos.v2`；旧位置不沿用）；主窗切会话/通话继续；Electron 仍为应用内悬浮层（真 OS 窗需改核心，主人选 B 不做）；popup 路径保留。
- **测试（最终）**：Host 98 passed；Client split 111 / engine 149 / mic 72 / rate 56 / render 208 / barge 268 断言全过；`node --check` 0。最终文件：Host `index.js` 206,194 B / `049F09F9DDEE1F663F150FBCBF4B6F34`；Client `client.js` 199,616 B / `FE619825B22E3F46DDCB46C563F219D8`。
- **本轮真机已验证**：搭档创建/复用/标题/简报/进度/延迟（见上）；新胶囊默认收起、居中、标题=汐-工程师助手、无「通话中」红字、计时、三键、点三横线展开（隐藏文字）、挂断后浮窗消失。**未真机验证**：语音模式静音/取消静音真麦、来电胶囊展示/接听播报、搭档执行门禁的活体边界（SSE 重连、turn 边界）、深色/窄屏/拖拽手感/自动贴底像素观感。
- **已知限制**：DSH 无原生暂停（暂停=可恢复：cancel 当前 turn + paused 标记，继续=新 prompt 非原地续传）；搭档自身会话历史会随使用自然增长（未做重置/压缩；无 maxTokens 入口）；主会话冷且无简报缓存时简报信息少；pending/paused/steer 队列/简报缓存为内存态（重启丢；companions.json 只存映射）；TOCTOU 极小窗口未加锁；SSE 重连 backoff 期间执行类会被保守拒绝；旧 `askFrontDesk/runProgressProbe` 为死代码；真 OS 小窗不做；AEC 外放调优未真机。

*详细验收/实现见同目录 `P1-Step3-交付说明.md`（本轮）与历史 Step1a/1b/2 文档；`_dev/qa-companion.md`、`_dev/team-api-scout.md`。*

> 适用：`@local/dsh-voice-call`（bundle 目录 `D:\DSH-XI\voice-call\`，包版本 `0.1.0`）
> 运行环境：DSH `0.3.0-rc.5`，profile `desktop`，Electron 桌面端；Web GUI `http://127.0.0.1:14064`（端口可随机，以实际为准）
> 手册版本：**2026-12-26.3（16:10 CST，通话搭档 + 胶囊 UI 验收版）** · 读者：新会话里的 Agent、运维/验收的人、新设备安装者
> 配套技能：`voice-call-ops`（见 §8）。给 Agent 的精简版只讲协作纪律；**语义细节以本手册为准**。

## 0. 先读这一页（状态与口径）

- **本机已装并启用**语音通话插件：输入框下方 dock 两个按钮——**「语音通话」**（真实麦克风）与**「仅文字测试（不开麦）」**。
- **窗口形态**：Electron 桌面端弹的是**应用内悬浮窗**（`shell.overlay`，固定/可拖动卡片，不占会话布局），**不是独立 OS 窗口**。用户已选 **方案 B（不改 DSH 核心，保留应用内悬浮窗）**；方案 A 需改 Electron 主进程（约 1–2 人日），未做。
- **最终验收快照（2026-12-26 15:1x，已重载生效）**：Host `index.js` **156,706 B** / SHA-256 前缀 `5598CD0D8E60DD95` / **MD5 `C0B948E7BF13F6AB900B180855E4DFB9`**（含 steer 文本闸门修复）；Client `client.js` **178,872 B** / 3,353 行 / SHA-256 前缀 `451AEC1B54AD5C07` / **MD5 `CC90F8A3B1206CF13CE4EFF869C2A951`**。本文按**函数/字段名**描述（行号会随维护漂移）。最终验收记录与证据见 **附录 A**。
- **状态标注**：`[已验证·真机]` 本机真机实测；`[已验证·自动化]` 仅桩/回归测试通过；`[已实现·待真机]` 代码已落地但缺真机端到端确认；`[未做]` 见 §11。
- **最重要的运维禁令**：**通话进行中不要重载/重启 Host**（`plugin_manager set_plugin`、重启 DSH 等）。会丢失当前轮的 turn 绑定，通话小窗卡在「思考中」、没有声音。先挂断再重载。
- 事实来源优先级：最新 `index.js`/`client.js` 实际行为 ＞ 本手册 ＞ `README.md`（P0 历史实测）＞ `P1-完整设计草案.md` v1.3（设计意图，部分条目已被后续口径修订）。交付说明见文末 §9 版本记录。

---

## 1. 一页速查：用户说什么 → 插件做什么 → 回执 / 效果

所有语音（ASR 转写后的文本）与仅文字测试输入都走 **`POST /voice-call/say`**（Host 规则分类器 `classifySay` / `classifyControlIntent`），不是直接把话丢给主会话。分类是**规则**，不是语义模型。

| 用户说 / 场景 | Host 判定（`/say` 返回） | 插件做什么 | 用户听到 / 看到 | 边界与注意 |
|---|---|---|---|---|
| 空闲，明确工作任务（「写…」「查一下…」「帮我…」） | `action:'chat'`（`mode:queue`） | 向当前主会话发新轮；记录任务 watch | 正文切句 → TTS 播放 | 任务完成且通话已挂断 → 进 pending 回呼（§6） |
| 空闲，闲聊 / 普通提问（「你好」「杭州怎么样」） | `action:'reply'`（轻前台 `frontDesk:true`） | 交给轻前台会话（默认「语音轻聊」）作答，**不投主会话** | `replyText` 直接 TTS 播报 | 轻前台判断要干活 → 输出 `@@HANDOFF@@`+≤60 字交代 → Host 把交代作为 `queue` 投主会话（`chat, handoff:true`）；失败/超时/与主会话同一会话 → Host 兜底短句 |
| 运行中，明确纠偏 / 新方向（「改成…」「换成…」「先做…」「别写…」「帮我…」） | `action:'steer'`, `mode:'steer'` | `sessionController.prompt(mode:'steer')` 进 `next-step` 收件箱；在**下一个 step 边界**交给模型；**Host 开启 steer 文本闸门**（见 §4.4） | 本地即时回执「收到，改这个。」（入队播报）；Host 确认后下发 `note{reason:'steer-confirmed', text:'收到，按你说的改。', claimedTurn}`（字幕注记，不另入 TTS 队）；**改向前的旧长稿不再转发**；仅 claim 后新 step 的正文继续朗读 | **不取消当前 turn**；当前正在生成/执行的一步不会被打断；模型是否照办由模型决定；确认与补发见 §4.4 |
| 运行中，终止并带新指令（「停掉，改成 X」「别做了，先写 Y」） | `action:'stop'`, `mode:'cancel+queue'` | 仅当**核验到当前 turn**：`cancel` → 清掉本插件未消费的 pending steer/inbox 项 → 把原话作为 `queue` 开新轮 | 回执「好，停。」；随后新指令这一轮照常朗读 | 无法核验当前 turn → 回「我不确定现在跑的是哪个任务…」**不 cancel**；已做副作用不回滚 |
| 运行中，纯终止（「终止」「完全停」「取消」「别做了」「停止」「停掉」「stop/cancel」，句中无新指令） | `action:'terminate'` → 实际 HTTP 回 `action:'reply'`, `terminated:true` | `cancel` 当前 turn → 清本插件 pending steer → **不再 prompt** → 清 paused 标记、删任务 watch | 「好，已终止。」（若之前暂停过：「好，已终止，刚才暂停的任务不会再继续。」） | idle 时说终止词 → 只回话：「现在没有在跑的任务。」（有 paused 标记则清标记并回「好，已终止，刚才暂停的任务不会再继续。」），**不 prompt 主会话**（旧 P0 会把“停掉”本身当新消息发出去，已改） |
| 运行中，暂停（「暂停」「先停一下」「先停」「停一停」「停一下」「先别继续」「pause」等整句） | `action:'pause'` → 回 `action:'reply'`, `paused:true` | **可恢复暂停**：`cancel` 当前 turn → 清 pending steer → 记 `pausedTasks` 标记（含停顿前快照提示）→ **不 prompt** → 不触发完成回呼 | 「好，已暂停。说“继续”就接着做，说“终止”就彻底停。」 | 见 §4。**暂停 ≠ 冻结进程**：当前步/命令被中止，已做副作用保留；恢复是新 turn |
| 空闲且已暂停，说「继续 / 恢复 / 接着做 / 继续刚才的 / resume」 | 走 `action:'chat'`, `resumed:true` | 清 paused 标记 → `queue` 一条新 prompt：「继续刚才暂停的任务（从停下的地方接着做；已经完成的不要重复，未完成的继续）。」+「上次停下的地方：…」（若快照有） | 新 turn 的正文照常朗读 | 没有暂停标记 → 「现在没有暂停中的任务。」；主会话仍在跑 → 「任务正在跑着，没在暂停中。」；prompt 失败 → 恢复标记并回「刚才没能接着发出去，任务还在暂停；再说一次“继续”试试。」。新任务（`/say` chat）、steer、handoff、终止都会清 paused 标记 |
| 运行中，进度查询（「进度怎样」「到哪了」「好了没」「怎么样了」「还要多久」「在干嘛」「状态」…） | `action:'reply'`, `progress:true` | **不 steer / 不 cancel / 不 queue 主会话**；Host 只读最近 400 条事件构建快照 → 交独立检查会话（默认「语音测试」）用 1–2 句口语回答 → `replyText`；超时/失败用 Host 快照兜底短句 | 检查 agent 的口语回答（≤160 字）或兜底「还在跑，已经 N 秒了；完成后回你。」 | 这个 reply 轮**绝不 cancel 主任务**（手动打断/Esc 也不）；连续问会串行排队；idle 时不算进度查询，走轻前台 |
| 运行中，整句短确认（「嗯」「好」「好的」「知道了」「行」「可以」「ok」「收到」「明白」「哦」「对」「是的」） | `action:'ignore'` | 什么都不做、不投主会话、不播报 | 静默回到「听」 | 时长一些的「好的，那就这样吧」不是整句短确认，落“其他” |
| 运行中，疑问 / 歧义（「别做了吗？」「要不要停？」「怎么取消？」；或 bare「停」「停吧」「停一下」「等等」「等一下」「慢着」） | `action:'reply'`, `reason:'stop-confirm'` 或问句走轻前台 | **不 cancel、不 steer、不 queue**；stop 相关疑问回确认 | 疑问回「你是要暂停，还是完全终止？说“暂停”或“终止”。」；其他疑问交轻前台 | 「先别继续」是暂停；「别做了吗？」是疑问 → 不动任务 |
| 「等我一下 / 等我一会儿 / 等我」 | `action:'reply'`, `reason:'wait'` | 不动作 | 「好，我等你。」 | 不是暂停也不取消 |
| 运行中，其他闲聊 / 旁人 / 外放内容 / 无法判断 | 问句或“其他” → 轻前台 `askFrontDesk` | 轻前台可答（`frontDesk:true`）或 `@@HANDOFF@@` 转交（按 `steer` 投主会话）；失败 → 忙碌兜底 | 轻前台短答；或「工程师还在忙；要改方向请说“改成…”，要停就说“停掉”。」 | 默认不误操作主会话；轻前台真机效果见 §7 |
| （真实语音）AI 正在说话时用户开口 | 客户端 `barge` 触发 → 停播 → 录到静音 650ms → ASR → 再走一次 `/say` | 立即停播（12ms 淡出），**不 cancel**，本轮记 `barge_in:true`；然后按识别出的话走上表任一路由 | 播报立刻停；新话按路由得到回执/回复 | 仅 `speaking` 阶段可触发；`思考中/识别中` 不触发但保持麦克风；自动降级见 §3 |
| 手动点「打断」/ Esc | 不走 `/say` | 停播 + 清队列；仅当本轮 `action` ∈ `chat/steer/stop`（或 `/say` 未答复）才 `POST /cancel`；`reply/ignore/announce` 不 cancel | 回到「听」 | 与“开口打断”不同：手动打断会取消主任务（若是任务轮） |
| 点「挂断」/ 小窗「✕」/ 页面退出 | 不走 `/say` | 停麦、停播、清队列、关事件流、关小窗；**不 cancel 主任务** | 小窗关闭、dock 回两按钮 | 一键关闭，**无二次确认**；任务继续跑，完成走回呼（§6） |
| 主会话有任务时切到别的会话 | 不与 `/say` 交互 | 悬浮窗不卸载，通话不断；仍绑定打开时的主会话 | 小窗继续 | `[已验证]` Step1a 实测 |
| 语速档位 0.85/1.0/1.15/1.25/1.5× | `POST /settings` | 下一句起按新速率播放 | 面板高亮新档 | 默认 1.0×；见 §7 |
| 挂断后语音任务完成 | Host 写 pending（内存） | 主窗回铃卡片轮询（5s）显示；下次接通先播报 | 卡片「任务完成 · 语音回铃」+ 接听/忽略 | 见 §6；`[已实现·待真机]` |

**所有“终止/暂停”动作的前提**：当前会话有可核验的 tracked turn（`currentTurns` 有该 session）。核验不到时，Host 回 `stop-unverified` / `pause-unverified`，**不 cancel**，请用户再说一次。

---

## 2. 入口、小窗与生命周期

- **入口**：任意会话输入框下方 dock 两个按钮。点按后弹出通话小窗；dock 变「通话小窗已打开 · 点击聚焦」，再点只聚焦已开的小窗，不重开。
- **Electron**：主进程 `setWindowOpenHandler` 拒绝 `window.open`（http(s) 仅交给外部浏览器，其余 deny），所以 `client.js` 直接走 `shell.overlay` 的**应用内悬浮窗**（`VoiceCallFloatHost`）：420px 卡片，fixed 浮在右上，不占会话布局；标题栏注明「应用内悬浮窗 · 桌面端不支持独立系统小窗」；可拖动、可「—」最小化为右下胶囊「通话中 · 点击恢复」、可一键「✕」关闭。**位置记忆**写 `localStorage['dshVoiceCall.floatPos']`（已实现，最终验收仅桩测试通过，未真机点验）；**大小记忆**、拖动边界等未做。
- **浏览器 Web GUI**：代码保留 `window.open('/?dshVoiceCall=1&mode=…&session=…','voice-call-window', …)` 独立 popup 路径，被拦截则回退悬浮窗；**未真机验证**（当前桌面端走不到）。浏览器直接打开 `http://127.0.0.1:14064/` 会被 401 挡（desktop host 用私有 Cookie），不要试图用外部浏览器直连端点。
- **主窗切换会话**：悬浮窗不卸载、不挂断（Step1a 真机验证）；小窗绑定打开时的 `sessionId`。
- **仅文字测试**：全程不开麦（不调用 `getUserMedia`），同样经 `/say` → 事件流 → 整句 TTS → 播放 → 指标；`mode:'debug'`。用于无麦/可重复排查。
- **挂断**：`hangup()` 停 VAD 定时器、停每段 MediaRecorder、`track.stop()`、停播清队列、abort 全部 fetch、关 NDJSON 事件流、关 AudioContext、摘 Esc 监听、清 `pendingBarge`；写 hangup 指标；**不 POST /cancel**。`✕`、`挂断`、`pagehide`/组件卸载同。**不再有“关闭小窗将挂断通话/取消”二次确认**（旧 Step1a 文案已删）。
- **一键关闭**：面板「挂断」立即挂断并关窗（popup 里 `window.close()`，被拒则原地回 idle）；标题栏「✕」直接 `closeFallback` → dispose → hangup，无确认。
- **事件流断开**：客户端自动重连（提示「事件流断开，正在重连…」）；重连失败提示「事件流连接失败，通话已结束」。重连后能不能接上原轮取决于 Host 是否仍保留该轮绑定；Host 重载必然丢。

---

## 3. 开口打断（真实麦克风 voice 模式）

**开关**：面板「允许开口打断（建议戴耳机）」，默认 ON；关闭 = P0 半双工（AI 说/想时不持麦）；**仅文字模式无麦，不显示也不生效**。另有「拾音方式：耳机（推荐）/ 外放」(`bargeMode`，默认 `headset`)。

- **触发窗口**：只有 `speaking`（正在播放）阶段能触发 barge。`thinking` / `recognizing` 时保持麦克风但不触发；此时已开口的人声会进入候选缓冲，首个音频调度后按规则继续判断（设计口径：300ms 保护窗只防**新候选**，不丢 thinking 期间已开始的真实前导——该边界行为以最终 client 代码为准）。
- **常开复用**：开启 barge 时整轮复用同一麦克风流 + AnalyserNode，不再每句重开麦；系统麦克风指示整轮亮。每段话仍用**独立的新 MediaRecorder**（见 §9 补丁），整段取全部 chunk，不 slice。
- **候选即起录（保留前置）**：VAD 第一个超阈 tick 就新建候选 recorder；确认前回落则 discard 重来；确认后沿用同一 recorder，因此句首约覆盖确认前的 ~200–350ms，另加 100ms timeslice 录音的**250ms 前置环形缓冲**；剩余口径损失约 0–50ms（50ms tick 粒度）。`[假麦已验证]`
- **阈值与确认**（常量在 `client.js` `BARGE_MODE_PARAMS`）：
  - 耳机 `headset`：阈值 `max(baseline×4, 0.03)`，连续 **5 tick（≈250ms）** 超阈确认，**首播后 300ms 保护窗**。
  - 外放 `speaker`：阈值 `max(baseline×6, 0.045)`，连续 **7 tick（≈350ms）** 确认，**首播后 500ms 保护窗**；更保守以防自听。**外放 AEC 未真机调优**，外放误触发/漏触发仍可能。`[代码已实现·待真机听感]`
- **触发后**：`epoch++` → 停全部 source（先 12ms master 淡出，再在淡出结束后 +2ms 停源）→ master gain=0 → abort 本轮 TTS/定时器 → 本轮 finalize 为 `barge_in:true, interrupted:true, barge_in_source:'voice'`，未播文本记未送达（只入插件账本/指标，不改会话正文）→ **不 `/cancel`** → 继续录音直到静音约 650ms → WAV → ASR → 新 `turnId` 调 `/say`。指标记 `t_barge_detect`、`stop_latency_ms = t_stop_done − t_barge_detect`（软件侧计时，不是声学测量）。
- **自动降级**：连续 3 次 barge 轮 ASR 为空或 `/say` 返回 `ignore` → 自动关闭 barge，提示「已自动关闭开口打断（可能自听），可手动再开」。`BARGE_FALSE_STREAK = 3`。
- **ASR → `/say` → 动作**：识别文本与仅文字输入完全同一条 Host 规则路由（§1）；说「停掉」→ terminate；「改成…」→ steer；「暂停」→ pause；「继续」→ resume；进度问句 → reply。**用户说完后回执/正文播报**会重新进入 `speaking`，此时 barge 又可触发。
- **手动「打断」/Esc**：不是 barge。`interrupt()` 停播清队列，`mayCancelRound(round)` 为真（`action` 为 `chat/steer/stop` 或 `/say` 尚未答复）才 `POST /cancel`；`reply/ignore/announce` 轮一律不 cancel。
- **指标**：`action`、`barge_in`、`barge_in_source`、`t_barge_detect`、`steer_mode`、`steer_note_reason`、`t_steer_sent`、`t_steer_ack`、`steer_confirmed`/`steer_claim_turn`（确认字段如快照未含，以最终代码为准）。
- **仍待真机**（最终验收时仍未测）：真麦端到端「说到一半开口打断 → 立刻停 → 识别完整 → steer 生效」、思考中插话、外放/耳机实际听感、外放调优、耳机蓝牙延迟。`[已实现·待真机]`

---

## 4. 暂停 / 继续 / 终止 vs steer（核心语义）

### 4.1 为什么「暂停」不是原生功能

DSH 0.3.0-rc.5 **没有原生 pause / suspend / resume-turn**：Agent 只有 `idle | running` 两态，`sessionController.prompt` 只接受 `mode:'queue'|'steer'`，`cancel` 会 abort 当前 turn 的 `AbortSignal`（工具执行/审批也会收到 abort；是否立刻停取决于工具是否响应 signal）。因此本插件定义的「暂停」是**可恢复暂停（用户态约定）**，不是冻结进程。调研与源码证据见 `_dev/pause-research.md`。

### 4.2 三种“停”不是一回事

| 说法（整句，标点/大小写不敏感） | 判定 | 主会话动作 | paused 标记 | 会通知主会话吗 |
|---|---|---|---|---|
| 暂停 / 先停一下 / 先停 / 停一停 / 停一下 / 先暂停 / 先别继续 / pause | **pause** | `cancel` 当前 turn；清本插件 pending steer | **写入**（含 `pausedAt`/停顿前快照 hint） | 否（不 prompt；`taskWatch` 删除，不触发完成回呼） |
| 终止 / 完全停 / 彻底停 / 取消 / 别做了 / 停止 / 停掉 / 停止任务 / stop / cancel（纯终止，无新指令） | **terminate** | `cancel` 当前 turn；清本插件 pending steer | **清除** | 否（不 prompt；不触发回呼） |
| 停掉，改成 X / 取消，先写 Y（终止词 + 还有实际内容） | **stop-with-instruction** | `cancel` → 清 pending steer → `queue` 新话 | 清除 | 是 —— 原话作为新指令开新 turn |
| 停 / 停吧 / 停一下 / 等等 / 等一下 / 慢着 / 先这样吧（bare 或歧义） | **ambiguous** | 不动作 | 不变 | 否；回「你是要暂停，还是完全终止？说“暂停”或“终止”。」 |
| 别停 / 不要取消 / 先别停 / 别做了吗？ / 要不要停？ | 否定保护 / 疑问 | 不动作 | 不变 | 否；回确认或轻前台 |

- **旧版 bug 已修**：Step1b 初版把「先停」放进强终止正则，导致「先停一下／先停一停／先停」被误判为 cancel+queue（原话被当成新指令投主会话）。现在 `先停*`、`暂停`、`停一下`、`停一停`、`先别继续` 归 **pause**，绝不 cancel+queue；`先停` 已从强终止词移除。**bare「停」仍只询问，不直接 cancel**。测试见 `_dev/host-test.mjs` 的分类断言（以最新测试为准）。
- 运行中无法核验 tracked turn：pause/stop-with-instruction 不执行 cancel，回 `pause-unverified` / `stop-unverified`。**纯 terminate 也要求 running + tracked turn**（`runPauseOrTerminate` 检查 `currentTurns`）。
- 终止/暂停会先 `hub.detach` 旧轮、`hub.abortBegin` 静默关闭旧轮（不向客户端广播 turn-end），并 `taskWatch.delete`；所以不会把被中止的旧轮误播成完成，也不会有回呼。
- **payload 形状**：`POST /say` 对 pause/terminate 返回 `action:'reply'` + `paused:true` / `terminated:true`；客户端当作 reply 轮播 `replyText`（`mayCancelRound` 为假 → 用户手动打断/Esc/超时都不 cancel 主任务）。resume 成功返回 `action:'chat'` + `resumed:true`，客户端按普通 chat 轮收正文。`[已验证·真机]`
- **paused 标记的清除**：除「继续」「终止」外，**新任务（`/say` chat / idle queue）、steer、handoff、resume 成功**也会清 `pausedTasks`（`runIdleQueue`、`runSteer`、`runResume` 等路径）；所以暂停后如果用户改说了新任务，旧 paused 标记不再生效，`继续` 不会去恢复旧任务。`[已验证·自动化]`

### 4.3 暂停的真实边界（必须讲清楚）

- **不是冻结**：暂停 = `cancel` 当前 turn + 记标记。正在生成的文字会以 `assistant/message {interrupted:true}` 或 `assistant/attempt` 落盘；正在跑的命令/工具收到 abort，但不保证立刻停（取决于工具是否响应 signal），等待审批会被打断。
- **已做副作用保留**：已写的文件、已跑的命令、已发的外部请求不回滚。暂停不是事务。
- **不自动续跑**：被用户取消的 turn 不满足 DSH 的失败自动续跑条件（只对 RATE_LIMIT/SERVER/TIMEOUT/TRANSPORT/EMPTY_RESPONSE/STREAM_CLOSED/INVALID_TOOL_ARGUMENTS 的失败 turn 开放），必须再发一条新消息。
- **恢复 = 新 turn**：Host 发 `queue` 新 prompt；模型看会话历史 + Host 附加的「上次停下的地方：…」提示（来自 `buildPauseHint` 的最近快照，可能不完整/有延迟），自己重新规划。**可能重做已完成的小步骤、也可能漏做**；因此 prompt 明确要求“已经完成的不要重复，未完成的继续”，但这是模型层面的软约束。
- **标记只在内存**：`pausedTasks` 是 Host 进程内 `Map`；Host 重载/DSH 重启后丢失。丢失后说「继续」→ 「现在没有暂停中的任务。」此时需重新下达原任务或说清楚要做什么。（`pendingCallbacks` 同为内存态。）
- 「继续」只在 `idle + paused` 时有效。若暂停后主会话又在跑（比如用户说了新任务），说「继续」→ 「任务正在跑着，没在暂停中。」不会插队。新任务/steer/handoff 会清 paused 标记（已从最终代码核对），因此暂停后改做新任务，旧暂停任务不会被「继续」意外拉起；想回到旧任务需重新说明。
- 恢复 prompt 发送失败：标记恢复，回 `resumeFailed`，不 500；再说一次「继续」即可。
- 说「终止」时若 paused 标记存在 → 清标记并回「好，已终止，刚才暂停的任务不会再继续。」
- **空闲 + 无暂停标记** 时说终止词 → 回「现在没有在跑的任务。」（不是「好，已终止。」）；只有 running 才回「好，已终止。」。空闲时说「暂停」→ 有标记回「已经暂停了，说“继续”就接着做。」，无标记回「现在没有在跑的任务。」；空闲时说「继续」而无标记 → 「现在没有暂停中的任务。」。
- **暂停播报（只停 TTS、任务照跑）没有做**；「暂停」永远指暂停任务（cancel+标记），不是只停播。若只想让 AI 闭嘴但任务继续，当前只能挂断（挂断不 cancel）或等它说完/手动打断（手动打断对 chat/steer/stop 轮会 cancel）。`_dev/pause-research.md` 里列的“step-gate”方案未实现，不属现有功能。

### 4.4 steer（改方向）

- 触发：running 时命中 `SAY_STEER_RE`（改成/改为/换成/换做/先别/别先/别写/别做/去做/先做/改做/转向/重来/重新做/按…来/帮我/帮忙/麻烦/请去/你去/工程师…/不要写/别再写/不要做/别继续/换个/调整成…）且未被判为控制意图/疑问/否定。规则可能误判，因此疑问句一律先拦（不 steer）。
- **生效时机**：`sessionController.prompt({mode:'steer'})` → `agent.steer` → `inbox.next-step`；在**下一个 step 边界**被 claim 后在 `user/message` 出现，模型在该步看到新指令。不会中断正在进行的生成或工具调用。若在最后一步之后才到，DSH 会在下一 turn 首步 claim（不是同轮改向，但会生效）。
- **回执**：`action:'steer'` 返回后，客户端本地先入队回执「收到，改这个。」并播放（不依赖主会话）；字幕注记「已插话（steer）：<原话>」。回执播完**不代表** steer 已生效。Host 确认被消费时会额外广播 `note{reason:'steer-confirmed', text:'收到，按你说的改。', claimedTurn}`——这条 note 在客户端只作字幕注记（更新 `round.note`、`steer_note_reason`、`steer_confirmed`、`steer_claim_turn`），不另入 TTS 队列；本地已播的回执仍是「收到，改这个。」。
- **确认（消费）**：Host 在 `agent/inbox/claimed` 的 `message.source.rpcId` 或 `user/message.source.rpcId` 等于该 steer 的 `requestId` 时确认；`markSteerClaimed` 记 `claimedTurn` 并广播 `note {reason:'steer-confirmed', turnId, requestId, claimedTurn, text:'收到，按你说的改。'}`。客户端收到后进入“已确认等正文”状态：不再用 30s 短 tail 提前收轮，等待上限 `STEER_CONFIRMED_TAIL_MS = 600000`（10 分钟）直到正文/`turn-end`。**未确认时** `STEER_TAIL_MS = 30000`：30s 内没有任何 Host 事件才按回执-only 收尾；期间 text/turn-end/note 正常并入。指标新增 `steer_confirmed:true`、`steer_claim_turn`（字符串）、`steer_note_reason:'steer-confirmed'`、`steer_mode`、`t_steer_sent`、`t_steer_ack`。
- **steer 文本闸门（最终版修复，真机验证）**：`hub` entry 增加 `steerGate: null | 'waiting' | 'claimed'`。`runSteer` 建/复用 entry 时置 `'waiting'`；未 claim 前 `onStart`/`onChunk` 一律丢弃文本（`if (entry.steerGate) return false`）——**改向前的旧 step / 旧长稿不会再被转发到本轮**；claim 时（`inbox/claimed` 或 `user/message`）`hub.steerClaimed()` 置 `'claimed'`，该 turn 的**下一个 `start`** 才打开闸门并锁存新 step 的 `attemptId`，此后只转发新 step 的文本；`turn/end` 收轮。claim 前被丢弃的文本是用户改向前的旧内容，不应计为本轮结果。`[已验证·真机 + 自动化]`
- **未消费补发**：若该轮 `turn/end` 时仍 pending：先核对会话日志与 live inbox（`pendingInput` 里是否还有该 rpcId）；**确认原消息既未被 claim 也不在 inbox 且日志无 user/message** → 才用**新 requestId、同 turnId、`mode:'queue'`** 补发一次，广播 `note`「刚赶上任务结束，已把你这句作为新指令投进去」（`recovered`）。无法确认 → **不重发**，`note`「没确认到是否生效，请再说一次」（`unknown`）。补发失败 → `resend-failed` note。`/status` 的 `steerStats{confirmed,recovered,unknown,resendFailed}` 计数。
- **只执行一次与最终真机证据**：正常确认路径不会补发；验收看同 rpcId 的 `user/message` 恰好 1 次、`steerStats.recovered` 不增、`pendingSteers` 回 0。**2026-12-26 15:0x 真机**：主界面 composer 起 1500 字长任务，运行中文本发「改成只写三句话介绍苏州。」→ 小窗先播回执、不再转发改向前旧长稿；随后收到改写后三句正文（`assistant_text_len=151`），播完自动 finalize；metrics `action:'steer', steer_mode:'steer', steer_confirmed:true, steer_claim_turn:5, steer_note_reason:'steer-confirmed', t_turn_end≠null, t_play_end≠null, error:null`。修复前无闸门时旧长稿 1784 字也会塞进 steer 轮（约 7 分钟才结束），已由闸门解决。`_dev/steer-audit.md` 的 P1-A/B/C/E 修复均已并入最终版。`[已验证·真机]`
- **steer 后立刻终止**：terminate/pause 会 `cancel` → `clearInboxSteeringForStop` 移除本插件 pending steering（`updateQueue remove`）并清 `pendingSteers`，随后不 queue（pause/terminate）或 queue 新话（stop-with-instruction）——旧 steer 不会跟着新 turn 跑（Step1b 审计 P1-C 的修复）。若 IDE/其它端也在发 steer，只清本插件 rpcId 的项。

---

## 5. 进度查询

- **触发**：running（`sessionController.state().running` 为真）且命中 `SAY_PROGRESS_RE` 且不是短确认、不是控制意图（顺序：ack → 问句中的 progress / 控制意图 → …；问句含进度词仍按 progress 处理）。
- **不碰主会话**：不 steer、不 cancel、不 queue；主会话日志不会多出这条进度问句（验收时核对提问窗口内主会话无新增 user/message / turn）。客户端 `round.action='reply'`，`mayCancelRound` 为假，Esc/超时/手动打断都不 cancel。
- **快照**（`buildProgressSnapshot`，只读）：`sessions.get(sessionId).readEvents(最近 400 条)` + `currentTurns`/`runningSince` + `state.queue`/`pendingInput` 计数 + 当前流式文本（`streamTextBySession` 有界）。派生事实（`deriveProgressFacts`）：当前 turn、已用时、当前 step、是否在 step、工具调用次数、最近若干工具（name + arguments 摘要 target≤60）、最近可见助手文字（≤200 字左右）。没有数据就不编。
- **检查会话**：`progressProbeSessionId` 默认 `session-739fa6e9-6c83-496c-8f2e-94d8f66fbb0e`（「语音测试」）；若 main 就是它，走后备（`FALLBACK_PROGRESS_PROBE_SESSION_ID` =「语音轻聊」`session-dbbe59eb-4733-4f5f-ba87-51f914807d09`）或直接快照兜底。Host 把快照写成一段提示，交给检查会话用**1–2 句口语**回答（≤160 字），作为 `{action:'reply', replyText, progress:true}` 返回，客户端 TTS 播报。**注意**：这与轻前台默认会话（「语音轻聊」）是两个独立用途；默认配置与 QA 建议（把默认 probe 改轻聊）不同，是否改由后续配置/代码决定——以 `/status` 与代码常量为准。
- **串行与超时**：probe 链一次一个，默认 9s（`progressProbeTimeoutMs`）；超时/空/失败 → Host 用快照拼兜底短句（含用时/最近工具/排队数，如「还在跑，已经 N 秒了；完成后回你。」或含最近工具的版本）；`/status.progressProbe`（`total/agentOk/fallback/timeout/lastMs/lastOk/lastSource`）可看。
- **代价与坑**：每次进度查询都会往检查会话追加一段数百字提示，长通话多次查询会累积上下文、变慢；超时后旧请求可能仍留在检查会话队列（`_dev/qa-v2.md` P1，后续修复以最终 Host 为准）。连续问会最坏 N×9s。
- 真机证据：11:52 文本「进度怎样？」由「语音轻聊」检查 agent 回答真实快照，主会话未被打扰（`P1-Step1b-补丁-交付说明.md` §5）。真麦进度查询仍待端到端确认。`[已实现+1次文本真机]`

---

## 6. 任务完成回呼 / 响铃（`[已验证·自动化 / 未真机]`）

**口径（已定）**：只对**语音发起**的主会话任务（`recordTaskWatch`：`/say` 的 chat、steer、stop-with-instruction、resume 新轮）跟踪；每主会话只保留**最新一个** watch；TTL 20 分钟（`WATCH_TTL_MS`）。一个 watch 绑定 `turnId`/`requestId`/main turn；`turn/end` 到来且其 turn 等于 watch.turn 时结算。
- **有活跃通话**（该主会话 `/events` 有订阅者）：结果直接走事件流正常播报，**不进 pending**。
- **无活跃通话**（已挂断/关小窗）：`recordPendingIfNeeded` 写入 `pendingCallbacks`（**仅内存，不落盘**；Host 重载/DSH 重启即丢）；每会话最多 5 条（超出丢最旧）；同 turn 不重复入队。**暂停/终止**会删除 watch，不会产生完成回呼。
- **状态映射**（`pendingStatusForReason`）：`completed`→`done`；`aborted/interrupted/forked`→`interrupted`；`error`→`error`；`blocked/max-tokens`→`failed`；未知按关键字归类。`paused` 不产生 pending。
- **摘要**：已定口径 = 取**实际结果/状态/附件**（有附件/文件/链接时提示去主会话看），**不得把“回复前两句”当完成**；摘要 ≤120 字的目标（当前 Host 截 160 字符）。
  - 最终 Host（`index.js` 15:09，MD5 `C0B948E7…`）实际：`summary` = 状态 → `done` 时取该轮最近可见助手文本扁平化后 `slice(0,160)`（空则「任务已完成。」）；`interrupted` →「任务已中断。」；`error`→「任务出错了，详情在主会话。」；其他→「任务没有完成，详情在主会话。」。**未取前两句**；但**附件/链接提炼尚未落地**（最终代码中未见 attachments 处理）——这是已知缺口，不是已验证能力。
- **主窗回铃卡片**（client `ringBoard`，5s 轮询 `GET /voice-call/pending?sessionId=…`）：仅当当前 dock 会话有 pending **且无通话小窗/悬浮窗活跃**（`ringingAllowed = sessionId && !callWindows.isActive()`）时显示；标题「任务完成 · 语音回铃」，显示状态 + 摘要（预览约 60 字，可展开全部，>1 条显示「另有 {n} 条」）；按钮 **「接听」** → `callWindows.open('voice', sid)` 打开语音通话（引擎启动后自己拉 pending、先 ack 再播报，然后进入听）；**「忽略」** → `POST /pending/ack {ids}` 并清空卡片。**不 POST /cancel。**
- **下次接通先播报**：引擎进入 `listening` 后调 `announcePending()`：`GET /pending` → 若此时正在轮次中或不在 listening 则留给下次（不丢）；否则**先 ack ids** 保证至多播一次 → 拼合并文案「刚才的任务完成了：{summary}」（失败/中断/出错用对应前缀，多条用「；」连接）→ 走 reply 样式本地轮（`action='reply'`、不 `/say`、不 cancel）TTS 播放 → 播完回听。`mode:'announce'` 只进指标，不投主会话。**若用户已经在说话，不抢播**，留待下次。
- **验证状态**：后端 pending 生成 / `GET /pending` / `POST /pending/ack` 与客户端回铃卡片 UI 目前**只通过桩测试**；「卡片出现 → 接听 → 接通先播报 → 忽略」整条链路**未真机验证**（最终验收时主人尚未测；交付方明确列为未真机）。`_dev/qa-v2.md` 对 probe/回呼链路的 P1 意见以最终修复为准。
- **未做/细节**：多条任务并发（只跟踪每会话最新一个 watch）；来电铃声/系统通知/勿扰/多会话统一收件箱；回铃卡片在不同会话/缩放下的观感；忽略后是否保留记录（当前 ack=移除）；已读幂等跨 `announcePending` 并发的极端竞态。

---

## 7. 语速、整句缓冲与音质

- **语速档位**：面板「语速」行 `0.85× / 1.0× / 1.15× / 1.25× / 1.5×`；默认 **1.0×**；Host 允许 0.8–1.5（clamp；非法 400）；当前档高亮；提示「仅影响播放快慢，音高会随速度略变」。
- **生效**：每句**首次调度**时锁定该句 `playbackRate`（同句不变）；已排程/正在播的句不变；改了以后**下一句/下一轮**用新速率；短回执、公告、仅文字同样生效。跨通话持久化在 **`D:/DSH-XI/voice-call/settings.json`**（`{"speechRate": 1}`，当前值 1.0）。读 `GET /voice-call/settings`；写 `POST /voice-call/settings {speechRate}`（POST 失败仍本地生效，每通最多提示一次）。指标 `speech_rate` 是本轮首句锁定值；中途改档记 `speech_rate_changed:true`。
- **音高**：用 `AudioBufferSourceNode.playbackRate` 实现，加速会升调、减速会降调——`保调`未做，后续可换时间伸缩。1.5× 真机听感未人耳确认。`[待真机听感]`
- **整句缓冲（炸音修复，2026-12-26 14:28 真机确认）**：旧实现按 200ms 网络块/1s 聚合块分段排程，句内接缝不连续，在重音处出现「滴/炸音」。现 `fetchTts` 累积**整句所有 PCM** 到句子完成（`done`）后合并成一个 `Float32Array`、每句一个 `AudioBufferSource` + 一个 gain 节点，一次性排程；句首 5ms 淡入、句尾 5ms 淡出。`pendingPcm`/聚合/欠载提前 flush 的旧逻辑已移除。**句内不再分块**。
- **代价**：首音变晚——要等整句合成完。真机「好，再听一遍：想聊点什么？」：模型首字 2197ms、TTS 首帧 991ms、**首音 4315ms**、播放 2942ms（整句合成墙钟约 1168ms）。若以后优化，应做保音质平滑衔接/交叉淡化的大块流式，不要恢复小块硬接。`t_first_tts_frame` 仍是首个网络 chunk 到达时刻，`t_play_start` 含整句等待。
- **停播淡出**：barge / 手动打断 / 挂断 / 超时统一先对 master gain 做 **12ms** 淡出，并在淡出结束后 **2ms** 再停源；挂断等 40ms 让淡出走完再关 AudioContext。句间不再用旧的 200ms 帧边界做硬切。
- **TTS 抓包诊断**：仅当 sentinel `_dev/TTS_CAPTURE_ON` 存在时 Host 才抓 `/tts` 原始 PCM 到 `_dev/tts-capture/`（manifest + 音频）；**默认关闭、无 sentinel 时零 IO/零分配**。当前快照：sentinel 不存在、目录不存在。要再用：先挂断 → `New-Item D:\DSH-XI\voice-call\_dev\TTS_CAPTURE_ON` → 重载 Host（通话中禁止）→ 复现 → **关闭：删 sentinel 并清 `_dev/tts-capture/*` → 再重载**。抓包是临时诊断数据，勿长期保留。
- **通话中不要重载 Host**（整句缓冲实验期间的真实教训：主人已拨通后重载 Host → 该次通话卡「思考中」无声音）。

---

## 8. 状态机 / 关键文件 / 端点 / 配置 / 存储与隐私

### 8.1 状态机（概念）

```
Host（每主会话）:
  idle ──/say 任务词/chat/stop+指令/resume──▶ running(turn tracked)
  running ──steer──────────────▶ running（同一 turn；下个 step claim）
  running ──terminate──────────▶ idle（cancel；清 paused；不 prompt）
  running ──pause──────────────▶ idle + pausedTasks 标记
  idle+paused ──resume─────────▶ running（新 turn；清标记）
  idle+paused ──terminate──────▶ idle（清标记）
  running ──turn/end 完成且无 /events 订阅──▶ pendingCallbacks（内存）──接听/下次接通──▶ announce ──▶ listening

Client（一轮）:
  idle ──打开小窗(voice/debug)──▶ listening ⇄ recording ──静音650ms──▶ recognizing ──ASR──▶ thinking(/say)
  thinking ──text/turn-end──▶ speaking（整句合成后播放）──播完且轮结束──▶ listening
  thinking/speaking ──barge(voice, speaking only)──▶ listening（停播；新话再走 ASR→/say）
  speaking ──手动打断/Esc──▶ listening（条件性 POST /cancel）
  任意 ──挂断/✕/pagehide──▶ idle（停麦停播；绝不 cancel）
  pending ──引擎进入 listening 且空闲──▶ announce（reply 本地轮）──▶ listening
```

- **VAD 模式**：`listen | barge | capture`。`bargeEnabled` 默认 true（voice 模式）；`noMic`（debug）不触发。
- **Host 侧关键结构**：`hub`（active turn 关联/adopt/attach/detach/abortBegin；`start` 绑定 turn+attemptId；`chunk`/`turn-end` 按 attemptId/turnId 转发；`attach` 供 running 时 `/say`）；`currentTurns`/`runningSince`；`pendingSteers`（requestId → 记录）；`sideAsks`（probe/front，按 rpcId→claimed turn→attempt 匹配）；`taskWatch`；`pendingCallbacks`；`pausedTasks`；`progressProbeStats`/`frontDeskStats`。
- **客户端关键**：`VoiceCallEngine`（start/eventsLoop/openMic/VAD/fetchTts/runPump/schedulePcm/interrupt/hangup/dispose/announcePending/setBargeMode/setSpeechRate/timeoutRound/mayCancelRound）；`VoiceCallDock`；`VoiceCallFloatHost`；`ringBoard`；`callWindows`。

### 8.2 关键文件（均在 `D:\DSH-XI\voice-call\`，另注明者除外）

| 路径 | 作用 | 是否进 bundle `files` |
|---|---|---|
| `index.js` | Host：路由、`/say` 分类、pause/resume/terminate、steer 确认/补发、进度快照+检查会话、轻前台、回呼 pending、ASR/TTS 代理、metrics/settings、TTS 抓包 | 是 |
| `client.js` | Client：dock、悬浮窗/最小化/位置记忆、通话引擎、VAD/barge/speaker、整句缓冲、语速、回铃卡片、pending announce、指标上报 | 是 |
| `cordis.patch.yml` | bundle 的 loader patch（注册插件行） | 是 |
| `locale/*.json`、`icon.svg` | 显示元数据/图标 | 是 |
| `docs/DETAIL.md` | 插件详情页（含 P1 更新指针） | 是 |
| `README.md` | P0 交付历史 + 顶部 P1 指针（历史实测数据以它为准） | 是 |
| `VOICE-CALL-GUIDE.md`（本文件） | 权威手册 | 是（新增） |
| `skill/voice-call-ops/SKILL.md` | 精简 DSH 技能（分发副本） | 是（新增） |
| `settings.json` | 语速持久化（`{"speechRate":1}`） | 否（运行期数据） |
| `metrics.jsonl` | 指标（默认无正文；快照时 51 条） | 否 |
| `P1-*.md`、`DESIGN.md`、`_dev/` | 设计/交付/调研/测试/备份/归档指标/抓包 | 否 |
| `D:\DSH-XI\voice-call\_dev\metrics-p0-with-text.jsonl` | **旧 P0 含正文指标归档（62,617 B）**，勿放回默认路径 | 否 |
| `_dev/pause-research.md`、`_dev/steer-audit.md`、`_dev/qa-v2.md`、`_dev/pip-spike.md` | 暂停能力调研、steer 审查、QA、OS 小窗调研 | 否 |
| `_dev/host-test.mjs`、`_dev/client-*.mjs`、`_dev/last-test.log` | 桩/回归测试（快照前一次全过：host 79+，client 各套断言全过；以最新 `last-test.log` 为准） | 否 |
| 运行期用户技能 `%USERPROFILE%\.dsh\skills\voice-call-ops\SKILL.md` | 新会话自动技能目录发现（见 §9） | 环境安装，非 bundle |

### 8.3 HTTP 端点（前缀 `/voice-call`，同源鉴权；桌面端页面由主进程注入私有 Cookie，外部浏览器直连 401）

| 方法/路径 | 用途 / 关键入参 |
|---|---|
| `GET /status` | 运行态：`trackedTurns`、`pendingSteers`、`steerStats`、`progressProbe`、`frontDesk`、`storeText`、`settingsFile` 等（排障首选，具体字段以当前实现为准） |
| `GET /events?sessionId=…` | NDJSON 事件流（text/turn-end/note 等）；`turn/end` 的 `reason` 现为**字符串**（`completed`/`aborted`/`error`/…；`turnEndReasonKind` 兼容旧对象形状）；挂断时 client 关闭 → 决定是否进入回呼 pending |
| `POST /chat` | 旧入口：`queue` 一轮（保留兼容；当前语音/文字输入主要走 `/say`） |
| `POST /say` | `{sessionId, text, turnId}` → 规则路由；返回 `action` ∈ `chat/steer/stop/pause/resume/terminate/reply/ignore`（实际 JSON：pause/terminate 为 `action:'reply'`+`paused/terminated`；resume 为 `action:'chat'`+`resumed`），以及 `replyText`/`requestId`/`t_sent`/`progress`/`frontDesk`/`handoff` 等 |
| `POST /cancel` | `{sessionId}` → `sessionController.cancel`（仅手动打断/旧逻辑；挂断不调；120s 超时不调） |
| `POST /asr?language=…` | 原始 WAV → `speechToText.transcribe` |
| `POST /tts` | `{text}` → `application/octet-stream` 24kHz PCM s16le 单声道，200ms 重切帧（`x-sample-rate`）；瞬态失败重试 1 次（仅已写字节前） |
| `GET /metrics?limit=N` | 最近记录 + nearest-rank P50/P95 汇总 |
| `POST /metrics` | 客户端每轮追加一行 JSONL（Host 按 `storeText` 清洗正文） |
| `GET /settings` / `POST /settings` | 读/写 `speechRate`（`{speechRate}`） |
| `GET /pending?sessionId=…` | 该主会话 pending 摘要：`{id, sessionId, turnId, ts, status, summary}`（仅内存） |
| `POST /pending/ack` | `{ids:[…]}` 或 `{sessionId, all:true}` → 移除 pending（接听播报前或忽略时） |

### 8.4 Host 配置（bundle 行的 `config`）

| 键 | 默认 | 说明 |
|---|---|---|
| `metricsFile` | `D:/DSH-XI/voice-call/metrics.jsonl` | 指标 JSONL 路径（**绝对路径**，新设备/换目录需改） |
| `settingsFile` | `D:/DSH-XI/voice-call/settings.json` | 语速持久化路径（绝对） |
| `storeText` | `false`（仅 `=== true` 开） | 是否落盘正文（临时排障用） |
| `ttsFrameMs` | `200` | `/tts` 分帧（最大 2000） |
| `turnTimeoutMs` | `90000` | Host 侧轮超时（秒级兜底；以当前实现为准） |
| `progressProbeSessionId` | `session-739fa6e9-6c83-496c-8f2e-94d8f66fbb0e`（「语音测试」） | 进度检查会话；**机器相关**，换机会话 id 必须重配或走兜底 |
| `progressProbeTimeoutMs` | `9000` | 检查 agent 超时 → 快照兜底 |
| `frontDeskSessionId` | `session-dbbe59eb-4733-4f5f-ba87-51f914807d09`（「语音轻聊」） | 轻前台会话；**机器相关** |
| `frontDeskTimeoutMs` | `9000` | 轻前台超时 → Host 兜底 |
| `ttsCaptureSentinel` | `…/_dev/TTS_CAPTURE_ON`（代码默认） | TTS 抓包开关文件；不存在则零副作用 |
| `ttsCaptureDir` | `…/_dev/tts-capture`（代码默认） | 抓包输出目录 |

> 配置的查看/修改入口是 profile 的 loader patch（`cordis.patch.yml` 或插件管理器的配置层），由安装者维护；本手册不指导改 profile 文件，只列键名与默认值。

### 8.5 存储与隐私

- **指标默认无正文**：`storeText=false` 时 Host 落盘前剥掉 `user_text`/`assistant_text`/`undelivered_text` 及任何顶层正文字段（含 `*_summary` 等）保留：`*_len`、`text_hash`（sha256(user+assistant) 前 16 hex，仅对账）、时间戳/派生时长、`mode`、`action`、`barge_in*`、`steer_*`、`speech_rate`、`hangup`、`interrupted`、`undelivered_chars`、`error`（≤120 字）等。快照实测最近 3 条无 `user_text`/`assistant_text`。`storeText=true` 仅本地排障：user≤80、assistant≤2000、undelivered≤500。
- **旧 P0 含正文指标已归档**：`_dev/metrics-p0-with-text.jsonl`（54 条，62,617 B；另有 `_dev/metrics-p1a-test.jsonl` 等历史文件）。默认 `metrics.jsonl` 已重建为 P1 口径（快照 51 条）。归档文件属隐私数据，不要进 `files`、不要上传；不需要可删。
- **`settings.json`**：仅语速（当前 `{"speechRate": 1}`）。
- **pending 摘要与 paused 标记**：**只在 Host 内存**，不落盘、不进指标、不写会话日志；Host 重载/DSH 重启即丢；pending 每会话最多 5 条、watch TTL 20 分钟。
- **抓包**：sentinel 存在才临时写 `_dev/tts-capture/`（原始音频，含语音内容）；用完删除。当前无 sentinel、无目录。
- **麦克风/音频**：只在通话期间开麦（voice 模式；barge ON 时整轮常开）；录音仅在内存中解码/重采样为 WAV 送 Host ASR，用完即丢，不保存音频文件。ASR/TTS 全在 Host 调现有 DeepSeek 语音服务（`speechToText`/`textToSpeech`）；**Key 不进 client**。
- **会话正文**：语音转写文本按 DSH 正常用户消息进入主会话或检查/前台会话；`@@HANDOFF@@` 仅在轻前台会话内由 Host 解析；插话/停止回执是本地 TTS 文本，不写入会话（steer 原话本身会作为 steer 用户消息落主会话；stop-with-instruction 原话作为新 queue 用户消息落主会话；resume 的「继续刚才暂停的任务…」作为用户消息落主会话；纯 terminate/pause 不发消息）。

---

## 9. 新会话 / 新设备如何看到并学习（DSH 技能发现机制与安装）

### 9.1 DSH 如何发现本地技能（已从安装源核对）

1. 安装的 `dsh-base` bundle（`D:\DSH\resources\app.asar` 内 `dsh/node_modules/@deepseek-ai/dsh-base/cordis.patch.yml`）挂载了 `id: skill`（`@deepseek-ai/dsh-skill`）、`id: skill-filesystem`（`@deepseek-ai/dsh-skill-filesystem`）、`id: tool-skill`（`@deepseek-ai/dsh-tool-skill`）。
2. `dsh-skill-filesystem/README.zh.md` 的「根目录与优先级」表：`user-dsh`（rank 400）= **`<dshHome>/skills`**；项目级为 `<projectRoot>/.dsh/skills`（rank 100）与 `<projectRoot>/.agents/skills`（200）；另有 `~/.agents/skills`（500）。`dshHome` 默认 `$DSH_HOME` 或 `~/.dsh`。本机 `$env:DSH_HOME = C:\Users\coronest\.dsh`，所以**用户级技能目录 = `C:\Users\coronest\.dsh\skills\`**。
3. 发现深度只有一层：`<root>/<name>/SKILL.md` 目录 bundle 或 `<root>/<name>.md` 平铺文件；不递归 `**/SKILL.md`。frontmatter 必填 `name`（kebab-case）与 `description`，可选 `whenToUse`、`metadata`、`disable-model-invocation`（true 则模型不可见）、`user-invocable`、`user-invocable` 等。
4. **热发现**：文档明确“新增、改名或删除 skill 无需重启即可到达 agent”；被监视的根在 skill 新增/改名/删除/`SKILL.md` 变更时使提供方失效，**在下一个模型步骤触发目录刷新**（编辑正文不需重新发现；编辑 frontmatter 需）。已存在的会话可能以“替换目录”方式在请求历史里看到新技能；**新会话**在初始目录中列出。
5. 仅把技能放进 bundle 的 `skill/` 目录**不会自动被发现**（除非在 profile 配置 `bundledSkillDir` 或 `customSkillDirs` 指向它）。所以：bundle 里放一份用于分发/安装；**运行机必须复制到 `%USERPROFILE%\.dsh\skills\voice-call-ops\SKILL.md`**。

### 9.2 本机已做的安装（本轮，新文件，未动别人已有文件）

- 新建 `C:\Users\coronest\.dsh\skills\voice-call-ops\SKILL.md`（源文件同 `D:\DSH-XI\voice-call\skill\voice-call-ops\SKILL.md`，内容一致）。
- 校验：`Test-Path` 为 True；frontmatter `name: voice-call-ops`、`description` 非空；目录直属一层 `voice-call-ops/SKILL.md`。**未安装/重载插件、未重启 DSH、未用 CUA。**
- **已观测到的证据（2026-12-26 14:57，本轮）**：安装文件后**无需重启/重载**，正在运行的本会话在下一个模型步骤收到 DSH 替换后的 available skills 目录，其中已列出 `voice-call-ops`（描述以“本机装有 DSH 语音通话插件…”开头，与该文件 frontmatter 一致）。这证明 `$DSH_HOME/skills` 的 `dsh-skill-filesystem` 热发现路径生效，新会话的初始目录同样会包含它。
- **如何确认（复验）**：开一个**新会话**，看初始技能目录（system 提供的 available skills 列表）中是否出现 `voice-call-ops`；让 Agent 调 `skill('voice-call-ops')` 应返回其正文，正文内含指向本手册的绝对路径。若没有：核对 `DSH_HOME` 是否为 `C:\Users\coronest\.dsh`、文件名与 frontmatter 是否合法（YAML、name kebab-case、description 非空）、是否误放到嵌套目录；再检查 profile 是否禁用了 skill-filesystem 或在配置里改了 `dshHome`/`includeDefaultRoots`（本机 profile 的 `cordis.patch.yml` 未见此类覆盖，base bundle 默认挂载）。本轮未另开新会话做“新会话初始目录”的独立观测（本会话替换目录已观察到）；机制证据为上述安装源文档、base bundle 挂载与本次目录刷新。

### 9.3 新设备安装步骤（摘要）

1. 准备 DSH 0.3.0-rc.5 桌面端与可用语音服务（Read aloud / Voice input 对应的 `textToSpeech` / `speechToText`；无服务时面板报错但不崩）。复制整个 `voice-call` bundle 目录到新机（例如 `D:\DSH-XI\voice-call\`；`_dev/`、`metrics*.jsonl`、`settings.json` 可不复制，避免带入本机隐私/会话 id）。
2. 安装 bundle：`plugin_manager install_bundle` target=该目录（或 GUI 插件管理器本地安装）→ 确认 `enabled:true`、`application: applied`；无需构建脚本；零新增 npm 依赖。装完**先不要在有通话时重载**。
3. 安装技能：把 `skill\voice-call-ops\` 目录复制到 `%USERPROFILE%\.dsh\skills\voice-call-ops\`（即 `$DSH_HOME\skills\...`）；若只想让某项目可见，可放 `<项目根>\.dsh\skills\voice-call-ops\`。无需重启（watcher 热发现）；新会话自动列出。是否另需配置取决于该机是否覆盖了 skill 根；默认不需。
4. 配置路径与会话：默认 `metricsFile`/`settingsFile` 是绝对路径 `D:/DSH-XI/voice-call/...`——新机若目录不同，需在插件行 config 指向新路径；`progressProbeSessionId`/`frontDeskSessionId` 是本机会话 id，换机后要按新机会话重配（否则会走兜底/失败兜底，功能不崩但体验降级）。
5. 启动/重载（确认无通话）→ 在目标会话点 dock「语音通话」/「仅文字测试」→ 看悬浮窗、提示文案、系统麦克风指示；发一句「你好」或文字测试确认 `/say`→TTS→播放→回听。
6. 新会话里让 Agent 加载 `voice-call-ops` 技能并读本手册；`GET /voice-call/status`（在同源页面/凭据下）看 `trackedTurns`/`pendingSteers`/`steerStats`/`progressProbe`。注意桌面端外部浏览器直连会 401，属预期。

---

## 10. 验收清单与排查

### 10.1 最小真机验收（建议顺序；仅用文本/真麦均可）

| # | 操作 | 期望 |
|---|---|---|
| 1 | 空闲发「你好」/任务词 | 闲聊 → 轻前台 `reply` 播报；任务词 → `chat` 进主会话；无正文错误 |
| 2 | 长任务运行中发「改成只写三句话」 | `/say` 返回 `action:'steer'`；听到「收到，改这个。」；随后（下一步）听到改写正文；`/status.steerStats.confirmed` +1；日志同 rpcId `user/message` 恰好 1 次 |
| 3 | 长任务中发「暂停」 | 立刻停（cancel）；回「好，已暂停…」；主会话日志旧 turn `turn/end {reason:{kind:'aborted'}}`；无新 user/message；无回呼卡片 |
| 4 | 紧接着发「继续」 | 新 turn `user/message` 含「继续刚才暂停的任务…」；模型继续；`/status` 不再有 paused 标记/`currentTurns` 递增 |
| 5 | 长任务中发「终止」 | 停 + 回「好，已终止。」；无新 prompt；之后无新工具调用；若之前暂停过则提示不会再继续 |
| 6 | 长任务中发「停掉，改成…」 | 旧 turn aborted；未消费 steer 被清；新 turn 只含该新指令；正文在新 turn 下播报 |
| 7 | 运行中说 bare「停」/「停一下」/「别做了吗？」 | 只询问「你是要暂停，还是完全终止？」；任务继续；日志无 cancel |
| 8 | 运行中说「进度怎样？」 | 主会话无新增 user/message/turn；听到检查 agent 的口语回复或兜底；期间 Esc/超时不 cancel 主任务（`action:'reply', progress:true`） |
| 9 | 运行中说「嗯」 | `action:'ignore'`；无 TTS、无 prompt、/status 不变 |
| 10 | 长任务中挂断/关小窗（✕） | 小窗立即关（无确认）、麦克风停、无 `POST /cancel`；任务继续；完成后无活跃通话 → 主窗出现回铃卡片；点「接听」→ 接通先播报摘要；点「忽略」→ 卡片消失、不再播 |
| 11 | 长任务 >120s 持续输出 | 客户端不因超时发 `/cancel`（旧 P1-D 已修）；只有手动打断/Esc 才 cancel |
| 12 | 真麦：趁 AI 长回复说到一半开口「暂停」/「改成…」 | 立刻停播（听感无爆音）；录到完整句首；识别→`/say`→回执；新话生效；不 cancel 主任务；连说 3 次空/嗯后 barge 自动关闭并提示 |
| 13 | 语速切 1.5×，下一句 | 下一句变快、音高略升（待听感确认）；`settings.json` 变 1.5；新通话仍 1.5；切回 1.0× |
| 14 | 看 `metrics.jsonl` | 每轮一行，无 `user_text`/`assistant_text`；有 `*_len`/`text_hash`/`action`/`speech_rate` 等 |

桩测试（开发/运维）：用 Node v24（如 `D:\T&T VC\node.exe` 或 `C:\Users\coronest\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`）：
`node --check index.js`、`node --check client.js`、`node _dev\host-test.mjs`、`node _dev\client-split-test.mjs`、`client-engine-test.mjs`、`client-mic-test.mjs`、`client-rate-test.mjs`、`client-barge-test.mjs`、`client-render-test.mjs`。均为桩环境（fake HTTP/假麦/假 React），**不替代真机**；并行改动期间先冻结文件再跑，避免中间态（`_dev/qa-v2.md` 记录的 14:35 中间态失败）。快照前一次记录：host 79 passed、client split 100 / engine 97 / mic 72 / rate 56 / render 117 / barge 181 断言全过（见 `_dev/qa-v2.md`；最新以 `_dev/last-test.log` 为准）。

### 10.2 排查表

| 现象 | 先看 / 处置 |
|---|---|
| 通话卡「思考中」无声音、持续不动 | 是否在通话中重载过 Host / Host 崩溃重启？→ 挂断重拨（Host 重载丢了 turn 绑定）；查 `/status` `trackedTurns`、`pendingSteers`；不要在通话中重载 |
| AI 说话有「滴/炸音」 | 确认运行的是整句缓冲版 client（浏览器缓存/HMR 是否更新；重开小窗或刷新）；用 `_dev/TTS_CAPTURE_ON` 抓包确认源 PCM 无问题（用完删）；不要回退到小块流式 |
| 应该暂停却直接终止 / 说「先停一下」任务被取消 | 旧版 bug；确认已运行包含 pause 分类的新 Host（`classifySay` 返回 `pause`），`/status` 应有相关状态；测试 `先停一下` 应回「好，已暂停…」 |
| 暂停后说「继续」没反应 | ① 是否在暂停后又有新任务在跑（回「任务正在跑着…」）② Host 是否重载过（paused 标记内存丢，回「现在没有暂停中的任务」）③ prompt 失败（回「刚才没能接着发出去…」，再说一次） |
| 说了 steer 只听到回执、没有改写正文 | 查 `/status.steerStats` 与主会话日志：同 requestId 的 `user/message` 是否出现、在哪个 step；是否在最后一步之后才到（下一 turn 才生效）；client 是否在 30s tail 前提前收轮（应等 confirmed/10min）；看 metrics `steer_mode`/`steer_note_reason`/`steer_confirmed` |
| 进度回答来自错误会话 / 污染测试会话 | 检查 `progressProbeSessionId`（默认语音测试）与 `frontDeskSessionId`（默认语音轻聊）；主会话等于 probe 时走后备/兜底；每次查询会往 probe 会话追加提示，长通话可考虑更换/重建 probe 会话 |
| 回铃卡片不出现 | 只对**语音发起**的主会话任务；必须当前 dock 会话就是该主会话；完成时无 `/events` 订阅才入 pending；Host 重载后 pending/watch 全丢；watch TTL 20 分钟；最多 5 条；5s 轮询 |
| 回铃卡片出现但点接听没播报 | 接通后引擎需处于 listening 且无轮次；确认 ack 先于播报（至多一次）、如果当时用户已在说话会留到下次；查 `/pending?sessionId=` 与 metrics `mode:'announce'` |
| `metrics.jsonl` 出现正文 | 是否配置 `storeText:true`；临时排障后改回 false；旧含正文归档是否被误放回默认路径 |
| 改语速没生效 / 报 400 | 只影响**下一句/下一轮**；值需在 0.8–1.5；面板档位 `[0.85,1.0,1.15,1.25,1.5]`；`POST /settings` 失败仍本地生效并提示一次；查 `settings.json` 与 `/status.settingsFile` |
| 回铃/风格/测试会话污染 | 「语音轻聊」「语音测试」有历史测试留痕；检查会话每查一次进度会追加 prompt，可换 probe 会话或清会话（由主人决定，勿擅删） |
| 新会话技能目录没有 `voice-call-ops` | 见 §9.2；核对 `%USERPROFILE%\.dsh\skills\voice-call-ops\SKILL.md` 是否存在、frontmatter、`DSH_HOME`、是否被 `disable-model-invocation` 排除；新会话才保证初始目录，老会话等下一模型步骤 |
| 插件没加载/报错 | 看插件管理器状态与 DSH 日志；DSH 升级后可能需适配（0.3.0-rc.5）；`plugin_manager` 安装结果应 `application: applied` |

---

## 11. 已知限制 / 未做（与“已实现”严格区分）

- **独立 OS 小窗**：未做；需改 DSH Electron 主进程（方案 A：专用 BrowserWindow、Cookie 注入、麦克风授权白名单、生命周期，约 1–2 人日，须重打包桌面端，不能只发插件）。用户已选 **B**：应用内悬浮窗，依附主窗，不能覆盖其它应用置顶，主窗最小化即不可见。PiP 在当前 Electron 44 不可用（`_dev/pip-spike.md`）。
- **外放/AEC**：没有真正的回声消除；目前只有外放模式更保守的阈值/确认/保护窗；**未在真机外放调优**；闭麦/蓝牙/USB 耳机延迟未测。
- **已验证 vs 未验证（最终验收，15:1x）**：**已真机验证**（文本/仅文字模式）——轻前台闲聊（运行中不打扰主会话）、进度检查（「语音测试」返回真实进度）、暂停/继续/终止（含「先停一下」归暂停、idle 终止回「现在没有在跑的任务。」）、steer 文本闸门（旧长稿不再转发、改写三句 151 字、`steer_confirmed:true`/`steer_claim_turn:5`）。**仍未真机验证**——回呼/响铃卡片接听与「接通先播报」（仅桩测试）、外放/耳机 barge 实际听感与“思考中插话”（真麦未测）、悬浮窗位置记忆（桩测过）、浏览器 popup 路径、深色主题/多屏等观感项。挂断不 cancel、reply/ignore 不 cancel、超时不再 cancel 有代码核对与自动化测试；真机挂断不 cancel 见旧记录。
- **steer 规则是关键词规则**：可能误判（如把普通话判成 steer/终止）；疑问句一律不 steer 不 cancel；极端边界（最后一步/turn 结束瞬间）靠 confirmed/补发/核对 inbox + 日志处理，但“同 turn 多句 steer 未 claim 可能各补发一条”“补发在极小竞态下仍可能重复”属残余风险。最终版闸门已让“改向前旧长稿污染 steer 轮”不再出现（真机验证）。
- **进度探针**：默认 probe 为「语音测试」；串行、9s 超时、快照兜底可能过时/粗略；每问追加 prompt 污染 probe 上下文；超时后旧轮可能仍在 probe 队列（QA P1，最终是否修复看最新 Host）。无法真正“看到”未落盘的思考，只能基于可见事件与工具调用摘要。
- **回呼**：每会话只跟踪最新一个语音任务；只跟踪语音发起（非语音任务不响铃）；pending 仅内存、最多 5 条、TTL 20 分钟；无系统通知/铃声/勿扰/多任务；多会话各自独立，不跨会话汇总；**整条回呼链路未真机验收**。
- **barge-in**：只在 speaking 阶段触发；思考中开口不会立刻“打断”，只可能进候选；barge ON 时整轮常开麦；外放自听可能误触发/漏触发；连续 3 次空/ignore 自动关闭；仅文字模式没有 barge。
- **整句缓冲**：首音变慢（实测约 4.3s；一般取决于句长与 TTS 速度）；长回复逐句而非整段连贯；TTS 并发/长文本/慢网络稳定性未广泛测；`t_first_tts_frame` 是首帧到达而非出声。
- **语速**：音高随速率变（保调未做）；仅 5 档 + 范围 clamp；1.5× 为实验档；改档只影响后续句；未人耳验证所有档。
- **窗口**：拖动/最小化/恢复/位置记忆已实现（位置记忆只过桩测试，未真机点验）；大小记忆、不同 DPI/缩放/深色主题、多屏边界未逐项验证；浏览器 popup 路径未真机验证。
- **计时/指标**：`stop_latency_ms` 是软件侧计时（非声学）；`t_play_start` 由音频时钟估算；旧指标记录混合（含历史失败样本）只供排障，不作为稳定性结论；`metrics.jsonl` 查询每次整文件读取，无轮转。
- **ASR/TTS**：依赖官方 Read aloud / Voice input 提供的服务与账号；ASR 可能空识别（提示「没听清，再说一遍」）；模型首字可慢至数十秒；工具执行期间无提示音，可能长时间安静；TTS 只播最终可见文本，不读 reasoning/工具参数；Markdown 最小剥除（表格/公式/代码块不读）。
- **多任务/来电**：无多任务并发跟踪/来电铃声/免打扰/静音按钮等电话细节；DSH 无原生 pause，任何“暂停”都受 §4.3 限制。
- **未做**：`handoff_to_main` 独立工具/`voice-front` 预设（当前是 Host 内轻前台会话 + `@@HANDOFF@@` 标记）；step-gate 真暂停；AEC；手机/PSTN 接入（已明确不做）。

---

## 12. 版本 / 变更记录（按时间）

| 时间（2026-12-26） | 版本/事件 | 变更摘要 | 证据 |
|---|---|---|---|
| 凌晨 | P0 | 半双工、dock 内联面板、`/chat`→事件流→句级流式 TTS、按钮/Esc 打断、metrics（含正文） | `README.md`；`_dev/p0-backup/` |
| 02:00 前后 | P1 Step 1a | 悬浮小窗（Electron 走应用内）、语速 5 档持久化、指标默认无正文（`storeText=false`）、旧含正文指标归档 | `P1-Step1a-交付说明.md` |
| 11:20 前后 | P1 Step 1b | `/say` 规则路由（steer/cancel/进度/短确认/歧义）；真实麦克风 barge；steer 确认/补发；挂断不 cancel；grace 30s | `P1-Step1b-交付说明.md` |
| 11:52 前后 | Step 1b 补丁 | 每段独立 MediaRecorder（修「录音处理失败」）；候选即起录保留前置；一键关闭无确认；`mayCancelRound`（reply/ignore 不 cancel）；进度改为真实快照 + 独立检查会话；去 dock 蓝字 | `P1-Step1b-补丁-交付说明.md`；`_dev/qa-v2.md` |
| 14:28 前后 | 炸音修复 | 整句缓冲（句内不分块）替代流式分块；12ms 停播淡出；TTS 抓包开关保留默认关；真机复测炸音消失 | `P1-Step1b-炸音修复说明.md` |
| 14:35–14:52 | P2 收尾（Host/Client 并行改动中） | 暂停/继续/终止新语义（修「先停一下」误判 cancel）；`steer-confirmed` note + 10min 等待；超时不再 cancel；speaker 模式；轻前台；回呼 pending/响铃卡片/接通播报；悬浮窗位置记忆；回呼摘要取状态+最近结果（附件提炼进行中） | `_dev/pause-research.md`、`_dev/steer-audit.md`、`_dev/qa-v2.md`、`_dev/pip-spike.md`、当前 `index.js`/`client.js` |
| 14:55 | 文档 + 技能 | 新建本手册、`skill/voice-call-ops/SKILL.md`、用户级 `~/.dsh/skills/voice-call-ops/SKILL.md`；`package.json files` 追加；README 顶部与 `docs/DETAIL.md` 加指针 | 本文件；见交接结论 |
| 14:57 | 技能热发现确认 | 本会话下一模型步骤的 available skills 目录已列出 `voice-call-ops`（无需重启） | DSH 替换技能目录（本会话观测） |
| 15:09 | 最终版代码（已重载） | Host `index.js` 156,706 B / MD5 `C0B948E7BF13F6AB900B180855E4DFB9`（含 steer 文本闸门 `steerGate`、`note` 文本「收到，按你说的改。」、`claimedTurn`）；Client `client.js` 178,872 B / MD5 `CC90F8A3B1206CF13CE4EFF869C2A951` | 最终文件 hash；`_dev/p2b-backup-index.js` |
| 15:1x | 最终验收 | 真机：轻前台、进度检查、暂停/继续/终止、steer 闸门改写三句；桩：host 90 passed、client split 103 / engine 129 / mic 72 / rate 56 / render 158 / barge 255 断言全过（docs-voice 15:1x 重跑） | **附录 A** |
| 15:1x | 文档 v2 | 本手册升到 `2026-12-26.2`（最终验收版）；技能 `voice-call-ops` 同步；bundle 与用户技能副本一致 | 本文件；`skill/voice-call-ops/SKILL.md` |

**已修复的典型缺陷**（便于对照旧资料）：① 旧 `chunk` 帧按不存在的 `frame.turn` 匹配 → 改按 `attemptId`；② 切句把纯标点送 TTS → 收尾标点吸收 + 丢纯标点句；③ TTS 瞬态失败 → 首字节前重试 1 次；④ 旧 1.2s ack tail 吞掉 steer 改写正文 → 30s / confirmed 后 10min；⑤ `先停一下` 被误判为 cancel+queue → 归 pause；⑥ step1b 初版纯 stop 仍会 prompt 原话 → 纯终止不 prompt；⑦ 连续 MediaRecorder slice 丢 WebM 头 → 每段新 recorder；⑧ 候选起录晚丢句首 → 候选即起录 + 250ms 环形缓冲；⑨ 进度回答期间 Esc/超时误取消主任务 → reply 轮不 cancel；⑩ 120s 客户端超时取消长任务 → 超时不再 cancel；⑪ 流式分块接缝炸音 → 整句缓冲；⑫ 旧“关闭小窗”二次确认 → 一键关闭；⑬ 旧含正文指标 → 归档 + 默认无正文。

---

## 13. 事实来源索引（复核用）

- `README.md`（P0 交付与实测；顶部 P1 指针）· `P1-Step1a-交付说明.md` · `P1-Step1b-交付说明.md` · `P1-Step1b-补丁-交付说明.md` · `P1-Step1b-炸音修复说明.md` · `P1-完整设计草案.md` v1.3（设计；部分被后续口径修订）
- `_dev/pause-research.md`（DSH 无原生 pause 的源码证据；停/暂/恢复设计）· `_dev/steer-audit.md`（steer 真实日志取证与审查）· `_dev/qa-v2.md`（QA 与 P1 风险）· `_dev/pip-spike.md`（为何不能弹 OS 窗、方案 A/B）
- 代码符号：`classifySay`、`classifyControlIntent`、`classifyIdleTaskIntent`、`handleSay`、`runPauseOrTerminate`、`runResume`、`runSteer`、`runIdleQueue`、`recordTaskWatch`、`recordPendingIfNeeded`、`buildProgressSnapshot`、`askSideSession`、`runProgressProbe`、`askFrontDesk`、`clearInboxSteeringForStop`、`handlePendingGet`、`handlePendingAck`、`handleSettingsGet/Post`；client `VoiceCallEngine`、`announcePending`、`ringBoard`、`VoiceCallFloatHost`、`bargeParams`、`SPEECH_RATE_OPTIONS`、`FADE_OUT_SEC`、`STEER_TAIL_MS`、`STEER_CONFIRMED_TAIL_MS`、`timeoutRound`、`mayCancelRound`。
- 测试与日志：`_dev/host-test.mjs`、`_dev/client-{split,engine,mic,rate,render,barge}-test.mjs`、`_dev/last-test.log`、`_dev/qa-v2.md`。
- DSH 技能机制：`D:\DSH\resources\app.asar` → `dsh/node_modules/@deepseek-ai/dsh-base/cordis.patch.yml`（挂载 `skill-filesystem` 等）；`dsh/node_modules/@deepseek-ai/dsh-skill-filesystem/README.zh.md`（根目录/优先级/发现深度/frontmatter/热发现）；`dsh/node_modules/@deepseek-ai/dsh-skill-filesystem/src/discover.ts`、`src/index.ts`（实现）。
- 本机环境：`DSH_HOME=C:\Users\coronest\.dsh`、`DSH_PROFILE=desktop`、`DSH_WEB_URL=http://127.0.0.1:14064`（端口随启动可变）。

*手册到此。若代码与本文冲突：先以最新代码为准，并回头修订本文件（把快照 hash 与时间一并更新）。*

---

## 附录 A · 本次升级验收记录（最终验收，2026-12-26 15:1x）

> 记录人：docs-voice（文档/技能口径）；真机操作与结果由 lead / host-dev / client-dev 提供，测试由 docs-voice 在 15:12–15:13 对最终文件重跑。

### A.1 最终代码（已重载生效）

| 文件 | 大小 | MD5 | SHA-256 前缀 | 备注 |
|---|---:|---|---|---|
| `index.js` | 156,706 B | `C0B948E7BF13F6AB900B180855E4DFB9` | `5598CD0D8E60DD95` | 含 steer 文本闸门修复；`_dev/p2b-backup-index.js` 同大小 |
| `client.js` | 178,872 B | `CC90F8A3B1206CF13CE4EFF869C2A951` | `451AEC1B54AD5C07` | 3,353 行；`_dev/p2-backup-client.js` 同大小 |

### A.2 自动化测试（docs-voice 15:12–15:13 重跑，全部 exit 0）

| 套件 | 结果 |
|---|---|
| `node --check index.js` | exit 0 |
| `node --check client.js` | exit 0 |
| `_dev/host-test.mjs` | **90 passed, 0 failed** |
| `_dev/client-split-test.mjs` | PASS 103 assertions, 0 failures |
| `_dev/client-engine-test.mjs` | PASS 129 assertions, 0 failures |
| `_dev/client-mic-test.mjs` | PASS 72 assertions, 0 failures |
| `_dev/client-rate-test.mjs` | PASS 56 assertions, 0 failures |
| `_dev/client-render-test.mjs` | PASS 158 assertions, 0 failures |
| `_dev/client-barge-test.mjs` | PASS 255 assertions, 0 failures（含 §9b，client-dev 刚追加） |

> 均为桩/假 HTTP/假麦/假 React 环境，不替代真机；但覆盖了 steer 闸门、pause/resume/terminate 分类、pending/回铃、barge、整句缓冲、语速等回归。

### A.3 真机已验（文本 / 仅文字模式；主会话为验收时的运行中会话，或新建测试会话「杭州介绍六段式1200字」）

1. **轻前台** `[已验证·真机]`：主会话运行中问「你好呀，随便聊聊？」→ Host 路由到「语音轻聊」回答「好呀，随便聊。你今天过得怎么样？」，**主会话无新增消息**；metrics `action:'reply'`。说明：运行中非指令闲聊也能由轻前台接住，不再只有固定忙碌提示。
2. **进度检查** `[已验证·真机]`：运行中问「进度怎样？」→ 由「语音测试」检查会话依据真实快照回答当前进度（如「已用时两分多钟，语音小窗和轻量回复都测好了，现在正在验证进度查询。」）；**主会话未被打扰**（无 steer/cancel/queue，无新增 user/message）。
3. **暂停 / 继续 / 终止** `[已验证·真机]`：
   - 主任务运行中说「暂停」→ 主会话已停止（旧 turn aborted），小窗回复「好，已暂停。说“继续”就接着做，说“终止”就彻底停。」；不 prompt、不触发回呼。
   - 说「继续」→ 主会话出现「继续刚才暂停的任务…」（`action:'chat'`, `resumed:true`）并重新运行。
   - 说「终止」→ 会话已停止，回复「好，已终止。」（纯终止：cancel + 清 pending steer + 清 paused，不 prompt）。
   - **idle 说「终止」→「现在没有在跑的任务。」**（无 paused 标记时）。
   - 「先停一下」等整句归**暂停**（不再误判 cancel+queue）。
   - paused/pending 为内存态，Host 重载/DSH 重启即丢；恢复是新 turn、不是原地续传；当前工具/命令会被 abort，已做副作用不回滚。
4. **steer 与文本闸门** `[已验证·真机]`：主界面 composer 起 1500 字长任务，运行中文本发「改成只写三句话介绍苏州。」→ 小窗先播回执（本地 TTS「收到，改这个。」；Host 确认 `note` 文本「收到，按你说的改。」带 `claimedTurn`）；**不再转发改向前的旧长稿**；随后只收到改写后的三句正文（`assistant_text_len=151`），播完自动 finalize。metrics：`action:'steer'`, `steer_mode:'steer'`, `steer_confirmed:true`, `steer_claim_turn:5`, `steer_note_reason:'steer-confirmed'`, `t_turn_end≠null`, `t_play_end≠null`, `error:null`。修复前无闸门时旧长稿 1784 字也会被塞进 steer 轮（约 7 分钟才结束）。`_dev/steer-audit.md` 的 P1-A/B/C/E 修复均已并入最终版（P1-C：pause/terminate/stop 清本插件 pending steering；P1-D：120s 超时不再 cancel；P1-E：confirmed note + 10min 等）。
5. **挂断不 cancel / reply 与 ignore 不 cancel / 超时不 cancel**：代码核对 + 自动化测试通过（`mayCancelRound` 仅 chat/steer/stop 或 `/say` 未答复；`timeoutRound` 不 POST cancel；挂断路径无 cancel；真机“挂断不 cancel”在旧记录 58 中验过）。`[已验证·自动化 + 旧真机记录]`
6. **`turn/end` 的 `reason` 现为字符串**（`completed`/`aborted`/…）；`turnEndReasonKind` 兼容旧对象。client 指标新增 `steer_confirmed`、`steer_claim_turn` 等字段。`[代码核对]`

### A.4 仍未真机验证（不得在对外口径里说成已验）

- **回呼 / 响铃**：pending 生成、`GET /pending`、`POST /pending/ack` 后端与 client 回铃卡片 UI 只过**桩测试**；主窗卡片出现 → 点「接听」→ 接通先播报 → 点「忽略」整条链路**未真机验证**。摘要仍为“状态 + 最近可见助手文本 ≤160 字”，**附件/链接提炼未落地**。
- **真麦 barge**：外放/耳机实际听感、阈值/误触发/自动降级、**思考中插话**（候选前导是否保留）未真机测；仅假麦桩测试通过（barge 255 断言）。
- **悬浮窗位置记忆**：仅桩测试；拖动/最小化后的位置恢复未真机点验；大小记忆未做。
- **浏览器 popup 路径**：代码保留，未真机验证（桌面端走不到）。
- **真 OS 小窗**：不做，已选方案 B（应用内悬浮窗）。
- 深色主题、不同 DPI/缩放、多屏边界未逐项验证；语速 1.5× 听感未人耳确认；多任务并发回呼、系统铃声/通知/勿扰未做。

### A.5 本轮文档改动（2026-12-26 15:15）

- `VOICE-CALL-GUIDE.md`：升到 `2026-12-26.2`（最终验收版）——更新最终 hash；steer 回执/确认 note 文本与 `claimedTurn`、文本闸门；暂停/继续/终止最终语义（idle 文案、清 paused 路径、内存态）；回呼标为仅桩测、附件提炼未落地；更新已验证/未验证清单、版本记录、本附录。
- `skill/voice-call-ops/SKILL.md` 与 `C:\Users\coronest\.dsh\skills\voice-call-ops\SKILL.md`：同步最终事实与验证状态（两处内容一致）。
- 未改 `index.js`/`client.js`；未重载插件；未用 CUA。



### 2026-12-26.4 增补（16:30；搭档=感官交互器官 + 自然指令自动转交 + 胶囊再缩 1/4）

- **定位**：通话搭档 = Homie（主 Agent）的**感官/电话交互器官**，负责听和说；主 Agent 是大脑。搭档 prompt/persona 已改：不再说“请你自己去吩咐工程师”。
- **自然指令自动转交（不再要求用户点名主 Agent）**：搭档对主人说的实际请求/修正/安排（即使不点名，如“把它改短一点”“这个再优化下”“先做 A 再做 B”）在原始回复前加 `@@DISPATCH@@`（`@@HANDOFF@@` 同义）。Host `/say` 流程：Host 规则已判定的 steer/stop/pause/terminate/resume/ack 仍优先；进入搭档的 running `other/question` 或 idle 非任务闲聊若回复含 marker → 门禁（活跃 SSE + 真实任务 ID 复核）通过后：main running→复用 steer 全链路（pending/确认/补发/闸门/hub attach）投递 **用户原话逐字**，回 `action:'steer', mode:'steer', companionDispatched:true`；main idle（含 paused→清 paused）→ queue 原话，回 `action:'chat', companionDispatched:true`；门禁失败仍回未执行提示，不 prompt/cancel。模型的口头确认句/改写文本不进 main；目标只由 Host 当前真实状态决定。无 marker→正常 `action:'reply'`（闲聊/进度；progress 模式永不 dispatch，marker 剥离）。**注意**：marker 是模型输出协议——搭档忘加 marker 时 Host 按闲聊 reply（不执行）；闲聊误加 marker 时会转发用户原话但仍须通过门禁。
- **胶囊尺寸再缩 1/4（线性减半）**：460×130 → **230×65px**（宽:高≈3.54 保持）；标题/计时 13.5px；左右药丸钮 61×23；中间圆钮 24；按钮间距 9；padding 3px 9px；边框 1px；阴影 0 2px 8px .08；图标 SVG 盒 mic 17 / 三横线 22 / 挂断 22 / 接听 20；来电红字 16px（仅来电，gap 13）。默认居中 top 10；位置 key `dshVoiceCall.floatPos.v3`（旧 v2/更早不沿用）；**展开文字区为 360px（max-width:calc(100vw-24px)）居中在胶囊下方、不会撑大胶囊**，内部字体/控件保持原尺寸可读。其余（默认收起、红字范围、挂断消失、静音斜线、停播淡出、整句缓冲、回铃、位置记忆）不变。
- **最终文件/测试**：Host `index.js` **209,463 B / MD5 `F0571A9467E6300993CCA5050B1952A7`**（16:27:58，已重载）；Client `client.js` **200,052 B / MD5 `44DF55319123AA68084DDECA4B49C99B`**（16:27:01，HMR）。Host 测试 **102 passed**；Client split 111 / engine 149 / mic 72 / rate 56 / render **211** / barge 268；`node --check` 0。
- **真机**：紧凑胶囊 230×65 已在主窗显示（标题汐-工程师助手、计时、三键、无红字；已截图核对）；搭档闲聊/进度/延迟数据见 2026-12-26.3 节（旧 host 上实测，行为路径未变）。**本轮新增 dispatch 自动转交为桩测试（host-test 102 项）覆盖，尚未真机实测**；UI 缩小后的展开文字区/拖拽/深浅色观感、语音模式静音、来电胶囊等仍需真机。其余限制同上节。
- 验收记录与细节见 `P1-Step3-交付说明.md`、`_dev/qa-companion.md`、`_dev/client-render-test.mjs`（211 断言）。

### 2026-12-26.5 增补（16:45；接通主动打招呼 + 通话期间静音 DSH 窗口内其它提示音）

- **点击打开通话即主动打招呼**：client `engine.start()` 接通后，先走 `announcePending()`：有回铃/待播报 → 只播待播报内容（不再额外问候）；无 pending（语音/仅文字均）→ `POST /voice-call/greet {sessionId}`。Host 用**内部指令**让该主会话的搭档先开口（问候 1–2 句，≤60 字，落 ≤80 字；可轻提忙碌但不编造进度；**不读简报、不触发 dispatch/执行**、不 prompt/cancel 主会话、不动 paused/pending/steer）；返回 `{ok:true, replyText, companionKind, briefMs, briefChars, briefUpdatedAt, briefSeq, companionMs, hostTotalMs, fallbackReason}`。client 将 replyText 作为本地问候轮（`mode:'greet', action:'reply', user_text:''`，字幕+TTS，播完回听）；失败/超时（greetTimeoutMs 默认 6000ms，client 请求超时 7s）→ Host 兜底 `喂，我在。想聊点什么？`（running：`喂，我在，正忙着呢。你想聊就聊，要改方向直接说。`）；client 再有本地兜底「喂，我在。想聊点什么？」。迟到且用户已开口 → 丢弃不抢话；问候可被 barge/Esc 打断；每次 start 一次；挂断/重拨重新问候。真机实测：主会话 `04ec7e0d…` 仅文字打开 → metrics `mode:'greet', action:'reply', companion_kind:'companion', brief_chars:1841, companion_ms:1268, assistant_text_len:42, error:null`，复用同一搭档 `201b0191…`。
- **通话期间静音 DSH 窗口内非通话音（鲸鱼挂件“叮咚”等）**：原因查明——叮咚来自 `dsh-whale-widget`（`C:\Users\coronest\.dsh\profiles\desktop\node_modules\dsh-whale-widget\assets\whale-widget.js`），它用本窗口 `AudioContext`+`AudioBufferSourceNode.start`（及 HTMLMediaElement.play 路径）播提示音，不是插件音频、不是「收到，改这个」回执。client 在 **DSH renderer 的 JS 层**安装全局音频守卫（仅本窗口）：包装 `AudioBufferSourceNode.prototype.start`、`OscillatorNode.prototype.start`、`HTMLMediaElement.prototype.play`；只在活跃通话（已接通引擎引用计数>0，或来电 pending 显示时）拦截**非 owned** 源；我们引擎的 AudioContext 在创建后登记 `ownedAudioContexts` 白名单放行（TTS/问候/回铃正常）；被拦不抛错；挂断/销毁/事件断开/引用计数归零即恢复；重复安装幂等；Node/无浏览器 API 环境 no-op。**范围：只静音 DSH 这个窗口/页面里的其它音频；不动系统、其他软件、其他窗口/设备、系统音量、其他插件文件或设置；挂断后鲸鱼该响还响。** 真机尚未听辨确认鲸鱼音被拦（client 桩测试 §L 22 条：外部 absn/osc/media 活跃时全拦、owned 正常、挂断恢复、双引擎 ref、幂等、uninstall）；若叮咚来自其它进程/窗口（如另开的外部窗口）则此守卫管不到，需另查。
- **保留**：steer/stop 的本地短回执 TTS「收到，改这个。」/「好，停。」保持不变（主人澄清此前“提示音”是鲸鱼叮咚，不是回执语音）。
- **最终文件/测试**：Host `index.js` **212,664 B / MD5 `0F51CA45CEF1D0141A2235E235DF915F`**（16:35:28，已重载）；Client `client.js` **210,817 B / MD5 `1ADA595735DECCBBDD90543BD0898308`**（16:38:48，HMR）。Host 测试 **106 passed**；Client split 111 / engine **202** / mic 72 / rate 56 / render 211 / barge 268；`node --check` 0。
- **真机**：主动问候已验证（见上 metrics）；胶囊 230×65 紧凑态已验证；音频守卫为桩测试，待主人通话时听辨确认“叮咚”消失。

### 2026-12-26.6 增补（16:57；搭档更简洁、更自然、像人；TTS 能力核实）

- **简洁**：chat/progress 回复硬裁 `COMPANION_REPLY_MAX_CHARS=80`、最多 2 句（优先在句末标点截）；greet 硬裁 40 字；旧 220 废除。prompt：默认 1 句、最多 2 句短句、尽量 ≤40 字（硬上限 ~60）、不列清单/不铺垫、必要说「详情在主会话」；progress 一句短话（≤40 字，含用时+正在做什么）；greet 1 句自然口语 ≤25–30 字。dispatch 检测仍用原始 600 字，不受 reply 截断影响（marker 开头 + 超长仍转交用户原话）。
- **更像人**：persona/chat/greet 指令要求熟人打电话口吻（轻微语气词 嗯/诶/哈哈/呀/吧/哦、真实情绪：高兴/关心/共情/抱歉/迟疑；不要客服腔、书面腔、播音腔、emoji、markdown、括号补充）；断句尽量一句连贯口语（逗号、语气词、省略号、问号；少句号，避免每几个字句号被 client 拆多次 TTS）。fallback 文案略自然（greet：`喂，我在呀，怎么啦？`；running 版见 Host）。真机：新 prompt 下 greet `mode:'greet', companion:'companion', brief_chars:1776, companion_ms:1180, assistant_text_len:23`（更短、约 1.18s 生成）。
- **client 句间停顿**：`SENTENCE_GAP_MS=180`（可被 engine 构造 `sentenceGapMs` 覆盖，测试用 0 关闭）；在 `runPump` 一句调度完、下一句之前把 `round.scheduledUntil` 后移 0.18s（仅句间；同句 chunk 连续/整句缓冲不变；最后一句不额外等；墙钟固定 180ms 不随语速缩放；`t_play_start` 语义不变；打断/淡出/挂断立即停；不新增音效）。`play_total_ms` 自然含停顿。engine 测试 §M 覆盖（1.0× 两句差=0.4+0.18s；1.5×=0.267+0.18；单句无尾 gap；未知后续预留）。
- **TTS 能力只读核实（DeepSeek provider）**：Provider 无关 API 仅 `text` + `voice`；**无 SSML（标记会被读出来）、无 emotion/style/speed/rate/instructions**。DeepSeek provider 音色仅 `stella`（女声默认）与 `tide`（男声）；maxCharacters 5000；24kHz；请求体 `{text, voice_id, format:'pcm', filter_markdown:false}`；无情感/风格/语速字段。当前 `/tts` 用默认 `stella`；语速只能靠 client `speechRate` 播放端。→ **自然/情感目前只能靠措辞、标点、语气词、句间停顿；真正的情绪起伏/更真人音色需要换 TTS 或服务支持**。音色可后续在 `/tts` 支持 stella/tide 切换（本次未改配置）。
- **最终文件/测试**：Host `index.js` **216,229 B / MD5 `6056BDAC2A83A59DD0521558CE124CA5`**（16:50:31，已重载）；Client `client.js` **211,898 B / MD5 `AC455982D439A89A54480D585CBFB387`**（16:50:35，HMR）。Host **111 passed**；Client split 111 / engine **220** / mic 72 / rate 56 / render 211 / barge 268；`node --check` 0。
- 限制：自然度/断句/情绪仍取决于模型遵守 prompt；Host 只保证硬裁剪（≤80/2 句、greet ≤40）与 marker；不自动合并错句号；硬切可能截在句中；180ms 句间停顿听感未真机试听（偏长/偏短改常量）；TTS 无情感参数。

### 2026-12-26.7 增补（17:24；长度限制改为“尽量短、不限死”）

- 主人：**尽量短，但不要限制死**。搭档回复硬截断由 80 字/2 句改为很宽的防失控兜底：`COMPANION_REPLY_MAX_CHARS=600`、`COMPANION_GREET_MAX_CHARS=600`、`COMPANION_REPLY_MAX_SENTENCES=10`；正常 100–200 字、3–4 句完整保留，greet 不再硬裁 40 字（仅 >600 字或 >10 句才截，优先句末）。dispatch 原始检测仍 600 字（marker 开头不受影响）。
- prompt 改软指导：尽量简洁/能短则短/通常 1–2 句，必要时可把话说清（不硬性限字数）；不啰嗦、不列长清单、少铺垫；progress 尽量一句话说清（用时+正在做什么），必要时多一句解释；greet 简短有温度、能短则短；保留自然口语/语气词/情绪/少句号。fallback 文案不变。
- Host 最终 `index.js` **216,412 B / MD5 `67A2A70D70E5A588C69F92A7CBEECC3F`**（17:23:19，已重载）；host-test **111 passed**。

### 2026-12-26.8 增补（17:50；搭档理解力 + 安全版“思考中插话”）

- **搭档理解力升级（Host）**：persona/chat prompt 增加 ASR 容错（同音错字、碎句、重复、口头禅、标点缺失按最可能意图理解）、上下文理解（先结合通话简报/刚才通话/当前任务状态，不只看字面）、指代消解（它/那个/刚才/继续）、言外之意/隐式请求（“这个有点长/好像不太对/再顺一点”→若上下文是要求改工程师工作则 dispatch 原话）、含糊先用一句短话确认不乱转交；仍简洁自然情绪。**推理档核实**：DeepSeek 适配器 REASONING_EFFORTS = off/low/high/max，无 medium；`companionReasoningEffort` 默认保持 `low`，其它非法（含 medium）归一化 low；config 可设 `high`（延迟/成本更高），`/status.companion.model` 反映。ASR 服务只吃 audio+language（无热词/上下文），未改 ASR。
- **安全版 thinking barge（client；保留“思考中可插话”）**：当旧轮回复已到但尚未出声（`t_play_start==null`：phase thinking 或 speaking 但 TTS 未到）→ 保守门槛（headset `max(baseline*6,0.045)`、7 tick≈350ms；speaker `max(baseline*8,0.065)`、7 tick）→ 确认后**先 hold 旧轮**（`hold=true`，不调度音频/不 finalize，文本/字幕/TTS 缓冲继续），转为 capture+ASR 探针轮（无指标、不进字幕）：
  * ASR 空/极短/失败 → **恢复旧轮**（清 hold、继续/开始播、文本完整、不 barge_in、无空轮/不抢焦点）；计入 thinkingBargeMissStreak。
  * ASR 有文本 → 此刻才 finalize 旧轮（barge_in/interrupted/source voice、未播记 undelivered、无 cancel）→ 探针轮带文本继续 `/say` 新 turnId。
  * 连续空探针 ≥3 → 仅关闭 thinking 插话 + hint「思考中插话已暂时关闭（可能自听/杂音）」，speaking barge 保留；手动 `setBargeEnabled(true)`/成功插话/start 重置。
  * 音频一旦已开始（`t_play_start != null`）→ 完全维持原 speaking barge（guard 300/500ms、前导候选、确认即 finalize）。
- **普通语音轮 asr-empty 收敛**：连续 ≥3 次普通语音轮 asr-empty → 自动 `setBargeEnabled(false)`（半双工）+ `listenHoldUntil = now + 2500ms`（`asrEmptyBackoffMs` 可覆盖）+ hint「没听清，可以先关掉开口打断或靠近麦克风」；hold 结束重校准 300ms 并在 12s 内听阈×1.6；成功识别清零。
- **最终文件/测试**：Host `index.js` **219,240 B / MD5 `DE6D56CF80663B111A4C4BA358181B8B`**（17:31:07，已重载）；Client `client.js` **226,090 B / MD5 `A8B7D917A86663BB2FC6BFE9CC254840`**（17:33:05，HMR）。Host **112 passed**；Client split 111 / engine 220 / mic 72 / rate 56 / render 211 / barge **293**；`node --check` 0。
- **未覆盖/待真机**：thinkingBargeMissStreak≥3 自动关 thinking 插话、普通 asr-empty 连续 3 次保护、hold 中挂断、hold 中旧轮 host error/timeout、speaker thinking 门槛等路径已实现但**未补专门测试**；thinking 探针门槛 0.045/0.065、7 tick、hold 播放/打断听感真机未验；用户此前现场（回复已到但 TTS 未首帧被 barge 砍掉、随后 asr-empty）现应由 hold+恢复兜住，待真机复测确认。

### 2026-12-26.9 增补（18:47；转交过渡话 ackText、智能理解目的、开场不用“嗯”）

- **不再用“嗯”开头/开场多样**：persona/chat/greet 明确不要总以「嗯」「嗯…」开头，开场自然多样（在呢/来啦/诶/嗨/刚忙完/我听着呢…），同通电话不重复；greet 每次随机一种开场风格 hint（6 选 1，`GREET_OPENER_STYLES`、`pickGreetOpenerIndex`，同一 main 不重复上一风格）；Host 不改写模型开头，靠 prompt+hint。
- **转发后先口头说明，不让人干等**：dispatch（`@@DISPATCH@@`/`@@HANDOFF@@`）时搭档在 marker 后带一句自然口语过渡话；Host `extractDispatchAck(raw)` 清洗 marker→`ackText`（≤60 字、正常不替换/不覆盖模型话术；空/仅 marker 才兜底 `好，我去问一下，稍等。`）。running steer、idle queue、paused→queue 三条 dispatch 路径 `/say` 响应都带 `ackText`；门禁失败/progress/普通 reply/规则 steer 等不带。主 Agent 仍只收主人原话逐字（ackText 只回给 client 播报，不进 main prompt）。
- **过渡话按实际事情/目的临场生成，不写死**：prompt 要求有明确事由就带上（如“好，我去把报告改短一点，稍等。”），自然多样、不固定模板、不每次同一句、≤约 20 字、不用「嗯」开头。搭档要够 smart：先理解主人为什么这么说/想达到什么结果，结合简报+刚才对话+当前任务状态判断，不是字面/关键词机械映射；能推断就直接转交并贴合生成过渡，拿不准先一句短确认、不乱转交/不执行。
- **client 消费 ackText**：steer：有 ackText 用它替代「收到，改这个。」；`companionDispatched` 无 ackText → 兜底「好，我去问一下，稍等。」；规则型 steer 仍「收到，改这个。」。chat dispatch（idle/paused queue）：ackText/兜底立即作为助手短句 TTS 并进字幕（`assistantText=ack+正文`），不提前 turnEnded；主 Agent 正文到达后按顺序接播；普通 chat 忽略 ackText；ack 可被 Esc/打断；`action:'stop'` 仍「好，停。」。steer 的 ackText 只进 TTS、不进字幕（保持旧注意义）。
- **最终文件/测试**：Host `index.js` **226,340 B / MD5 `A718848AB6265E877337B00303093D2F`**（18:44:10，已重载）；Client `client.js` **227,793 B / MD5 `919A717323FF311432B62A402004CE8D`**（18:43:16，HMR）。Host **114 passed**；Client split 111 / engine **255** / mic 72 / rate 56 / render 211 / barge 293；`node --check` 0。
- **未真机**：ackText 的实际措辞/时延/听感、steer 与 chat dispatch 的 ack→正文时序（桩测试覆盖）；延迟现状：语音端到端 P50≈3.97s/P95≈7.23s，搭档生成≈1.42s、TTS 首帧≈1.03s、VAD≈0.70s（详见 18:40 统计答复）；流式回复等提速尚未做。

### 2026-12-26.10 增补（19:30；Phase 1③ 打断/取消隔离热修 + UI 重构）

- **Phase 1③ 打断/取消隔离（Leon 批准，独立热修）**：
  * 普通打断/Esc/语音 barge/思考探针/停播/挂断都**只停本地播报，绝不取消主任务**。Client 删除 `postCancel/mayCancelRound`；`interrupt()` 不再发 `/cancel`；唯一 `/voice-call/cancel` fetch 在独立「终止任务」按钮的 `confirmTerminate()`。Client 修复 P1：`abortRoundNetwork`/`hangup` **不再 abort `chatAbort`**（在途 `/say` 自然完成，迟到响应按 alive/epoch 丢弃，不复活旧轮）；全文件 `chatAbort.abort(` 0 次。
  * Host：`POST /voice-call/cancel` 必须带 `{sessionId, taskId}`（taskId=`<sessionId>:<turn>`）；缺/空/非法 taskId→400 不 cancel；无活跃 `/events` SSE→`no-subscriber`；重读 state/currentTurns 不匹配→`task-changed`/`no-task`；consumed/in-flight 防重复；紧邻 cancel 前同步复核；成功恰 cancel 1 次并清理 paused/pendingSteers/activeTurns/watch/hub，回 `{ok:true,executed:true,action:'terminate',replyText:'好，已终止。'}`；旧 taskId 在新 turn 开始后到达→不 cancel 新任务。
  * **P1 复查修复**：删除 `cancelUnattendedTurn` 与断连取消；`/chat`、`/say`（runResume、runIdleQueue、steer 等）的 `watchDisconnect` 只用于跳过向已断连接写响应，**从不 cancel 主任务**；assistant-stream onStart 的 cancelOnStart 分支删除；断连后 prompt 仍继续、任务运行、结果走事件或 pending 回铃。仍可 cancel 的只有：显式 `/cancel`（taskId+SSE+真实 turn）、`/say` 明确 terminate/pause/stop-with-instruction（capturedTurn 复核）、companion 超时取消 companion 自身 voice session。`/asr`、`/tts` 断连只 abort 自身推理/合成本次任务。
  * **独立「终止任务」按钮**：仅设置面板内；点击 GET `/voice-call/task-state?sessionId=` → 运行中显示内联二次确认（目标 title·taskId）→ 确认才 POST `/voice-call/cancel {sessionId,taskId}` 仅一次；取消确认不发请求；无任务/失败不发 cancel；`executed:false task-changed` 不重试、不影响新任务；成功本地停播 + TTS/字幕 replyText（不发 /say）；「打断 (Esc)」旁提示「只停播报，任务继续跑」。`/task-state` 只读 `{ok,sessionId,running,taskId,turnId,paused,title?}`。
- **UI 重构（按主人截图/文字要求）**：
  * **三横线展开 = 只显示对话内容 + 实时麦克风输入电平条**；无 status pill、语速、打断开关、拾音方式、延迟/P50/P95/轮数、调试、终止任务等任何设置/状态文字/按钮；空就是空；hint/notice 仍只在胶囊下方。电平条：复用 VAD AnalyserNode RMS（dBFS −58…−18 → 0..1，attack/decay 平滑），20 根 3px 竖条 + 小 mic 图标；有麦实时起伏（rAF 直接更新），静音/无麦静止暗淡、仅文字模式不渲染；挂断/释放麦克风归零并清理。
  * **设置移入「语音通话」右侧连体齿轮按钮**：dock idle 的语音通话分段药丸（右半线稿滑杆图标「通话设置」，aria-expanded/controls；位于语音通话与仅文字测试之间）；通话中胶囊外侧同风格 24px 设置 gear（胶囊 230×65 与三键不变）。共享设置面板 360px 可滚动：状态、最近延迟/P50/P95/累计轮数、语速 0.85–1.5×、允许开口打断、拾音方式独立开关、打断(Esc)/说完了+提示、终止任务+二次确认、调试折叠（仅通话中）、降级说明。未通话时可开（语速/打断/拾音可改并存 localStorage `dshVoiceCall.callPrefs`、`dshVoiceCall.pickupModes`；通话中专用控件隐藏/置灰）；再点 gear/关闭/Esc/点外面关闭（Esc 先关面板不触发 interrupt）；主窗 gear 经 activeCallBridge 操作通话浮窗 engine。
  * **拾音方式独立开关**：耳机（推荐）/外放 两个独立 toggle，可双选/双取消，选中=强调填充+描边+粗体+✓（IconCheck），未选=空心淡色无✓，aria-pressed 同步；语义：仅耳机→headset；仅外放→speaker；**双选→speaker（更保守）**；**双取消→headset（默认）**；引擎 `pickupModes`/`setPickupModes`，旧 bargeMode 派生保留，barge 测试补映射/阈值。
  * **闭麦不显示「已静音（麦克风已关闭）」文字**：删除胶囊 timer 下 capsuleStatus/mutedStatus 行，静音只靠 mic 图标斜线+高亮/aria；胶囊高度不变；对话区/设置面板状态也不出现「已静音」。
- **最终文件/测试（我方实跑）**：Host `index.js` **233,336 B / 5,078 行 / MD5 `5676901F6D09B858B0C629BA3A28756F`**（19:14:03，已重载）；Client `client.js` **267,923 B / 4,511 行 / MD5 `9D99BA29E4DEF427B2C046BB98C1D37C`**（19:15:46，HMR）。Host **123 passed**；Client split 111 / engine **311** / mic 72 / rate 56 / render **315** / barge **318**，全 0 failures。
- **真机已看（lead 截图/操作）**：dock 出现「语音通话」连体齿轮「通话设置」；设置面板标题/未在通话/语速档位/允许开口打断/拾音方式；拾音方式实测 初始 耳机✓外放空 → 外放 Toggle 后 双✓ → 耳机取消 → 双空 → 恢复耳机✓（aria-pressed 同步，视觉选中/未选可辨）；打开语音通话（真实开麦）→ 胶囊右侧 gear；显示文字 → 面板顶部麦克风电平条（20 根）+ 对话字幕，无设置项；已挂断（callActive false）。
- **未真机**：真实麦克风电平条起伏观感/深浅主题；设置面板在真实窗口边缘遮挡/点外面关闭/主窗 gear 控制通话浮窗；终止任务按钮真实点击/二次确认/任务切换；Esc/语音打断/挂断在真实长任务中不取消（Host 真实 session）；旧 `/chat` 断连行为；P2（fetch 超时、半开 SSE、consumed 无上限、/say stop-with-instruction 去重窄窗）未修。QA 复核 P1 修复结果见 `_dev/qa-phase1c.md` 后续/待更。

### 2026-12-26.11 增补（20:12；通话搭档继承主会话同一人设；问候语言默认中文）

- **同一人设**：Host 新增 `resolveMainPersona(mainSessionId)`：读主会话 live Agent（agents.get / resolveAgent）→ `systemPrompt.assemble({scope:agent})` → 只取 `deployment:persona-prefix` / `deployment:persona-suffix`（过滤 retire），用 `assembly.variables` 插值 `{{变量}}`，trim 上限 8000 字；不取 tools/其它 sections/runtime contexts/历史。`askCompanion` 每次 chat/progress/greet 现算并把 `mainPersona` 注入 companion prompt 最前的高优先级块：与主 Agent 同一个人、名字/身份/角色/语气/自定义要求全部继承，同时重申电话侧感官器官、只听听懂/简洁自然口语/有情绪/中英跟随/不执行/不调工具/不编造；dispatch/简报/上下文/含糊确认照旧。**preset 仍是共享零工具 `voice-call`**，未复制 main preset/工具/prompt；per-main 单飞/映射/复用不变；人设切换下一问即时生效，无需重建；不同 main 各自隔离。无 live agent/人设读取失败/空 → 回退默认电话侧人设，不降级。限制：只继承 persona-prefix/suffix；`agent-instructions`（AGENTS.md）或其它非 persona section 的自定义人设不在范围；默认标准 persona 也会被注入再叠加电话侧；每轮 assemble 一次（只读轻量，未缓存）。
- **问候语言**：`POST /greet` body 加 `lang`（client 按 UI/引擎 lang 传 zh/en）；Host 优先按 lang 决定中/英问候，缺省/未知→中文；未传 lang 才保守看简报中**最近≥2条用户消息**是否以英文为主（不再看 assistant/goal/标题/技术词）；greet fallback 与 prompt 同步；`detectBriefLanguage` 改为只看 recent user 消息。Client 只改 greet body 加 lang（其余未动）。
- **最终文件/测试**：Host `index.js` **249,646 B / 5,283 行 / MD5 `171998C312B5C48DCC272EDB4EFC9A72`**（20:08:26，已重载）；Client `client.js` **268,016 B / 4,511 行 / MD5 `C05492D2BCE64348F0D0536E44A4579B`**（19:46:23）。Host **128 passed**；Client split 111 / engine 335 / mic 72 / rate 56 / render 327 / barge 318。未真机：自定义人设会话开通话验证搭档名字/口吻；英语真实 ASR/TTS 听感。

### 2026-12-26.12 发布：v0.2.0 打包（20:15）

- 版本号：`package.json` **0.2.0**；发布 zip 名 **`dsh-voice-call-0.2.0.zip`**（含版本号）。
- 新增 **`AGENT-SETUP.md`**：新设备/新会话接入、**对话 Agent 自动创建流程**、**设定（人设继承/模型/超时/语言/TTS/ASR）**、交互速查、HTTP 端点、数据隐私、验收/限制、排错、新会话上手话术；`INSTALL.md`/`README.md`/`skill/voice-call-ops/SKILL.md` 同步为 v0.2.0 口径（新设备/新会话先读 AGENT-SETUP）。
- 包内 MD：`AGENT-SETUP.md`、`INSTALL.md`、`VOICE-CALL-GUIDE.md`、`README.md`、`docs/DETAIL.md`、`docs/DESIGN.md`、`docs/P1-Step4-评审吸收与改动方案.md`、`skill/voice-call-ops/SKILL.md`。
- 包内**不含** `_dev/`、`metrics.jsonl`、`settings.json`、`companions.json`、历史 Step1–3 交付说明/设计草案。
- 代码快照未变（Host `249,646 B / 171998C312B5C48DCC272EDB4EFC9A72`，Client `268,016 B / C05492D2BCE64348F0D0536E44A4579B`）；测试 Host 128、Client split 111 / engine 335 / mic 72 / rate 56 / render 327 / barge 318。仅改 `package.json` 版本与 docs，不改运行时逻辑。
