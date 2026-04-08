# Claude Code (Restored) - Code Wiki

## 1. 项目整体架构

本项目是 Claude Code 的恢复版本源码仓库。核心架构基于 **Node.js/Bun** 运行环境，采用 **React + Ink** 构建终端用户界面 (TUI)。项目通过一系列模块化的工具 (Tools)、命令 (Commands) 和代理 (Agents) 实现与 Claude API 的交互，并提供了诸如本地文件读写、Bash 命令执行、MCP (Model Context Protocol) 插件集成等高级能力。

**架构分层：**
- **入口层 (Entrypoints):** 负责 CLI 参数解析、环境初始化、核心服务启动。
- **界面层 (UI):** 基于 React 和自定义的 Ink 终端渲染器，负责展示对话流、工具执行进度、状态栏等。
- **业务逻辑层 (Core Logic):** 以 `QueryEngine` 为核心的会话状态机，管理对话上下文、Token 预算、API 交互及系统 Prompt 的动态构建。
- **工具与服务层 (Tools & Services):** 提供底层能力，如 MCP 客户端连接、权限管理、文件操作、命令执行、代理子任务调度等。

---

## 2. 主要模块职责

项目代码主要集中在 `src/` 和 `shims/` 目录下。

### 核心模块 (src/)
- **`entrypoints/`**: CLI 启动入口 (如 `cli.tsx`, `bootstrap-entry.ts`)。负责解析不同模式 (如 daemon, 远程控制 rc, 普通终端模式)。
- **`QueryEngine.ts` / `query.ts`**: 核心对话引擎。管理与大模型的交互轮次，控制工具调用 (Tool Calling) 流程，处理返回的流式事件 (Stream Events)。
- **`components/`**: React 组件库。包含应用的根组件 `App.tsx`，以及对话气泡 (`Message.tsx`)、输入框 (`TextInput.tsx`)、Markdown 渲染 (`Markdown.tsx`) 等。
- **`tools/`**: AI 调用的工具集实现。包含本地代码分析工具、AgentTool (子代理任务分配)、SyntheticOutputTool (结构化输出) 等。
- **`commands/`**: 用户侧本地斜杠命令 (Slash Commands) 的实现，如 `/advisor`, `/commit`, `/review`, `/init`。
- **`services/`**: 后台服务集合。包括 MCP 注册与交互 (`mcp/`)、API 调用配额 (`claudeAiLimits.ts`)、策略限制 (`policyLimits/`) 等。
- **`bridge/`**: 远程会话与通信桥接。用于 IDE 集成、远程环境执行及 WebSocket 代理交互。
- **`utils/`**: 庞大的工具函数库。涵盖文件系统 (`fsOperations.ts`, `file.ts`)、Git 操作 (`git.ts`)、环境配置 (`config.ts`, `envUtils.ts`)、权限验证 (`permissions/`) 等。
- **`state/`**: 应用全局状态管理。维护 CLI 运行时的状态 (`AppStateStore.ts`)、工具权限状态等。

### 兼容模块 (shims/)
存放因 Source map 无法完全恢复而手动补齐的兼容层。
- **`ant-claude-for-chrome-mcp/`**: Chrome MCP 兼容层。
- **`ant-computer-use-mcp/`**: 计算机使用能力 (Computer Use) 的降级 MCP 兼容层。

---

## 3. 关键类与函数说明

### 1. `QueryEngine` 类 (`src/QueryEngine.ts`)
**职责：** 管理单次会话 (Conversation) 的查询生命周期和状态。
**核心方法：**
- `constructor(config: QueryEngineConfig)`: 初始化引擎，设置工具、命令、MCP 客户端和系统上下文。
- `submitMessage(prompt, options)`: 异步生成器函数。接收用户输入，组装 System Prompt，通过 `query()` 循环调用 LLM，并使用 `yield` 吐出标准化的 `SDKMessage` 供 UI 层渲染。处理了诸如权限拒绝拦截、预算控制、最大轮次限制等边界条件。

### 2. `ask` 函数 (`src/QueryEngine.ts`)
**职责：** 针对 SDK 或单次脚本模式提供的高阶封装，内部实例化 `QueryEngine`，快速发送一次 Prompt 并获取流式返回结果。

### 3. `processUserInput` 函数 (`src/utils/processUserInput/processUserInput.ts`)
**职责：** 解析用户在终端的原始文本输入，提取潜在的本地命令 (如 `/clear`)、文件引用或环境变更。

### 4. `bridgeMain` 函数 (`src/bridge/bridgeMain.ts`)
**职责：** 启动远程控制模式 (`claude remote-control`)。初始化 OAuth 验证，并作为桥接器与外部系统进行通信。

### 5. `App` 组件 (`src/components/App.tsx`)
**职责：** React UI 树的根节点。监听全局键盘事件 (如 `Ctrl+C` 退出)，订阅 `AppStateStore` 状态，并协调渲染对话列表 (`Messages`) 和用户输入区 (`TextInput`)。

---

## 4. 依赖关系

该项目作为一个现代的 Node/Bun 应用程序，依赖了多个生态系统的库：
- **运行环境:** `bun@>=1.3.5`, `node@>=24.0.0`
- **Anthropic SDKs:** 
  - `@anthropic-ai/sdk`: 与 Claude API 通信的核心 SDK。
  - `@anthropic-ai/claude-agent-sdk`, `@anthropic-ai/sandbox-runtime`
- **MCP (Model Context Protocol):** `@modelcontextprotocol/sdk`，用于实现标准化的大模型上下文工具扩展协议。
- **终端 UI 库:** 
  - `ink`: 基于 React 的终端 UI 构建工具。
  - `chalk`: 终端字符串样式。
  - `cli-boxes`, `figures`, `wrap-ansi` 等 UI 辅助库。
- **状态与工具:** `lodash-es` (数据处理), `zod` (Schema 校验), `ajv` (JSON Schema 验证)。
- **本地系统集成:** `chokidar` (文件监听), `execa` (进程执行), `ignore` (.gitignore 解析), `proper-lockfile`。

---

## 5. 项目运行方式

### 环境要求
- Bun 1.3.5 或更高版本
- Node.js 24 或更高版本

### 安装与启动步骤

1. **安装依赖**
   在项目根目录下执行：
   ```bash
   bun install
   ```

2. **启动本地开发模式 CLI**
   这将通过 `src/bootstrap-entry.ts` 引导并启动恢复后的 Claude Code 命令行：
   ```bash
   bun run dev
   # 或
   bun run start
   ```

3. **查看帮助与版本**
   ```bash
   bun run dev --help
   bun run version
   ```

4. **高级运行模式 (通过 CLI 参数)**
   项目中包含了许多快速路径 (Fast-path)，例如：
   - 远程控制模式：`bun run dev remote-control`
   - Daemon 模式：`bun run dev daemon`
   - 纯净模式 (无背景任务)：`bun run dev --bare`

### 调试与验证
- 由于此项目是由 Source Map 还原，可能部分高级功能（如原生模块调用）使用了 `shims` 里的降级实现。
- 若需验证特定组件，可结合 CLI 直接传入特定的 Prompt 或启动特定的命令来确认行为是否符合预期。
