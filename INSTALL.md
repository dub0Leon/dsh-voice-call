# DSH 语音通话插件 · 安装与新设备测试指南（v0.2.0）

> 包：`@local/dsh-voice-call` **v0.2.0**（zip：`dsh-voice-call-0.2.0.zip`）。构建快照 2026-12-26 20:15：Host `index.js` 249,646 B / `171998C312B5C48DCC272EDB4EFC9A72`；Client `client.js` 268,016 B / `C05492D2BCE64348F0D0536E44A4579B`。
> **完整部署 + 对话 Agent 创建/人设设定**：先读 `AGENT-SETUP.md`（新会话/新设备推荐入口）。完整语义/边界/版本变更查 `VOICE-CALL-GUIDE.md`；设计记录在 `docs/`；给 Agent 的精简协作纪律在 `skill/voice-call-ops/SKILL.md`。

## 0. 前提

- **DSH Desktop（Windows / Electron）**，开发与验证版本 `0.3.0-rc.5`；其它版本可能因内部 API 变动不可用。
- 该设备需已有并启用 **TTS（Read aloud / 文字转语音）** 与 **ASR（语音输入 / speech-to-text，如 SenseVoice 本地）**。本插件不带模型/Key、不需要额外 npm 依赖、不需要 Agent Teams。
  - 没有 TTS → 有字幕但没声音；没有 ASR → 语音轮识别为空（可在通话中「通话设置 → 文字测试（跳过麦克风）」用文字调试输入）。
- 需要 Node 仅用于运行测试（开发机为 Node 24.x）；运行插件本身不需要额外 Node 环境。

## 1. 解压到固定路径（推荐）

解压本 zip，得到：

```
D:\DSH-XI\voice-call\
  package.json  cordis.patch.yml  index.js  client.js  icon.svg
  locale\docs\skill\voice-call-ops\
  README.md  INSTALL.md  AGENT-SETUP.md  VOICE-CALL-GUIDE.md
```

默认数据路径是绝对路径 `D:/DSH-XI/voice-call/`：`metrics.jsonl`、`settings.json`、`companions.json`（首次使用自动创建；本包**不含**这些数据）。建议就解压到这里。若换目录：改 `cordis.patch.yml` 的 `metricsFile`，并在插件配置中把 `settingsFile`、`companionsFile` 设到新目录（或创建默认目录）。

## 2. 安装并启用

1. 用 DSH 插件管理（或 `plugin_manager install_bundle`，target = 解压后的**目录** `D:\DSH-XI\voice-call`；不能直接装 zip）安装。
2. 确认 `application: applied`、`enabled: true`、`warnings: []`；未启用时 `plugin_manager set_plugin target="include:voice-call" enabled=true`。安装/启用会重载 Host，按 DSH 提示刷新或重启。
3. **通话进行中不要重载 Host**；先确认没有通话（UI 无「挂断」按钮/胶囊）再重载。

## 3. 安装技能（可选但推荐）

