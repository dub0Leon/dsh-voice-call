# DSH 语音通话插件 · 安装指南（v0.3.2）

> 适用安装包：`dsh-voice-call-0.3.2.zip`（580,770 字节）
> SHA256：`a9c2a560d0cda0c8a63e0c5197251014fd7a472c828e3360e302b567fb3bc5cd`
> 完整改动：[CHANGELOG.md](./CHANGELOG.md) · 新设备/新会话接管：[AGENT-SETUP.md](./AGENT-SETUP.md) · 使用手册：[VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md)

## 1. 前置条件

- **DSH Desktop**（Windows / Electron；本版在 DSH `0.3.0-rc.5` 上开发与验证，其他版本可能不兼容）。
- DSH 已启用 **TTS（文字转语音 / Read aloud）** 与 **ASR（语音输入 / speech-to-text）**。
- 推荐使用 **SenseVoice 本地识别**（`speech-to-text` provider 的 `sensevoice-local`）；想提高准确率可按下文第 7 节切换 fp32（可选）。
- 插件**不自带模型与密钥**，无额外 npm 依赖；不需要开启 Agent Teams。
- 下载后请确认文件大小 / SHA256 与上表一致。PowerShell 校验示例：

```powershell
Get-FileHash .\dsh-voice-call-0.3.2.zip -Algorithm SHA256
# 应为 a9c2a560d0cda0c8a63e0c5197251014fd7a472c828e3360e302b567fb3bc5cd
```

## 2. 安装步骤

1. 解压 `dsh-voice-call-0.3.2.zip` 到 **`D:\DSH-XI\voice-call\`**（建议路径，与默认数据目录一致）。
   - 换路径时请按包内说明修改 `cordis.patch.yml` 与 `metricsFile` / `settingsFile` / `companionsFile`。
   - 解压后目录内应有 `index.js`、`client.js`、`package.json`、`cordis.patch.yml`、文档、`locale/`、`skill/` 等 19 个文件（不含任何模型/音频/个人数据）。
2. 在 DSH 中安装并启用该本地 bundle（二选一）：
   - 插件管理界面：把解压目录作为本地 bundle 目标安装 / 启用；
   - 或让 DSH 里的 Agent 调用 `plugin_manager install_bundle`（target 为解压目录；不能直接安装 zip）。
3. 确认结果为 `enabled: true` / `application: applied`。
4. 按提示 **刷新页面或完整重启 DSH**。
   - 更新插件时：**通话进行中不要重载 Host**（会断线）；等通话结束后再重载，或直接完整重启。
5. （推荐）安装技能：把包内 `skill\voice-call-ops\` 复制到

   ```text
   %USERPROFILE%\.dsh\skills\voice-call-ops\
   ```

   之后新开的会话会自动发现该技能（内含部署/设定/排错入口）。
6. 打开任意会话 → 输入框下方点击「语音通话」→ 允许麦克风 → 出现通话胶囊并先听到搭档问候 → 直接说话。
   - 想调语速、换拾音方式（耳机/外放）、允许/关闭开口打断、终止任务：点「语音通话」右侧的 ⚙ 通话设置。

## 3. 升级 / 覆盖安装（v0.2.0 → v0.3.2）

- 直接用新版文件覆盖原安装目录（或解压到同一路径），然后重载插件或完整重启 DSH；刷新页面加载新 Client。
- 本版为 **0.3.2**；旧的 `dsh-voice-call-0.2.0.zip` 安装包不再是最新版本。
- 如使用 DSH 本地覆盖配置，请确认 `cordis.patch.yml` 与你的路径/端口设置一致；修改配置后需重启 DSH。
- 旧版的记忆/指标文件均为本地文件，不会被安装包覆盖；升级前如需保留可自行备份。

## 4. 验证安装成功

- DSH 的插件列表里 `@local/dsh-voice-call` 为 enabled / applied。
- 会话输入框下方出现「语音通话」入口；点开后出现 230×65 px 胶囊并先听到问候。
- 说一句话：文字与语音逐句出现（字幕跟着语音走）；说「嗯」「然后……」时不再被机械接话。
- 说「先聊聊」后提出一个修改需求：应只暂存草稿、不开始执行；明确说「开始做吧 / 好了，去做吧」才交付。
- 对方说话时插话：播放很快停止，不续播旧回复，后台任务不受影响；挂断也不会取消任务。
- 任务运行中问「进度怎样」：只按真实任务快照回答。

## 5. 第一次使用的小提示

- 外放时回声更大，建议先戴耳机测试；设置里可分别打开/关闭「耳机」「外放」拾音方式。
- 先听完再办是新默认：低风险任务会暂存草稿并在一小段安静后自动提交；高风险任务/修改已有任务会先复述确认；说「先不要动 / 还没说完」可保持草稿不启动。
- 如果它问到「可以？」「行吗」——那是问题，不是执行授权；请明确说「开始做吧」「好了，去做吧」。
- 说「说完了」可立即结束当前收音，不必等静音窗口。

## 6. 设置与可选调整

- 语速、开口打断开关、拾音方式、最近延迟统计：在「⚙ 通话设置」里调整。
- 搭档模型：默认 `deepseek-account / deepseek-flash`；推理档自适应（简单场景 `off`，复杂指代/授权/修订/长句等 `low`），可在设置中显式覆盖。
- TTS 预热默认开启（接通时发一个极小预热请求并立即取消，不播放、不进字幕与指标）；可在插件选项中 `ttsWarmup: false` 关闭。
- 若频繁外放回声干扰，优先使用耳机，或关闭/开启「外放」拾音选项再做对比。

## 7. 可选：提高本地识别准确率（SenseVoice fp32）

安装包**不包含模型**。若觉得本地语音识别错误偏多，可把 DSH 的本地 SenseVoice 权重从 int8 换成官方非量化 fp32：

1. 下载官方 `model.onnx`（约 938 MB，Hugging Face 固定修订 `csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17`，commit `2365baeacb507f821a0c8120fcee3d484dba7a07`），放到：
   `%USERPROFILE%\.dsh\speech-to-text\sensevoice\models\sensevoice-onnx\model.onnx`
   同目录保留 `tokens.txt`；**保留原有 `model.int8.onnx` 以便回退**。
   文件大小 937,617,178 字节；SHA256 应为 `977016bd9c79f9eb343430b5cc305e07ab64d5212dff41b0dcfa1694bee9a8cb`。
2. 在 DSH profile 的 `cordis.patch.yml` 中加入（或在已有条目上修改）：

```yaml
- id: speech-to-text-sensevoice
  name: "@deepseek-ai/dsh-experimental-speech-to-text-sensevoice"
  config:
    precision: fp32
    dataRoot: "C:/Users/<你的用户名>/.dsh/speech-to-text/sensevoice"
    threads: 2
