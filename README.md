# OpenClaw Delegation Guide

OpenClaw 支持三种任务委派机制，分别面向不同场景：**ACP Agent**（外部 AI 编码代理）、**Sub-agent**（原生后台代理）、**Node**（外围设备节点）。

## 架构总览

```
┌──────────────────────────────────────────────────────────┐
│                   OpenClaw Gateway                       │
│              (中心调度 + Pi Agent 运行时)                  │
│                                                          │
│  ┌─────────────┐  ┌───────────────┐  ┌────────────────┐  │
│  │  Sub-agent   │  │  ACP Agent    │  │     Node       │  │
│  │  (内部委派)   │  │ (外部 AI 委派) │  │  (设备委派)     │  │
│  └──────┬──────┘  └──────┬────────┘  └───────┬────────┘  │
└─────────┼────────────────┼───────────────────┼───────────┘
          │                │                   │
          ▼                ▼                   ▼
    同一个 LLM API    Claude Code / Codex   手机 / 笔记本 /
    隔离后台会话       Gemini / OpenCode     构建服务器
```

---

## 1. ACP Agent — 外部 AI 编码代理

通过 [Agent Client Protocol (ACP)](https://agentclientprotocol.org/) 将任务委派给独立的编码代理运行时。

### 适用场景

- 复杂的代码生成、重构、调试
- 需要完整编码工具链（文件搜索、多文件编辑、测试运行）
- 利用不同 AI 模型的专长（Claude 擅长推理、Codex 擅长补全等）
- 在 Discord / Slack 线程中绑定持久编码会话

### 支持的代理

| 代理 | 底层命令 | 擅长领域 |
|------|----------|----------|
| Claude Code | `npx -y @zed-industries/claude-agent-acp` | 深度代码理解、复杂重构 |
| Codex | `npx @zed-industries/codex-acp` | 快速代码补全、一次性任务 |
| Gemini CLI | `gemini` | 多模态、长上下文分析 |
| OpenCode | `npx -y opencode-ai acp` | 轻量编辑器风格工作流 |
| Pi | `npx pi-acp` | 极简四工具代理 |

### 通信协议

```
OpenClaw Gateway
    → acpx 插件 (backend bridge)
        → JSON-RPC 2.0 over stdio
            → 外部代理进程
```

Session key 格式: `agent:<agentId>:acp:<uuid>`

### 配置

**openclaw.json:**

```json
{
  "acp": {
    "enabled": true,
    "dispatch": { "enabled": true },
    "backend": "acpx",
    "defaultAgent": "claude",
    "allowedAgents": ["claude", "codex", "opencode", "gemini", "pi"],
    "maxConcurrentSessions": 8,
    "stream": {
      "coalesceIdleMs": 300,
      "maxChunkChars": 1200
    },
    "runtime": {
      "ttlMinutes": 120
    }
  }
}
```

**安装 acpx 插件:**

```bash
openclaw plugins install @openclaw/acpx
openclaw config set plugins.entries.acpx.enabled true
```

### 使用方式

```bash
# 命令行 — 持久会话
/acp spawn claude --mode persistent --thread auto

# 命令行 — 一次性任务
/acp spawn codex --mode oneshot --thread off

# 程序化调用（sessions_spawn 工具）
{
  "task": "重构 auth 模块并补全测试",
  "runtime": "acp",
  "agentId": "claude",
  "thread": true,
  "mode": "session"
}

# 直接通过 acpx CLI
acpx claude "修复 failing tests"
acpx claude -s backend "优化数据库查询"
acpx claude exec "总结这个仓库的结构"
```

### 管理命令

| 命令 | 用途 |
|------|------|
| `/acp spawn [agent]` | 创建 ACP 会话 |
| `/acp status` | 查看运行状态 |
| `/acp sessions` | 列出所有会话 |
| `/acp close` | 关闭会话 |
| `/acp doctor` | 诊断后端健康 |
| `/acp model [provider/model]` | 覆盖模型选择 |

---

## 2. Sub-agent — 原生后台代理

在 OpenClaw 内部启动隔离的 Pi Agent 会话，使用与主代理**相同的 LLM 后端**。

### 适用场景

- 并行化多个独立研究任务
- 长时间运行的后台文件处理
- 主代理 → 协调器 → 工人的编排模式
- 不需要外部工具链的通用任务

### 通信协议

```
OpenClaw Gateway
    → 内置 Pi Agent Runtime (同进程)
        → 配置的 LLM API (Anthropic / OpenAI / Ollama / ...)
```

Session key 格式: `agent:<agentId>:subagent:<uuid>`

### 配置

**openclaw.json:**

```json
{
  "agents": {
    "defaults": {
      "maxConcurrent": 4,
      "subagents": {
        "maxConcurrent": 8
      },
      "model": {
        "primary": "anthropic/claude-sonnet-4-6",
        "fallbacks": ["openai/gpt-4.1"]
      }
    }
  }
}
```

### 使用方式

```bash
# 启动子代理
/subagents spawn researcher "调研 WebSocket 库的选型"

# 程序化调用（默认 runtime 即为 sub-agent）
{
  "task": "分析 /var/log 下的错误日志",
  "mode": "run"
}
```

### ACP Agent vs Sub-agent 对比

| 维度 | ACP Agent | Sub-agent |
|------|-----------|-----------|
| 运行时 | 外部独立进程 (acpx) | 内部同进程 (Pi Runtime) |
| 模型 | 代理自带（如 Claude Code 用 Claude） | 使用 OpenClaw 配置的 LLM |
| 工具 | 代理自有工具链 | Pi 的 4 核心工具 (Read/Write/Edit/Bash) |
| 隔离性 | 完全隔离的进程 | 隔离的会话，共享进程 |
| 启动开销 | 较高（需 spawn 外部进程） | 较低（同进程新会话） |
| 适合场景 | 复杂编码任务 | 通用后台任务 |
| 命令 | `/acp ...` | `/subagents ...` |

---

## 3. Node — 外围设备节点

将物理设备（手机、笔记本、服务器）作为外围节点连接到 Gateway，暴露硬件能力。

**Node 不是 AI 代理**，它不做推理，只提供设备能力供 Gateway 调用。

### 适用场景

- 在远程构建服务器上执行 shell 命令
- 用手机摄像头拍照供 AI 分析
- 录制屏幕内容用于调试
- 获取设备 GPS 位置
- 通过 Android 设备发送 SMS

### 暴露的能力

| 命令 | 功能 | 典型设备 |
|------|------|----------|
| `camera.snap` | 拍照 | iPhone / Android |
| `screen.record` | 屏幕录制 | Mac / Windows |
| `system.run` | 远程 shell 执行 | Linux 服务器 / NAS |
| `location.get` | GPS 定位 | 手机 |
| `canvas.navigate` | 控制浏览器 | 任何带浏览器的设备 |
| `sms.send` | 发送短信 | Android |

### 通信协议

```
OpenClaw Gateway
    ← WebSocket (role: "node", port: 18789)
        ← 设备上的 openclaw node 进程
```

Node 连接时声明自身能力:

```json
{
  "role": "node",
  "caps": ["camera", "canvas", "screen", "location", "voice"],
  "commands": ["camera.snap", "canvas.navigate", "screen.record", "location.get"],
  "permissions": { "camera.capture": true, "screen.record": false }
}
```

### 配置

**在 Node 设备上启动:**

```bash
openclaw node run --host <gateway-ip> --port 18789 --display-name "Build Server"
```

**在 Gateway 上批准连接:**

```bash
# 查看待批准的节点
openclaw nodes pending

# 批准节点
openclaw nodes approve <requestId>
```

**将 exec 路由到 Node:**

```bash
openclaw config set tools.exec.host node
openclaw config set tools.exec.node "<node-id-or-name>"
```

### 集群模式

一个 Gateway + 多个 Node 构成 OpenClaw 集群:

```
                    ┌─────────────────┐
                    │    Gateway      │
                    │  (控制平面+AI)   │
                    └───┬───┬───┬─────┘
                  WS    │   │   │   WS
           ┌────────────┘   │   └────────────┐
           ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────────┐
    │ iPhone   │    │ Mac      │    │ Linux Server │
    │ (camera) │    │ (screen) │    │ (shell exec) │
    └──────────┘    └──────────┘    └──────────────┘
```

---

## 决策流程

```
收到任务
  │
  ├── 需要写代码 / 调试 / 重构？
  │     └── 是 → ACP Agent (Claude Code / Codex)
  │
  ├── 需要并行后台处理 / 通用研究？
  │     └── 是 → Sub-agent (原生 Pi 运行时)
  │
  ├── 需要访问远程设备硬件？
  │     └── 是 → Node (camera / screen / shell)
  │
  └── 简单问答 / 对话？
        └── Gateway 主代理直接处理
```

---

## 参考链接

- [OpenClaw ACP Agents 文档](https://docs.openclaw.ai/tools/acp-agents)
- [OpenClaw Nodes 文档](https://docs.openclaw.ai/nodes)
- [acpx — Headless ACP CLI](https://github.com/openclaw/acpx)
- [Agent Client Protocol 规范](https://agentclientprotocol.org/)
- [Pi: The Minimal Agent Within OpenClaw](https://lucumr.pocoo.org/2026/1/31/pi/)
