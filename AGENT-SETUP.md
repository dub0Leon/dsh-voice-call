# 新设备 / 新会话接入 · 对话 Agent 创建与设定指南（dsh-voice-call 0.2.0）

> 适用包：`@local/dsh-voice-call` **v0.2.0**（bundle 目录，zip 文件名 `dsh-voice-call-0.2.0.zip`）
> 打包快照：2026-12-26 20:15（Host `index.js` 249,646 B / `171998C312B5C48DCC272EDB4EFC9A72`；Client `client.js` 268,016 B / `C05492D2BCE64348F0D0536E44A4579B`）
> **读者**：拿到包的新设备操作者；在这台设备上新开会话、需要部署/排查/设定「通话搭档」的 Agent。
> 文档导航：**本文件=部署与 Agent 创建/设定** → `INSTALL.md`（最短安装步骤）→ `VOICE-CALL-GUIDE.md`（完整语义/边界/版本变更/历史）→ `docs/`（设计、细节、Step4 方案）→ `skill/voice-call-ops/SKILL.md`（给 Agent 的精简协作纪律）。

---

## 0. 30 秒版本：你需要记住的 8 件事

1. 插件是 DSH 的 **bundle**；解压后经由 DSH 插件安装（`plugin_manager install_bundle`，target=解压出的目录），**不是直接装 zip**。安装后 `enabled:true` / `application: applied`，按 DSH 提示重启或刷新。
2. 需要该设备已有 **TTS（Read aloud/文字转语音）** 与 **ASR（speech-to-text/语音输入）**；插件不带模型/Key，缺 TTS 则无声、缺 ASR 则语音识别为空（「仅文字测试」入口已移除，只保留「语音通话」+「通话设置」）。
3. 默认数据写入 `D:/DSH-XI/voice-call/{metrics.jsonl, settings.json, companions.json}`；**建议解压到 `D:\DSH-XI\voice-call\`**，否则改 `cordis.patch.yml` 与配置（`metricsFile`/`settingsFile`/`companionsFile`）。本包不含本机数据。
4. **对话 Agent 不需要手动创建**：给某个主会话第一次点通话（或第一次对它说话/问候）时，Host 会自动为该主会话创建一个独立、零工具、轻量的「通话搭档」会话；映射写入 `companions.json`，挂断后休眠、复用，不依赖 Agent Teams、不是 subagent、不占主会话子任务容量。
5. 搭档是**同一个 Homie 的电话侧感官器官**（负责听和说）：简洁、口语自然、有情绪、中英跟随、ASR 容错、理解指代和真实目的；**不执行、不调工具、不编造**；要执行/修改时由 Host 门禁后把**用户原话**转交主 Agent（running→steer；idle/paused→queue）。
6. 搭档**继承主会话同一人设**：每次提问/问候前现读主会话 live Agent 的生效 persona（`deployment:persona-prefix` + `persona-suffix`，动态变量已求值）并以高优先级块注入；仍严格零工具；不同主会话人设各自隔离、下一问即时跟随；读取失败回退默认电话侧人设。只继承 persona prefix/suffix，不含 AGENTS.md/工具/其它 system sections。
7. **打断/Esc/语音 barge/挂断只停播报，不取消任何主任务**；唯一显式取消入口是设置面板里的**「终止任务」按钮**：先读 `/task-state` 拿 taskId → 内联二次确认（显示目标）→ 只发一次 `POST /cancel {sessionId, taskId}`；Host 核验活跃 SSE + 真实当前 turn/taskId 才 cancel，旧/错/重复 taskId 不 cancel、不影响新任务。任何 HTTP 断连也不 cancel。
8. 默认打开通话**主动用中文问候**（跟随 DSH 界面/系统语言或使用者习惯；英文界面→英文问候；不再因简报里有英文技术词误判）；设置入口只在输入框下方「语音通话」右侧连体齿轮，胶囊是三按钮小药丸（230×65），点三横线只显示**对话内容+麦克风输入电平条**。

---

## 1. 新会话接入的标准流程（给 Agent 的可执行清单）

新会话加载 `voice-call-ops` 技能后，按下面做（先只读确认，再动）：

1. **读文档**：`AGENT-SETUP.md`（本文件）→ `INSTALL.md` → 需要语义/边界时查 `VOICE-CALL-GUIDE.md`（尤其顶部最新版本节）。
2. **环境确认**：
   - DSH Desktop 已安装且能运行（开发/验收版本 `0.3.0-rc.5` Desktop / Electron；其它版本因内部 API 可能不可用，先确认版本）。
   - 确认 profile 路径与当前 bundle 安装位置（例如 `C:\Users\<user>\.dsh\profiles\desktop\`）。
   - 确认该设备有可用的 TTS（Read aloud）和 ASR（speech-to-text 提供方，如 SenseVoice 本地，支持 `auto/zh/en/yue/ja/ko`）。
3. **解压**：把 zip 解压成 `D:\DSH-XI\voice-call\`（目录里直接看到 `package.json`/`index.js`/`client.js`/`cordis.patch.yml` 等）。若换路径，按 §2 改配置。
4. **安装/启用**：
   - `plugin_manager install_bundle`，target = `D:\DSH-XI\voice-call`（或 DSH 插件管理 UI 的本地 bundle 安装）；
   - 确认 `application: applied`、`enabled: true`、`warnings: []`；如未启用，再 `plugin_manager set_plugin target="include:voice-call" enabled=true`；
   - 安装/启用 Host 插件后按 DSH 提示刷新/重启；Client 由 DSH 客户端加载（同一 bundle 的 `client.js`）。
5. **（可选但推荐）安装技能**：把 `skill\voice-call-ops\` 复制到 `%USERPROFILE%\.dsh\skills\voice-call-ops\`；新会话的技能目录就会自动发现 `voice-call-ops`，其中引用本机 `D:\DSH-XI\voice-call\` 的文档路径（路径不同就改 SKILL.md 里的路径）。
6. **自检**（不打开麦也可先看界面）：
   - 输入框下方应该只有 `[语音通话 | ⚙通话设置]` 一组（旧版本的「仅文字测试（不开麦）」已移除）；
   - 点齿轮应打开「通话设置」面板（未在通话时可调语速/允许开口打断/拾音方式；通话中才有终止任务/打断/调试等）；
   - 点「语音通话」→ 首次需授权麦克风 → 顶部出现 230×65 小胶囊（标题=会话名、计时、三键），约 1–2 秒后搭档**主动问候**（中文默认/按界面语言）；点三横线展开：只有对话字幕 + 20 根实时麦克风输入电平条；
   - 说一句话听到答复；按 Esc 或点「打断」只停播报；如要终止任务，打开设置面板点「终止任务」并二次确认；
   - 挂断后胶囊消失；输入框下方恢复 `[语音通话 | ⚙通话设置]`。
7. **查看运行态（需要时）**：`GET /voice-call/status`（可能需 DSH 鉴权/同源工具；用 DSH 的 web/JS bridge 或测试脚本）看 `companion`、`tts`、`asr` 等；`/voice-call/task-state?sessionId=` 看当前是否有在跑任务；详见 §6。
8. **不要做**：不要在通话进行中重载/重启 Host（会断当前轮）；不要把本机 `_dev`/`metrics.jsonl`/`settings.json`/`companions.json` 带入其它设备（本包已排除）。

---

## 2. 新设备部署（详细）

### 2.1 前置条件

- **DSH Desktop（Windows）**：在 `0.3.0-rc.5`（Electron 应用）开发与验证；真独立 OS 小窗未做（Electron 限制，当前为应用内悬浮层）。
- **TTS**：DSH 的 Read aloud / `@deepseek-ai/dsh-text-to-speech`（DeepSeek provider，`stella` 女声默认 / `tide` 男声；24 kHz PCM；无情感/SSML/语速参数，一次只接受 text+voice）。
- **ASR**：DSH 的 speech-to-text（如 `dsh-experimental-speech-to-text-sensevoice` 本地 SenseVoice）；插件客户端请求 `/voice-call/asr?language=auto`，自动识别中/英等（支持列表以 provider 为准）。
- 不需要 Agent Teams、不需要额外 npm 依赖、不需要 Node 运行时（仅测试时开发机用 Node 24.x 跑 `_dev` 脚本）。

### 2.2 解压与配置

```
D:\DSH-XI\voice-call\
  package.json  cordis.patch.yml  index.js  client.js  icon.svg
  locale\zh.json en.json   docs\...   skill\voice-call-ops\SKILL.md
  README.md  INSTALL.md  AGENT-SETUP.md  VOICE-CALL-GUIDE.md
