# AE-MCP 连接教程（写给 agent 看）

> 读者：要驱动 After Effects 的 AI agent（Claude Desktop / Claude Code / Cursor / Codex / DSH …）。
> 读完这一页你要能：把仓库跑起来 → 接到正在运行的 AE → 用 `tools/list` 确认 **65 个工具** → 执行第一条命令。

---

## 0. 30 秒版

```bash
git clone https://github.com/Aite25/ae-mcp.git
cd ae-mcp
npm install
npm run build            # 产出 dist/index.js
scripts\install-cep.bat  # Windows；macOS 用 bash scripts/install-cep.sh
```

1. **重启 After Effects**（2024 或更新）
2. AE 菜单：`Window > Extensions > AE-MCP`，面板保持打开，状态显示 `Running`
3. 把 `node <绝对路径>/dist/index.js` 配进你的 MCP 客户端（§4）

**成功判据**：`tools/list` 返回 65 个工具，调 `get_project_info` 有回包。任一不满足 → §7。

---

## 1. 它到底怎么连上 AE 的

```text
 Agent / MCP 客户端
        │  stdio JSON-RPC
        ▼
 node dist/index.js  (MCP server，65 个工具)
        │  写命令文件 {prefix}_{id}.json
        ▼
 ~/Documents/ae-mcp-commands/        ← 唯一 IPC 通道（邮箱）
        │  每 100ms 轮询
        ▼
 AE 里的 CEP 面板 (Window > Extensions > AE-MCP)
        │  ExtendScript eval()
        ▼
 After Effects DOM (app.project / CompItem / Layer …)
        │  写 {file}.json.response
        ▼
 原路返回给 MCP server（60s 超时）
```

三个角色，缺一不可：

| 角色 | 位置 | 职责 |
|---|---|---|
| MCP server | `dist/index.js`（stdio） | 把工具参数翻译成 ExtendScript，投递命令、等待响应 |
| 命令邮箱 | Windows `%USERPROFILE%\Documents\ae-mcp-commands`<br>macOS `~/Documents/ae-mcp-commands` | 双向文件 IPC |
| CEP 面板 | AE 内 `Window > Extensions > AE-MCP` | 扫邮箱、`eval` 脚本、写响应、进 undo 组 |

> ⚠️ **MCP server 不直连 AE。** 面板没开或没 `Running`，所有工具都会卡满 60 秒再超时。
> 这是「连不上」的第一大原因，先看面板状态，别先怀疑配置。

---

## 2. 硬性前提

| 项 | 要求 | 不满足的表现 |
|---|---|---|
| After Effects | **2024+**（`CSXS/manifest.xml` 只登记 `AEFT 24.0–99.9`） | 扩展菜单里看不到 AE-MCP |
| Node.js | ≥ 18 | `npm run build` 或启动即报错 |
| CEP | 未签名扩展需开 `PlayerDebugMode`（安装脚本会写 CSXS.10/11/12） | 面板加载空白或扩展不出现 |
| 目录写入权限 | 邮箱目录必须可读写 | 命令文件写不进去，静默超时 |

---

## 3. 安装

### 3.1 MCP server

```bash
npm install
npm run build
```

想全局可用可再 `npm link`，然后命令就是 `ae-mcp`（package.json 的 bin 指向 `dist/index.js`）。

### 3.2 CEP 面板

```bat
:: Windows
scripts\install-cep.bat
```

```bash
# macOS
bash scripts/install-cep.sh
```

脚本做的事：开 `PlayerDebugMode` → 把 `cep-extension/` 链到
`%APPDATA%\Adobe\CEP\extensions\com.aemcp.panel`（mac: `~/Library/Application Support/Adobe/CEP/extensions/com.aemcp.panel`）；
无权限建符号链接时退化为拷贝——**拷贝模式下改了源码要重跑脚本**，否则面板跑的是旧代码。

装完必须**完全重启 AE**，然后 `Window > Extensions > AE-MCP`，点 `Start`。

---

## 4. 接入你的 MCP 客户端

本质都一样：以 **stdio** 启动 `node <绝对路径>/dist/index.js`，不要传参数。

### Claude Desktop / Claude Code

```json
{
  "mcpServers": {
    "ae-mcp": {
      "command": "node",
      "args": ["E:\\adobe\\AE_MCP\\dist\\index.js"]
    }
  }
}
```

- Claude Desktop：`%APPDATA%\Claude\claude_desktop_config.json` / macOS `~/Library/Application Support/Claude/claude_desktop_config.json`
- Claude Code：`.claude/settings.json` 或 `claude mcp add ae-mcp -- node /abs/path/dist/index.js`

### Cursor

`项目/.cursor/mcp.json` 或全局 `~/.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "ae-mcp": { "command": "node", "args": ["E:\\adobe\\AE_MCP\\dist\\index.js"] }
  }
}
```

### Codex

`~/.codex/config.toml`：

```toml
[mcp_servers.ae-mcp]
type = "stdio"
command = 'node'
args = ['E:\adobe\AE_MCP\dist\index.js']
startup_timeout_sec = 120
```

### DeepSeek Harness (DSH)

DSH 把 MCP server 当作 bundle 里的一个插件实例（`@deepseek-ai/dsh-mcp-client`）。
建一个只含配置的 bundle 目录：

```
ae-mcp-bundle/
├ package.json
└ cordis.patch.yml
```

