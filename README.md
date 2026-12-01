# ai-crew — MCP Server for Claude Code

将 **Gemini CLI**、**GitHub Copilot CLI** 和 **豆包 CLI** 封装为 Codex、Claude Code 等 MCP 客户端可调用的工具。

各工具的常见用途如下。

```
Gemini   → 技术调研 / 文档生成（长上下文，输出落地文件）
Copilot  → Code Review（垂直代码训练，冷酷模式极简输出）
豆包     → 中文写作、小说润色（按当前账号选择模型）
Claude   → 决策 + 编码 + 调度（只做高价值事）
```

---

## 工具列表

| 工具 | 说明 |
|------|------|
| `copilot` | 通用编程任务：代码解释、重构建议、技术调研 |
| `copilot_review` | 专用 Code Review，预置冷酷 prompt，强制 `[FILE:LINE] SEVERITY:` 格式 |
| `doubao_models` | 查询当前账号的模型列表，包含 ID、名称和每个模型支持的推理强度 |
| `doubao` | 使用豆包 CLI 执行一次文本任务，直接返回全文 |
| `novel_deai` | 小说去 AI 味，支持 Copilot 和豆包。超过 1600 字符时返回后台任务号 |
| `gemini_research` | 技术调研，完整报告落地 `docs/`，只返回摘要给 Claude |
| `gemini_analyze_file` | 分析本地文件，结果落地文件 |
| `gemini_write_doc` | 生成或更新 `.md` 文档，支持覆盖 / 追加 |

---

## 安装

### 前置条件

- Codex、[Claude Code](https://claude.ai/code) 或其他支持 stdio 的 MCP 客户端已安装
- [GitHub Copilot CLI](https://githubnext.com/projects/copilot-cli) 已安装并认证
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) 已安装并认证
- 使用豆包工具时，安装支持 `model list --json` 和 `-p -` 的豆包 CLI，并运行 `doubao login`

### 步骤

```bash
# 1. 克隆到 Claude MCP 目录
git clone https://github.com/wangtao9090/ai-crew.git ~/.claude/mcp-servers/ai-crew

# 2. 创建虚拟环境并安装依赖
cd ~/.claude/mcp-servers/ai-crew
python3.11 -m venv .venv
.venv/bin/pip install -r requirements.txt

# 3. 添加到 Claude Code 全局配置（~/.claude.json）
```

在 `~/.claude.json` 的 `mcpServers` 中添加：

```json
"ai-crew": {
  "command": "/Users/你的用户名/.claude/mcp-servers/ai-crew/.venv/bin/python3.11",
  "args": ["/Users/你的用户名/.claude/mcp-servers/ai-crew/server.py"],
  "env": {
    "PATH": "/Users/你的用户名/.local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin"
  }
}
```

---

## Token 优化策略

**Gemini 输出强制落地文件**：所有 `gemini_*` 工具的完整输出写入本地 `.md` 文件，Claude 只收到摘要（≤40 行）+ 文件路径，避免长文本撑大 Context Window。

**Copilot 冷酷模式**：`copilot_review` 预置严格 prompt，禁止客套话，只输出可操作的修改意见，大幅减少 Claude 的阅读成本。

**推荐工作流**：

```
需求 → gemini_research（output_dir 指向项目 docs/）
     → Claude 读摘要，开始编码
     → copilot_review（审查）
     → Claude 修复
     → 完成
```

---

## 配置

| 环境变量 | 说明 | 默认值 |
|----------|------|--------|
| `DOUBAO_BIN` | 豆包 CLI 路径，桌面客户端找不到命令时可填写绝对路径 | `doubao`（从 PATH 查找） |
| `GEMINI_CLI_CLIENT_ID` | 自定义 OAuth App Client ID | Gemini CLI 官方公开值 |
| `GEMINI_CLI_CLIENT_SECRET` | 自定义 OAuth App Client Secret | Gemini CLI 官方公开值 |

Gemini 认证凭证从 `~/.gemini/oauth_creds.json` 读取（由 `gemini auth login` 生成）。

### 通过豆包写作和润色

先调用 `doubao_models({})`。从响应中选择模型的 `id` 或唯一名称，并从该模型的 `efforts` 中选择推理强度。以下为调用示例。

```text
doubao({"model":"Kimi K3.1 Pro","effort":"high","prompt":"按以下章纲写中文正文……"})
novel_deai({"provider":"doubao","model":"Doubao 2.1 Pro","effort":"high","text":"待润色正文……"})
novel_deai({"job":"提交时返回的任务号"})
```

省略豆包模型和强度时使用该账号及模型的默认值。`novel_deai` 省略 `provider` 时沿用 Copilot 和原有默认参数。通用 `doubao` 调用在临时目录中独立运行，直接将素材放进提示词。整章原创可能需要数分钟，可在 Codex 的 `[mcp_servers.ai-crew]` 配置里设置 `tool_timeout_sec = 1860`。

---

## License

MIT