```

- `cordis.patch.yml` 默认配置：`metricsFile: 'D:/DSH-XI/voice-call/metrics.jsonl'`、`ttsFrameMs: 200`、`turnTimeoutMs: 90000`。
- 若解压到别的目录：改 `cordis.patch.yml` 的 `metricsFile`，并在安装后配置里把 `settingsFile`、`companionsFile` 指到新路径；否则仍写默认 `D:/DSH-XI/voice-call/...`（目录不存在时请创建或改配置）。三个数据文件首次使用会自动创建。
- **数据文件**：`metrics.jsonl`（延迟/指标，默认**不含对话正文**）、`settings.json`（语速等，如 `{"speechRate":1}`）、`companions.json`（仅 `主会话ID → 通话搭档会话ID` 映射，无正文）。本包不带这些文件。

### 2.3 安装与启用

在 DSH 的插件页/工具里：
1. 安装本地 bundle：target = 解压出的目录（如 `D:\DSH-XI\voice-call`）。
2. 确认结果 `application: applied`、`enabled: true`、`warnings: []`；若需要启用：`plugin_manager set_plugin` target `include:voice-call`, `enabled: true`（会重载 Host 的 `index.js`）。
3. **切勿在通话进行中重载 Host**；先确认无通话（UI 无「挂断」按钮/胶囊不存在）再启用或重启。
4. 刷新 DSH 窗口后，输入框下方应出现「语音通话 + ⚙通话设置」。

### 2.4 技能安装（让新会话自动学会）

复制 `skill\voice-call-ops\` 到 `%USERPROFILE%\.dsh\skills\voice-call-ops\`（SKILL.md 在目录内）。新会话的技能目录会自动发现它，按技能指南读本机 `AGENT-SETUP.md`/`VOICE-CALL-GUIDE.md`。若你的解压目录不是 `D:\DSH-XI\voice-call`，把 SKILL.md 引用的路径改到你的目录。

### 2.5 首次自检（新设备）

- 语速/拾音设置可在「通话设置」面板调整；语速 0.85×–1.5×（默认 1.0×，播放端变速、音高随速度改变），设置只影响本机。
- 第一次点「语音通话」时，Host 会为当前主会话懒创建搭档会话（侧栏可见「通话搭档 · <会话名>」）；第一次生成可能稍慢，后续复用。
- 若未听到声音：确认 TTS 服务就绪、系统输出设备/音量；若识别不到：确认麦克风权限与 ASR 提供方、`auto` 语言可用；查胶囊下方提示与 `/voice-call/status` 的 `tts`/`asr`/`companion`。详见 §9。

---

## 3. 对话 Agent 是怎样被创建的（自动流程）

源码位置：`index.js` 的 `apply` → `ensureCompanion` / `createCompanion` / `askCompanion` / `handleGreet`。

### 3.1 生命周期

1. **触发**：某个主会话第一次发生需要搭档的动作——`POST /voice-call/greet`（接通主动问候），或 `/voice-call/say` 走到搭档分支（闲聊/进度/或待语义转交的 `other/question`）。
2. **查找映射**：读 `companions.json`（`主会话ID → {voiceSessionId, createdAt, ...}`）；若映射存在且 `sessionController.state({sessionId: voiceId})` 可用、且不是自指/被其它 main 占用，则复用。
3. **懒创建**：没有可用映射 → `sessionController.create({cwd: main 的 cwd, agentPreset:'voice-call'})` 创建独立普通会话；`per-main single-flight`（同一主会话并发首问只建一个）；创建后再检查是否已有别的有效映射，避免覆盖/孤儿；写映射（串行写、await 落盘）。
4. **设定模型**：`agents.get(voiceId)`（缺则 `resolveAgent`）→ `agent.model.select({provider:'deepseek-account', model:'deepseek-flash', reasoningEffort:'low'})`；选择失败视为不可用（`modelSelected:false`），本次回 Host 确定性兜底并下次重试。
5. **命名**：`sessionController.rename({sessionId:voiceId, title:'通话搭档 · ' + 主标题})`。
6. **使用**：`sessionController.prompt(voiceSession, {mode:'queue', requestId,...})` + 监听 `session/event` 取回文本；同一 voice 串行；跨主会话隔离；超时（`companionTimeoutMs` 默认 12s）只 `cancel` **该搭档会话**当前轮，绝不动主会话。
7. **复用/休眠**：挂断不销毁搭档；下次复用。映射失效/自指/重复/agent 不可用 → 丢弃并重建；`companions.json` 只存映射（不存聊天正文）。
8. **清理**：映射文件可安全删除或删掉某条；下次需要会重建（旧搭档会话可能仍留在侧栏，可在 DSH 里手动删）。`/voice-call/status` 的 `companion.companions[]` 可看当前映射/状态；`companion.presetState` 可看 preset 是否 ready。

### 3.2 搭档的 preset 与人格（源码）

- `apply` 里异步注册 **一个共享的零工具 agent preset** `id:'voice-call'`，仅含 `@deepseek-ai/dsh-persona`，config：`prefix: VOICE_COMPANION_PERSONA`、`complete:true`、`includeRuntimeContext:false`。
- 也就是说搭档会话本身**没有任何工具**；不会执行代码/命令，也不会读写文件；它只产生文本，交给 Host 返回给客户端播报或（dispatch 时）由 Host 转交主 Agent。
- `VOICE_COMPANION_PERSONA` 定义在 `index.js`（`export const VOICE_COMPANION_PERSONA = [...]`）：电话侧感官器官定位、简洁自然口语/情绪、中英跟随、ASR 容错/指代/真实目的、dispatch 协议 `@@DISPATCH@@`/`@@HANDOFF@@`、不编造/不执行等。默认 preset 文案可在源码改，但一般不需要：人设继承主会话（见 §4.2）与其叠加。

### 3.3 不可用的降级

- preset 未 ready / 带 preset 创建失败 / 模型选择失败 / 超时 / 空回复：只回 **Host 确定性短句**（`companionKind:'fallback'`、`fallbackReason`），不会创建无 preset 会话、不会 prompt 主会话、不编造；下一次请求会重试预设/模型/映射。
- 已知：`companionReasoningEffort` 默认 `low`（DeepSeek 适配器只有 `off/low/high/max`，无 `medium`；其它值归一化为 `low`）。

---

## 4. 怎样「设定」Agent（配置与自定义）

### 4.1 搭档（companion）侧配置

在 bundle 的 `cordis.patch.yml` 的 `voice-call` 插件 `config` 下，或 DSH 插件配置界面里设置（都可以不设，用默认）：

| 配置键 | 默认 | 说明 |
|---|---|---|
| `metricsFile` | `D:/DSH-XI/voice-call/metrics.jsonl` | 指标文件（不含正文，`storeText` 默认 false） |
| `settingsFile` | `D:/DSH-XI/voice-call/settings.json` | 语音播放设置（speechRate 等） |
| `companionsFile` | `D:/DSH-XI/voice-call/companions.json` | 主会话↔搭档映射 |
| `companionPresetId` | `voice-call` | 搭档的 agent preset id（零工具） |
| `companionModel` | `{provider:'deepseek-account', model:'deepseek-flash', reasoningEffort:'low'}` | 会话级选择；可只写 `{model:'...',reasoningEffort:'high'}` |
| `companionModelId` / `companionProvider` / `companionReasoningEffort` | 与上等价 | 平铺写法；effort 仅 `off/low/high/max` |
| `companionTimeoutMs` | `12000` | 搭档单次回答超时（只 cancel 搭档会话自身当前轮） |
| `greetTimeoutMs` | `6000` | 打开通话时主动问候超时（超时回 Host/本地兜底问候） |
| `briefMaxChars` | `3000`（可调低，200–3000） | 简报硬上限（含更新时间/seq 等） |
| `storeText` | `false` | 调试用；默认指标不存任何对话正文 |
| `ttsFrameMs` | `200` | TTS 分帧（约 200ms） |
| `turnTimeoutMs` | `90000` | 客户端轮次看门狗（客户端超时不会 cancel 主任务） |
| `ttsCaptureSentinel`/`ttsCaptureDir` | 内部诊断用 | 正常不要启用 |

- **模型升级**：`companionReasoningEffort: high`（或 `companionModel.reasoningEffort:'high'`）可提高理解力，延迟/token 会增加；`medium` 不支持；改后下次 `model.select`/映射重选生效。
- **改默认人格**：改 `VOICE_COMPANION_PERSONA` 需要重载 Host；通常不要改——让主会话人设继承即可。
- 前端「通话设置」里的语速/允许开口打断/拾音方式保存在浏览器 localStorage（`dshVoiceCall.callPrefs`、`dshVoiceCall.pickupModes`），下次打开自动读；语速也可由 `/voice-call/settings`（Host `settingsFile`）持久化。拾音方式：仅耳机/仅外放/双选/双取消 → 生效门槛 headset/speaker/speaker(保守)/headset(默认)。

### 4.2 主会话人设如何设定（搭档会继承）

- **搭档不自己定义人设，它继承主会话当前生效的 persona**。Host 的 `resolveMainPersona(mainId)`：取主会话 live agent → `systemPrompt.assemble({scope:agent})` → 只取 `deployment:persona-prefix` 和 `deployment:persona-suffix` 两个 section（过滤 retired）→ 用 `assembly.variables` 插值 `{{变量}}` → 作为高优先级块放进搭档每次 chat/progress/greet 的 prompt 最前（含「你是同一个人的电话侧」叠加重申）。
- **所以：要改搭档的人设/名字/口吻/规则，去改主会话所用 agent preset 的 persona**（DSH 常规方式：`@deepseek-ai/dsh-persona` 的 `prefix`/`suffix` 配置，可用变量如 `{{model}}`、用户资料/动态变量；在 DSH 的 preset/composition 体系里定义；具体写法见 DSH 安装内 `dsh-doc` 技能 `references/compositions.md` 与本机 DSH 文档）。无需在 voice-call 里另设一份；主会话换了 preset/人设，搭档**下一问**就跟着变（无需重建搭档会话）。
- 示例（只示意文本，不是 DSH YAML）：主会话 persona prefix `你是阿岚，老周的工程师搭档，说话干脆、叫我“老板”。` + suffix `不要用感叹号。` → 搭档问候/闲聊/进度都会用阿岚的身份和口吻，同时保持简洁电话口语与“不执行”的电话侧边界。
- **限制（保持零工具/隐私/成本）**：
  - 只继承 `deployment:persona-prefix` + `deployment:persona-suffix`（含其中已求值的动态变量）；**不继承** `agent-instructions`（AGENTS.md）、工具/工具 schema、runtime contexts、其它 system sections、会话历史、system prompt 其它部分；
  - 如果某会话把“自定义人设”放在 AGENTS.md 或别的 section，本搭档不会带过去（回退为默认电话人设 + 原规则）；需要的话把 persona 放进 preset 的 dsh-persona prefix/suffix；
  - 默认的 coding-agent persona 也会被继承（再叠加电话侧规则），不是只对“自定义”人人生效；
  - 主会话无 live agent/assemble 失败/为空 → 当轮不注入、回退默认电话人设（功能不降级）；每次 ask 都会只读 assemble 一次（未缓存）以即时跟变更；上限 8000 字。
- **改主会话模型/推理强度**：属于 DSH 会话/模型设置（不是 voice-call 的配置）；搭档模型另由 `companionModel*` 控制，一般不要盲目升 `high`（成本/延迟）。

### 4.3 语言、人设与开场

- 搭档回复语言**跟随用户当前话语**（中文→中文；英文→自然口语英文；中英混说随主语言）；host 规则型控制也识别英文（progress/pause/resume/terminate/stop-with-doubt 否定/ack/问句等），英文确定性回复用英文。
- **主动问候**：`POST /greet` 的 `lang` 来自 client UI 引擎语言（zh/en）；`lang:'zh'`→中文问候，`lang:'en'`→英文问候；缺省/未知→默认中文；只有没传 `lang` 才保守参考简报中最近 ≥2 条**用户**消息是否明显英文。不再因简报里助手/目标/标题/代码里的英文词误判。
- 问候每次随机开场风格（6 类、不重复上一风格；prompt 要求别总有“嗯”开头）；有回铃 pending 时只播 pending 不重复问候；问候/闲聊/进度/转交都走同一搭档会话，保留上下文。

---

## 5. 交互行为速查（新 Agent 必须遵守/知晓）

| 场景 | 行为 |
|---|---|
| 打开通话（无 pending） | 自动 `/greet` 主动开口（默认中文）；失败兜底「喂，我在呀，怎么啦？」/英文版；你抢先说话就不抢话 |
| 普通聊/问进度 | 搭档直接回（进度只依据 Host 每次现读的真实快照；不编造）；闲聊简短自然 |
| 主人提出实际请求/修正/安排（不必点名工程师） | 搭档以 `@@DISPATCH@@`/`@@HANDOFF@@` + 自然英文/中文过渡话回应；Host 过门禁（活跃 SSE + 真实 taskId）后把**用户原话逐字**交给主 Agent：running→steer（hub attach/确认/闸门），idle/paused→queue；先播过渡话 `ackText`，再等主正文；不把模型改写/确认句交给 main |
| 明确规则控制（中/英文） | pause=暂停可恢复（cancel 当前 turn + paused 标记）；resume=新 prompt 继续；terminate=明确终止；stop-with-instruction（如「停掉，改成…」）；含糊/有疑问先确认或按规则不动作；否定（别停/don't stop）不动作 |
| 语音打断/思考中插话/Esc/按钮/停播/挂断 | **只停本地播报/结束本地轮，绝不 `/cancel`、不 abort 在途 `/say`、不取消主任务**；思考中插话先 hold 旧回复→听清（ASR 有文本才 finalize 旧轮并转新话；空/杂音→恢复旧回复）；连续空识别自动收敛；主任务继续到完成，无活跃通话时结果入 pending 回铃 |
| 终止任务 | 仅设置面板独立「终止任务」：`GET /task-state` →内联二次确认（显示 title·taskId 或 任务 #turn）→`POST /cancel {sessionId, taskId}` 一次；成功恰 cancel 1 次+清理 paused/pendingSteers/watch/hub+播「好，已终止。」；旧/错/无/重复/断连一律不 cancel 新任务 |
| 挂断/来电 | 挂断浮窗消失；不取消主任务；来电胶囊：接听（倾斜听筒）→播报 pending；忽略（拱形挂断）；来电红字「来电显示」保留，通话中无红字 |
| 界面 | 230×65 胶囊：标题=真实会话名（`GET /session-title`）、计时、mic（静音加斜线；闭麦不显示文字）、三横线、拱形听筒挂断；三横线展开只显示对话记录+20 根实时麦克风电平条；输入框下方只有 `[语音通话 | ⚙通话设置]`（无「仅文字测试」）；设置面板含状态/延迟/P50/P95/轮数/语速/打断开关/拾音方式独立双选/打断(Esc)+「只停播报，任务继续跑」/说完了/终止任务/调试（通话中）等；语速 0.85–1.5×；设置与位置存 localStorage（位置 key `dshVoiceCall.floatPos.v3`） |
| 录音/提示音 | `ASR` 自动语言（`language=auto`）；TTS 整句缓冲防炸音、句间 180ms 自然停顿；通话/来电期间静音 DSH 本窗口内其它音频（如余额小鲸鱼“叮咚”），不动系统/其它软件/其它设备，挂断恢复；我们自己 TTS 用白名单 AudioContext |

> 完整语义边界（steer/pause/terminate 各分支、回执、pending、断线、重连、兼容字段等）见 `VOICE-CALL-GUIDE.md`；本文只做部署与总览。

---

## 6. HTTP 端点（同源 `/voice-call/*`；部署/排查用）

| 方法/路径 | 用途 |
|---|---|
| `POST /greet` `{sessionId, lang?}` | 主动问候；有 pending 时不调用；返回 `{ok,replyText,companionKind,briefMs,...,fallbackReason}` |
| `POST /say` `{sessionId, text}` | 对话/进度/规则控制/dispatch 主入口（返回 action: reply/chat/steer/stop/pause/resume/terminate/ignore…；dispatch 带 `companionDispatched:true, ackText`） |
| `GET /events?sessionId=` | SSE 订阅主会话事件（活跃订阅是执行门禁之一） |
| `GET /task-state?sessionId=` | 只读 `{ok,sessionId,running,taskId,turnId,paused,title?}`（终止按钮用） |
| `POST /cancel` `{sessionId, taskId}` | **唯一 HTTP 显式终止**；须活跃 SSE+真实当前 turn/taskId；缺/错/旧/重复不 cancel |
| `GET /status` | 运行状态（`companion` 预设/模型/映射/统计、`tts`、`asr` 等；无正文） |
| `GET /session-title?sessionId=` | 会话标题（胶囊标题回退「语音通话」） |
| `POST /settings` `{speechRate}` / `GET /settings` | 语速保存（0.85–1.5×） |
| `GET /pending?sessionId=`、`POST /pending/ack` | 无活跃订阅时完成的轮次回铃；来电胶囊用 |
| `POST /asr?language=auto`（raw WAV） | 调 DSH speechToText 转写；client 默认 `auto` |
| `POST /tts`（TTS 合成流） | Host 调 textToSpeech 合成返回 PCM 帧 |
| `GET /metrics` | 指标读取（默认无正文） |

（路由的具体请求/响应字段、错误码以 `index.js` 与 `VOICE-CALL-GUIDE.md` 为准；非列出的 `/chat` 等为旧兼容端点，新接入不需要用。）

---

## 7. 文件、数据与隐私

- **代码**：`index.js`（Host）、`client.js`（Client UI+引擎）、`cordis.patch.yml`（bundle 配置）、`package.json`、`locale/`、`icon.svg`。
- **文档**：本文件、`INSTALL.md`、`VOICE-CALL-GUIDE.md`、`README.md`、`docs/DETAIL.md`、`docs/DESIGN.md`、`docs/P1-Step4-评审吸收与改动方案.md`、`skill/voice-call-ops/SKILL.md`。
- **运行数据（包内不含，首次自动创建）**：`metrics.jsonl`（延迟/阶段指标、`action`、`error`、companion 元数据、长度/hash；`storeText` 默认 false 不存正文）；`settings.json`（speechRate）；`companions.json`（仅映射）。brief/记忆（`briefCache`、`paused`、`pending`、`steer` 队列等）是内存态，重启丢；`companions.json` 保留映射；记录正文绝不写入 companions。
- 分享/换设备时只打包代码+文档+skill，**不要**带 `_dev`、`metrics.jsonl`、`settings.json`、`companions.json`（本 zip 已排除）。

---

## 8. 验收 / 已知限制（0.2.0 快照）

- **开发机已验证测试**（Node 24.x；测试脚本在源码目录 `_dev/`，本 zip 不含）：`host-test.mjs` **128 passed**；`client-split-test.mjs` 111 / `client-engine-test.mjs` **335** / `client-mic-test.mjs` 72 / `client-rate-test.mjs` 56 / `client-render-test.mjs` **327** / `client-barge-test.mjs` 318 断言全过。
- **真机已验（开发机）**：非文字/语音通话、主动问候（中文默认/英文）、搭档英文回复与 TTS 播放、进度/闲聊延迟、胶囊 UI（230×65、三横线对话+电平条、设置齿轮面板、拾音方式双选/双取消、闭麦无文字）、挂断消失；`/greet` 等指标记录。
- **尚未真机/待验**：长任务中 Esc/语音打断/挂断继续到完成（桩测试覆盖）、真实点「终止任务」全流程、真实麦克风电平条观感/深浅主题、英文 ASR/TTS 听感、自定义人设会话的开通话口吻、独立 popup 窗口设置入口（Electron 主路径同页浮层由 dock gear 控制；独立浏览器 popup 无胶囊齿轮后其内无设置入口——主路径不受影响）。
- **限制**：真独立 OS 小窗不做；暂停=可恢复暂停（cancel+paused，继续新 prompt 非原地续传）；TTS 无情感/SSML/语速参数（仅 stella/tide、播放端 speechRate）；模型只有 off/low/high/max（无 medium），默认 low；搭档会话历史自然增长，无 maxTokens/压缩入口；简报读取依赖主会话 live agent（冷会话/无 live agent 时回退最少信息）；`/cancel` 依赖活跃 SSE；半开旧 SSE 在 ping 前可能被当活跃（P2）；fetch 无超时（P2）；`/say stop-with-instruction` cancel 未并入 taskId 去重（窄窗 P2）；四阶段计划中 ②记忆/①语义/④流式提速尚未实施（见 `docs/P1-Step4-评审吸收与改动方案.md`）；旧 `frontDesk/progressProbe` 字段/代码 deprecated 保留未用。

---

## 9. 故障排查（新设备）

| 现象 | 检查/处理 |
|---|---|
| 输入框下方没有「语音通话」 | bundle 是否安装且 `enabled:true`；Host 是否已重载/DSH 是否重启；当前窗口是否同一 profile；看插件页日志。 |
| 通话有字幕没声音 | TTS 服务是否启用/就绪（Read aloud/DeepSeek provider）；系统输出设备/音量；测试「通话设置」面板里 TTS 首音指标；看胶囊下方错误提示。 |
| 说话没识别/语音轮一直 asr-empty | 麦克风权限；ASR provider 就绪；`/asr?language=auto` 是否被当前 provider 支持（SenseVoice 支持 auto/zh/en/yue/ja/ko）；连续空识别会自动半双工/重校准（P2 保护）；也可用设置面板里的「文字测试（跳过麦克风）」调试输入（通话中）。 |
| 搭档不回答/回兜底句 | 看 `/status.companion` 的 `presetState/modelSelected/lastError/fallbackReason`；模型/provider 是否可用；映射是否 stale（删 `companions.json` 对应项或整个文件后重试）；`model.select` 失败会 fallback 且下次重试。 |
| 搭档人设不对 | 确认主会话当前 preset 的 dsh-persona prefix/suffix；搭档只继承这两个 section；AGENTS.md/其它 section 不会带；主会话无 live agent 时回退默认电话人设。 |
| 我的“仅文字测试”按钮不见了 | v0.2.0 按主人要求彻底移除该入口，仅保留「语音通话」+设置齿轮；文字调试输入在通话中设置面板的「文字测试（跳过麦克风）」折叠里。 |
| 想终止任务找不到/点了没反应 | 展开「通话设置」→「终止任务」→内联二次确认目标（title·taskId/任务#）；无任务/任务已切换会被拒（不误伤新任务）；慢网/无响应为 P2 fetch 超时未加。 |
| 通话中重载 Host | **不要**：会中断当前轮/通话；确认无通话（没有挂断按钮/胶囊）再重载。 |

---

## 10. 新会话上手：最短话术（可直接用）

> 我是新会话/新设备。请先读 `D:\DSH-XI\voice-call\AGENT-SETUP.md` 和 `skill\voice-call-ops\SKILL.md`，按「新会话接入标准流程」确认 DSH/TTS/ASR 与 bundle 安装状态；如未安装则按 `INSTALL.md` 解压安装并启用；用 `/voice-call/status` 确认 companion/tts/asr；告诉用户入口只有 `[语音通话 | ⚙通话设置]`，打开通话应出现 230×65 胶囊并中文主动问候；有任何通话/人设/转交/取消问题按 AGENT-SETUP §5/§9 与 `VOICE-CALL-GUIDE.md` 排查。通话进行中不要重载 Host。

---

## 11. 版本记录（文档）

- **0.2.0（2026-12-26 20:15）**：本包。整合至 2026-12-26.11：每主会话独立搭档、零工具 preset、简报/执行门禁、自然转交、active greet（默认中文/跟随界面语言）、人设继承、安全 thinking barge、音频守卫、“叮咚”通话内静音、独立终止任务按钮、打断/取消隔离（含断连不 cancel、client 不 abort /say）、UI 重构（三横线仅对话+电平条；设置入语音通话连体齿轮；拾音方式独立双选；闭麦无文字；dock 仅语音通话+设置）、英语能力、ASR `auto`。
- 详细逐次增补（.1–.11）见 `VOICE-CALL-GUIDE.md` 各节与 `_dev/`（开发机）；新设备只需读本文件 + `INSTALL.md` + 需要时查 GUIDE。

*本文件与包内代码同版本；改动代码后请同步更新本文件的文件哈希/测试数/版本号。*