```json
{
  "name": "@local/ae-mcp-bundle",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "exports": { "./locale/*.json": "./locale/*.json" },
  "files": ["cordis.patch.yml"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
}
```

```yaml
- insert:
    - id: ae-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: ae            # 工具会叫 mcp__ae__create_composition
        transport: stdio
        command: node
        args: ['E:\adobe\AE_MCP\dist\index.js']
        failOnStartupError: true
```

装进 profile 后工具名形如 `mcp__ae__<tool_name>`。

### 其他任何 stdio MCP 客户端

命令 `node`，参数 `[<repo>/dist/index.js]`，工作目录随意（路径都在代码里按绝对路径处理），环境变量不需要。

---

## 5. 首次探活（按顺序做，别跳）

1. `tools/list` → 期望 **65** 个工具，`serverInfo = ae-mcp@1.0.0`
2. `get_project_info` → 期望返回 AE 版本、项目路径、comp 列表
3. 手动往邮箱放一个探针文件，验证面板活着（不等 server）：

```json
{"id":"probe","script":"(function(){return JSON.stringify({ok:true,version:app.version})})()","timestamp":0}
```

存成 `%USERPROFILE%\Documents\ae-mcp-commands\client_probe.json`，2 秒内应出现
`client_probe.json.response`，内容 `{"success":true,"data":...}`。
文件被改名成 `.processed` 说明面板读到了；没有 `.response` 但已 `.processed`，说明脚本执行抛错。

---

## 6. 协议细节（要手写命令或排错时才需要）

**命令文件**（UTF-8 无 BOM，必须是 `.json` 结尾）：

```json
{
  "id": "cmd_1720000000000",
  "script": "(function(){ ... return JSON.stringify(result); })()",
  "timestamp": 1720000000000
}
```

- 文件名约定 `{clientPrefix}_{commandId}.json`，MCP server 用 `client_<pid>_<ms>`
- 面板每 **100ms** 扫一次，处理完把文件重命名成 `*.json.processed`
- 响应写到 `<命令文件名>.response`，含 `{success, data, commandId, timestamp}`
- server 侧命令超时 **60 秒**（`commandTimeout`），轮询间隔 100ms
- 面板执行包在 `app.beginUndoGroup()` 里，**一次命令 = 一个 undo 步**

**ExtendScript 是 ES3**：不能用箭头函数、`let/const`、模板字符串、`Array.map(fn)` 之外的现代语法；
脚本必须以 IIFE 返回 JSON 字符串，别直接 `return` 对象（会被序列化成一坨）。

**编码**：面板把非 ASCII 转义为 `\uXXXX` 写入；server 对 `data` 做一次 `decodeURIComponent`
（兼容某些面板版本把整个响应 URL 编码的行为，普通字符串解码是恒等变换）。

---

## 7. 故障 → 原因 → 处理

| 症状 | 最可能的原因 | 处理 |
|---|---|---|
| 所有工具 60s 超时 | 面板没开 / 没点 Start / AE 已关 | 打开面板确认 `Running`；先跑 §5 探针 |
| 探针文件一直不 `.processed` | 面板在别的工作区被隐藏，或 CEP 没加载 | AE 里切回含面板的工作区；重启 AE |
| 探针 `.processed` 但无 `.response` | 脚本执行抛错（ES3 语法/属性不存在） | 用 `$.writeln` 分段试；简化脚本重投 |
| `Invalid JSON` 响应 | 文件带 BOM 或非 UTF-8 | 以 UTF-8 无 BOM 重写 |
| 面板状态栏的 `Project` 显示 `%E4%…` | 旧版面板直接显示了 URI 编码的工程文件名 | 保存工程并退出 AE，在仓库根目录运行 `git pull --ff-only`，按 §3.2 重装 CEP 面板。重启 AE 后打开中文名工程，确认状态栏显示原文件名。此修复随面板 1.0.1 提供。 |
| 中文变 `%E4%B8%AD` 或乱码 | 面板版本与 server 编码约定不一致 | 用本仓库的 `host.jsx` 重装面板（§3.2） |
| 扩展菜单里没有 AE-MCP | 未开 PlayerDebugMode / 未重启 AE / AE 版本 < 24 | 重跑安装脚本并冷启动 AE |
| `property not found` | 属性路径拼写、或 AE 语言版本差异 | 先 `get_layer_info` / `list_layers` 看真实结构 |
| 保存失败 | 用了相对路径 / 目录无写权限 | `save_project` 传绝对路径 |

---

## 8. 安全提醒

- 面板会 `eval` 邮箱里的**任意** ExtendScript——等于本机任意代码执行。只投递你信任的内容。
- 邮箱目录对本机所有进程可写；共用机器上别放敏感项目。
- 给 agent 的工具集建议从最小权限开始（先只给查询类工具）。

---

## 9. 可直接塞进 agent system prompt 的一段

```text
你通过 ae-mcp（MCP server，65 个工具）操作 After Effects。
调用任何工具前，先 get_project_info 确认连接；超时说明 AE 里的 AE-MCP 面板没开。
所有操作都在 app.project 上，单位：时间用秒、位置用像素、缩放用百分比、颜色用 0-1 RGB。
写脚本时记住 ExtendScript 是 ES3（无箭头函数/模板字符串/let）。
不确定属性路径时先调 get_layer_info，别猜。
```

配套的 AE 领域知识（属性路径格式、预设、常见坑）见 [`SKILL/SKILL.md`](SKILL/SKILL.md)。
