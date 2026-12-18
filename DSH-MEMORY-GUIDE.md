# 给 DSH 的记忆接入与后台自动同步指南

适用：**Windows x64 公开版 v0.1.3**（采用同一套 `main.cjs` 与「本机书架」的版本）。  
读者：其他用户的本地 DSH（DeepSeek Harness）或开发者。

目标：把用户自己的记忆送进《星汐群岛》的「本机书架」，以后每天自动同步；**不弹游戏窗口**，也不关闭用户正在玩的游戏。

> 这是给助手的进阶说明，不是普通玩家必需的教程。普通玩家可以在游戏内「设置 → 启动 → 管理联动 → 本机书架」手动导入。  
> 机制按 v0.1.3 的实际代码整理。游戏更新后先重新阅读新版 `resources/app/main.cjs` 与 `联动说明.md`，不要假定内部接口永远不变。

## 先记住四条

1. **不要用 UI 自动化导入，不要为了导入而打开/弹出自用版窗口。** 用程序已有的隐藏测试窗在后台跑完就关。
2. **不要关闭或重启用户正在玩的普通游戏窗口。** 如果它正在运行，本次同步延后；等用户退出后（或下次登录）再跑。
3. **所有记忆只能留在本机用户数据目录。** 不要上传到 GitHub、Release、Issue，也不要把记忆包放进程序目录或公开仓库。
4. DSH 授权通道目前未配置签名公钥，不能伪造 `dsh` 包。用本机 `nana-memory-package v1` 导入本机书架即可。

## 1. 程序与 profile 在哪里

- 默认公开版 profile：`%APPDATA%\Starwake Isles\release`
- 若同机有自用版：`%APPDATA%\Nana Islands\local`
- 具体路径以程序目录 `resources/app/main.cjs` 的 `profile` 计算为准（版本/版别不同可能不同）。
- 记忆的数据库在 profile 的 IndexedDB 中；不要手工改 `starwake-link.v1` 加密文件，也不要直接编辑 LevelDB。

`main.cjs` 有一个给自动测试用的参数：

```
--island-test=qa-<只允许字母、数字、连字符，最多 48 字符>
```

带这个参数时，窗口会被设为 **opacity:0、skipTaskbar:true、showInactive()、忽略鼠标**；它使用 `<exe 所在目录>\..\test-profiles\<qa-name>` 作为 profile。这个隐藏窗只存在几秒，不显示 UI、不抢焦点。

## 2. 记忆包格式：`nana-memory-package v1`

从用户自己的记忆导出生成（只写到本机临时文件）：

```json
{
  "schema": "nana-memory-package",
  "version": 1,
  "title": "我的记忆",
  "records": [
    {
      "id": "mem:2026-12-17-001",
      "label": "一条记忆的标题",
      "category": "事件",
      "state": "active",
      "date": "2026-12-17",
      "type": "事件",
      "summary": "正文或摘要",
      "keywords": ["关键词"],
      "status": "active"
    }
  ],
  "links": []
}
```

- 文件不超过 20 MB，记录不超过 20000 条。
- `category` 只能是九个固定领域之一：`规则 人物 项目 语感 知识 事件 成长 群 工具`。其他分类要在生成时映射，或由 `plan(...,{mapping:{}})` 指定。
- `id` 只允许字母/数字（含中文）和 `_ - . : # / @`，**不要使用 `[` `]`**。过长的自动 ID 请用稳定哈希。`label` ≤200，`summary` ≤4000，`keywords` 最多 24 项。
- `date` 必须是 `YYYY-MM-DD`；`precision` 可省（默认 .5）。
- `links` 的 `source`、`target` 必须都是文本记录里的 `id`。分类父节点不是卡片，不能假装成 link。
- 私密/受限记录不要绕过导入器的过滤；疑似密钥会被拦。规则/设定以用户自己提供且允许导入的范围为准。

## 3. 后台注入步骤（不显示窗口）

