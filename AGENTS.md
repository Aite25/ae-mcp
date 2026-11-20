# AGENTS.md

Agent 进入本仓库的第一站。要点如下，细节见 [`AGENT-CONNECT.md`](AGENT-CONNECT.md)。

- 本仓库是 **MCP server**（stdio，65 个工具），不是直接连 AE 的进程。
- 链路：`node dist/index.js` → 写命令文件到 `~/Documents/ae-mcp-commands/` → AE 里的 CEP 面板每 100ms 轮询并 `eval`。
- **AE 里 `Window > Extensions > AE-MCP` 面板必须打开且 Running**，否则所有工具 60 秒超时。
- 启动：`npm install && npm run build`，客户端配置 `command: node`、`args: ["<repo>/dist/index.js"]`。
- 探活：`tools/list` 应为 65 个工具；再调 `get_project_info`。
- 写 ExtendScript 时记住 **ES3**（无箭头函数 / 模板字符串 / `let`）。
- 排障顺序：面板状态 → 邮箱里探针是否被 `.processed` → 是否有 `.response` → 再看脚本本身。

AE 领域知识（属性路径格式、动画预设、常见报错）在 [`SKILL/SKILL.md`](SKILL/SKILL.md)。