```

   （其余参数可沿用 DSH 默认或你已有配置；修改前请备份该文件。）
3. **完整重启 DSH**（仅刷新页面不够），让 `speech-to-text` provider 重新加载。
4. 重启后观察：首通识别是否正常；首次加载会比 int8 慢一些、内存占用更大（本地参考：fp32 加载约 2.35 秒 / 6 秒音频推理约 0.40–0.47 秒；int8 约 1.57 秒 / 0.30–0.32 秒）。真实准确率提升因口音、噪声、设备而异，务必自己对比后再决定。
5. 回退：删掉上述覆盖条目，或把 `precision` 改回 `int8`，重启 DSH 即可。

> 注意：fp32 不会让所有场景都明显更准；如果主要问题是外放回声/环境噪声，戴耳机、靠近麦克风、安静环境通常更有效。

## 8. 排错

| 现象 | 处理 |
|---|---|
| 没有「语音通话」入口 / 插件未启用 | 检查插件安装目录与 `package.json` 版本；重新安装并在 DSH 刷新或完整重启 |
| 没声音 / 没听到问候 | 确认系统音量、DSH TTS 可用；查看是否开启了静音（麦克风斜线）；确认页面已刷新到最新 Client |
| 文字出现但语音迟/无 | v0.3.2 起文字逐句随语音出现；若某句 TTS 失败则该句不会显示在实时字幕。持续无声请检查 DSH TTS 与网络 |
| 听不到你说话 / 经常没听清 | 戴耳机或靠近麦克风；关闭外放拾音或换成耳机模式；检查 DSH ASR 是否可用；可试用 fp32 |
| 打断不灵敏 | 设置里确认「允许开口打断」开启，并选对拾音方式（耳机/外放）；外放回声大时门槛更高属正常 |
| 草稿一直不开始 | 它可能听到了「先聊聊/还没说完/先不要动」，或任务被判定为高风险需要确认；明确说「开始做吧」或「算了」 |
| 问「进度」没反应/不对 | 确认主任务确实在运行；搭档只按真实任务快照回答，不编造 |
| 需要停止主任务 | 打开「⚙ 通话设置」→「终止任务」→ 看清目标并二次确认；普通挂断/打断不会取消任务 |

更多行为规则见 [VOICE-CALL-GUIDE.md](./VOICE-CALL-GUIDE.md)，完整变更见 [CHANGELOG.md](./CHANGELOG.md)。

*版本 0.3.2 · 2026-12-27 · 版权人 dub0Leon · Freeware License*