以下在用户的 Windows 会话中执行（普通权限即可）。建议把这两个路径做成变量：`<EXE>` 为当前 `星汐群岛.exe`，`<PROFILE>` 为对应版别的真实 profile。

### 3.1 先看普通自用/公开版是不是已经在运行

按 exe 路径或进程命令行判断有没有**普通实例**（没有 `--island-test` 的 `星汐群岛.exe` 主进程）。

- 在运行：**停止本次同步，记日志/改天补跑**；不要关窗口、不要抢同一个 profile。
- 没在运行：继续。

### 3.2 建目录联接，让隐藏测试窗读取真实 profile

`main.cjs` 的 `--island-test` profile 路径是：

```
<EXE 所在目录>\..\test-profiles\qa-dsh-memory-sync
```

把该路径建成指向 `<PROFILE>` 的 **目录联接（Junction）**，例如 PowerShell：

```powershell
$qaLink = '<EXE 所在目录>\..\test-profiles\qa-dsh-memory-sync'
New-Item -ItemType Directory -Force (Split-Path $qaLink) | Out-Null
New-Item -ItemType Junction -Path $qaLink -Target $PROFILE | Out-Null
```

不要复制 profile 来回覆盖；联接即可让游戏用原来的 IndexedDB。**普通实例运行时不要做这一步或启动隐藏实例。**

### 3.3 启动隐藏测试窗

```text
<EXE> --island-test=qa-dsh-memory-sync --remote-debugging-port=9334 --remote-allow-origins=*
      --mute-audio --disable-backgrounding-occluded-windows
      --disable-features=CalculateNativeWinOcclusion --disable-renderer-backgrounding
      --disable-background-timer-throttling
```

隐藏窗由测试模式自己用 `showInactive()` 显示为透明窗。**不要再调用 `Page.bringToFront`**（那是普通可见窗口用的）。连接 `http://127.0.0.1:9334/json/list` 的 page WebSocket，用 CDP `Runtime.evaluate`（`awaitPromise:true, returnByValue:true`）执行页面 API。

### 3.4 切到本机书架，再走游戏自己的导入逻辑

先确认记忆来源是本机书架（返回的 `mode` 应为 `archive`）：

```js
await fetch('/island-memory', {
  method: 'POST',
  headers: {'X-Starwake': 'memory', 'Content-Type': 'text/plain'},
  body: 'archive'
}).then(r => r.json())
```

页面如果还不是记忆星象，先打开 `/assets/fusion/index.html`，然后**轮询等到**：

```js
(() => {
  const d = window.__nanaData;
  if (!d) return false;
  const s = d.status();
  return s.seed === 'archive' && s.applied && !s.pending;
})()
```

到 true 之后再导入（`packageText` 是你的 JSON 字符串；别把整份实体记忆打印到日志）：

```js
const file = new File([packageText], 'memory.nana.json', {type: 'application/json'});
const parsed = await __nanaData.parse(file, {allowPrivate: false});
if (!parsed.ok) throw Error(parsed.why || 'bad package');
const plan = __nanaData.plan(parsed, {mapping: {}, conflict: 'update', similar: 'import'});
const changed = plan.counts.add + plan.counts.update;
if (changed > 0) {
  const result = await __nanaData.commit(parsed, plan, {label: 'DSH 每日记忆同步'});
  if (!result.ok) throw Error(result.why || 'commit failed');
}
return JSON.stringify({before: plan.counts, after: __nanaData.status().cards});
```

说明：

- `conflict:'update'` 表示源里同一 `id` 的新版本会更新书架；如果用户手工编辑过同一条，且不希望被源覆盖，改成 `'keep'` 并记录冲突给用户。
- `similar:'skip'`/`'import'` 控制标题+日期+分类相同的疑似重复。默认想要去重就用 `'skip'`。
- 真正改动后 `commit` 会保留可回滚历史；当天数据没变时 `plan.counts.add + plan.counts.update === 0`（这时不要调用 `commit`），不会重复插入。
- 游戏不会因为源里删除某条而自动删除书架记录；需要的话由用户决定是否手动撤销。