复制 `skill\voice-call-ops\` 到 `%USERPROFILE%\.dsh\skills\voice-call-ops\`（目录内 `SKILL.md`）。新会话会通过技能目录自动发现它并先读本机 `AGENT-SETUP.md`。若解压目录不同，改 SKILL.md 里引用的路径。

## 4. 首次测试

1. 打开任意会话，输入框下方应只有 **`[语音通话 | ⚙通话设置]`** 一组（v0.2.0 起「仅文字测试（不开麦）」入口已按主人要求彻底移除）。
2. 点「语音通话」→ 首次允许麦克风 → 顶部出现 **230×65 小胶囊**（标题=会话名、计时、三键：麦克风 / 三横线 / 拱形挂断），约 1–2 秒后搭档**主动问候**（默认中文，跟随界面/系统语言；英文界面则英文）。
3. 点三横线展开：只显示**对话字幕 + 20 根实时麦克风输入电平条**（静音/无声时电平条归零/静止；无其它设置或状态文字）。再点收起。
4. 齿轮（输入框下方、语音通话右侧连体）打开**通话设置面板**：未通话时可调语速（0.85–1.5×）/允许开口打断/拾音方式（耳机、外放两个独立开关：可双选、可双取消；选中带 ✓ 高亮；双选=更保守外放门槛，双不选=默认耳机）；通话中才有打断(Esc)（只停播报，任务继续跑）/说完了/终止任务/调试输入等。
5. 点击闭麦：胶囊不显示「已静音（麦克风已关闭）」文字，只靠麦克风图标斜线/高亮表示。
6. 点「语音通话」听搭档问候并对话；说「进度怎样」「改成…」等测试；挂断点右侧拱形听筒（挂断后浮窗消失、不取消主任务）。
7. 想终止主任务：设置面板点独立**「终止任务」**→ 内联二次确认（显示目标）→ 确认；按 Esc/语音打断/挂断**不会**取消任务。

## 5. 新设备/新会话部署要点（详见 AGENT-SETUP.md）

- 每个主会话第一次通话/问候时，Host 自动创建一个独立、零工具、轻量的「通话搭档」会话（侧栏标题「通话搭档 · <会话名>」），映射写入 `companions.json`（只存映射，无正文）；挂断休眠、下次复用；不需要手动建 Agent、无需 Agent Teams。
- 搭档与主会话**同一人设**：自动继承主会话生效 persona 的 `deployment:persona-prefix` + `persona-suffix`（每次提问/问候前现读、变量求值），再叠加电话侧感官规则；**仍零工具**；不同主会话各自继承、不串；主会话换人设下一问即跟着变；无 live agent/读取失败→回退默认电话侧人设。自定义主会话人设请在 DSH 的 agent preset / `@deepseek-ai/dsh-persona` 里设；AGENTS.md/其它 system section/工具不会带过去。
- 模型默认 `deepseek-account / deepseek-flash / reasoningEffort:'low'`（可用 `companionModel` 等配置覆盖；DeepSeek 适配器只有 off/low/high/max，无 medium）；可调超时/简报上限等，见 AGENT-SETUP §4。
- 说实际请求/修正（不必点名工程师）→ 搭档识别带 `@@DISPATCH@@`/`@@HANDOFF@@` + 一句自然过渡话 → Host 校验活跃通话与真实任务 ID 后把**你的原话**转交主 Agent（运行中 steer、空闲/暂停 queue）；纯闲聊/进度由搭档接（进度读 Host 实时快照）。
- 通话/来电期间只静音 **DSH 本窗口内**其它音频（如余额小鲸鱼“叮咚”），不动系统/其它软件/其它设备；挂断恢复。

## 6. 本包不含（避免带入本机数据）

- 不含 `_dev/`（测试、备份、抓包、审计报告、历史交付说明）、`metrics.jsonl`、`settings.json`、`companions.json`、历史 Step1/2/3 交付说明与设计草案。
- 因此新设备首次打开会新建 metrics/settings/companions；不会带入本机对话记忆/映射/设置。

## 7. 排错 / 已知限制

- 无声：确认 TTS 已启用、输出设备/音量；有字幕无声音说明 ASR/文本链路可能正常；看 `/voice-call/status` 的 `tts`。
- 识别不到：查麦克风权限/ASR provider；client 请求 `/voice-call/asr?language=auto`（SenseVoice 支持 auto/zh/en/yue/ja/ko）；连续空识别会自动退回半双工/重校准。
- 按钮不出现：确认 bundle 安装/启用、Host 已重载/DSH 重启、当前窗口同一 profile。
- 限制：真独立 OS 小窗不做（Electron 应用内浮层）；暂停=可恢复暂停（非冻结）；TTS 仅 stella/tide 两音色，无情感/SSML/语速参数；模型无 medium 档；搭档历史自然增长；②记忆/①语义优先路由/④流式提速尚未实施（见 `docs/P1-Step4-评审吸收与改动方案.md`）；P2：fetch 无超时、半开 SSE、stop-with-instruction 去重窄窗等；独立浏览器 popup 无胶囊齿轮（设置入口只在主窗 dock，由同页 activeCallBridge 控制 Electron 浮层）。
- 更多见 `AGENT-SETUP.md` §8–§9 与 `VOICE-CALL-GUIDE.md`。

*版本 0.2.0 · 2026-12-26 20:15*