### 3.5 关闭隐藏窗

完成后只需对 page 执行 `window.close()`，并确认 **只带 `--island-test=qa-dsh-memory-sync`** 的进程退出。不要启动普通游戏窗口，也不要发送“打开游戏”的 UI 操作。9334 调试端口随即关闭，不要长期常驻。

## 4. 每天 00:00 自动同步 + 关机/睡眠后开机补跑

推荐用 Windows 任务计划程序给同一个同步程序挂两个触发器：

1. **每天 00:00**（用户本地时区，如 HST）
2. **当前用户登录时（AtLogOn）** ← 0 点关机/睡眠时，开机登录后补跑

并开启：

- `StartWhenAvailable = true`（错过时尽快补跑）
- 允许电池供电启动、不要因为切换到电池而停止
- 只对当前登录用户、普通权限（Interactive token）运行
- `MultipleInstances = IgnoreNew`，执行时限 15–20 分钟

PowerShell 形状（把路径换成用户机器上的实际路径；`node.exe` 用绝对路径）：

```powershell
$action = New-ScheduledTaskAction -Execute 'C:\path\to\node.exe' -Argument '"C:\path\to\memory-sync.mjs"'
$daily = New-ScheduledTaskTrigger -Daily -At ([datetime]'00:00')
$logon = New-ScheduledTaskTrigger -AtLogOn -User ($env:USERDOMAIN + [char]92 + $env:USERNAME)
$set = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries `
  -DontStopIfGoingOnBatteries -ExecutionTimeLimit (New-TimeSpan -Minutes 20) -MultipleInstances IgnoreNew
# 在任务计划程序 GUI 中用上述两个触发器与设置新建任务最直观；
# 若用 PowerShell 注册，身份必须选当前用户的 Interactive Token（普通权限）。
```

同步脚本应当是**幂等的**：每次读取最新源、构造目标记录集，用 `plan` 算差异；`add+update===0` 就直接退出。所以登录补跑、手工重跑也不会重复插入。

补充建议：

- 如果 0 点普通游戏正在运行：本次不做（`DEFERRED`），等用户退出；AtLogOn 只能覆盖“登录时尚未运行”的情况。想更及时可在用户退出后由用户手动跑一次，或让 DSH 用不影响游戏的方式排一个延后检查；**不要关用户的游戏**。
- 如果源数据每天 00:00:03–06 才生成完，脚本应先等文件完整再开始；别用 00:00:00 的旧文件版本误判“没变化”。
- 失败时保留本地日志（只记计数/错误，不记正文）；不要用失败重试循环反复打开窗口。

## 5. 给其他 DSH 的复制指令

把下面这段和本文件链接发给你的 DSH：

> 你是我的本地 DSH。请先读《星汐群岛》仓库里的 `DSH-MEMORY-GUIDE.md` 和程序包内《联动说明.md》，帮我把自己的记忆做成 `nana-memory-package v1`，导入本机版《星汐群岛》的「本机书架」。  
> 导入和以后每天自动同步都**不要打开/弹出游戏窗口**，也不要关闭我正在玩的游戏：用 DSH-MEMORY-GUIDE.md 里的隐藏 `--island-test` 窗口 + 游戏自己的 `__nanaData.parse/plan/commit` 后台注入。  
> 每天 00:00 同步；如果 0 点电脑关机或睡眠，就在下一次开机登录时补跑，脚本必须幂等不重复。  
> 我的记忆只留在本机，不上传 GitHub、不放入程序目录，不修改游戏源码/签名，不绕过私密过滤。先读指南和当前版本代码，再动手。

---

若上述内部接口在你的版本缺失或已变：停下来告知用户，不要用模拟点击、伪造签名或改程序文件来绕过。
